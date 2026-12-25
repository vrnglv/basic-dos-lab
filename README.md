# DoS Lab — nginx + Docker

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?logo=nginx&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?logo=kalilinux&logoColor=white)
![Focus](https://img.shields.io/badge/focus-L7_DoS_defense-informational)

A small lab where I take a web server offline with two application-layer (L7) DoS
attacks, then add defenses and check on them. Everything runs in Docker
on one Kali VM, on a network with no internet access so the attack tools can't
reach anything outside the lab.

The two attacks:
- **Slowloris** — opens a load of connections and keeps them open, so the server
  runs out of free slots.
- **HTTP flood** — spams the server with requests.

The defenses: connection limits and timeouts for slowloris, rate limiting for the
flood.

## Setup

```bash
mkdir -p ~/doslab/attacker && cd ~/doslab
docker network create --internal doslab
```

The target is nginx, set to only handle 64 connections at once. That's on purpose,
so it's small enough to see whats going on properly. A real server allows way more.

`~/doslab/nginx.conf`:

```nginx
worker_processes 1;
events { worker_connections 64; }
http {
    server {
        listen 80;
        location / { return 200 "alive\n"; }
    }
}
```

```bash
docker run -d --name target --network doslab \
  -v ~/doslab/nginx.conf:/etc/nginx/nginx.conf:ro nginx:alpine
```

The attacker is a small Python container with slowloris, ab, and curl.

`~/doslab/attacker/Dockerfile`:

```dockerfile
FROM python:3.11-slim
RUN apt-get update && apt-get install -y apache2-utils curl && pip install slowloris
```

```bash
docker build -t dos-attacker ~/doslab/attacker
```

Check it's alive before attacking:

```bash
docker run --rm --network doslab dos-attacker curl -s http://target/   # -> alive
```

![baseline](images/attacker-alive.png)

## Attack 1 — Slowloris

Slowloris opens connections and trickles data super slowly so they never finish.
The server keeps them all waiting and fills up.

```bash
docker run --rm --name slow --network doslab dos-attacker slowloris target -p 80 -s 200
```

While it ran, I counted the open connections on port 80 straight from the kernel
(no tools needed in the container):

```bash
docker exec target sh -c "grep -c ':0050' /proc/net/tcp"
```

Idle it's `1` (just the listener). Under attack it jumped to `[63]`. The site
stopped answering — curl just timed out.

![slowloris down](images/doslab-down.png)

## Defense 1 — timeouts + connection limit

```nginx
worker_processes 1;
events { worker_connections 64; }
http {
    limit_conn_zone $binary_remote_addr zone=perip:10m;
    client_header_timeout 5s;
    client_body_timeout 5s;
    server {
        listen 80;
        limit_conn perip 10;
        location / { return 200 "alive\n"; }
    }
}
```

The timeouts hang up on any client that hasn't finished sending in 5 seconds.
That kills slowloris, since the whole attack is about holding connections open
forever. The `limit_conn` bit stops one IP from grabbing more than 10 connections.

Reload it:

```bash
docker exec target nginx -t && docker exec target nginx -s reload
```

![defense applied](images/defender-done.png)

Ran the same attack again and the site stayed up the whole time.

![slowloris defended](images/doslab-alive-underattac1.png)

## Attack 2 — HTTP flood

```bash
docker run --rm --network doslab dos-attacker ab -r -n 100000 -c 500 http://target/
```

(`-r` makes ab keep going through connection errors instead of quitting early.)

## Defense 2 — rate limiting

```nginx
limit_req_zone $binary_remote_addr zone=reqs:10m rate=10r/s;
# inside location /:
limit_req zone=reqs burst=20 nodelay;
```

Each IP gets 10 requests a second, a short burst of 20 is allowed, everything else
gets a 503.

Results with the limit on, out of 100,000 requests at 500 concurrency:
- about 12,000 got through with a real 200
- about 88,000 got blocked (503s plus connection resets)
- the server never went down, stayed fast the whole time (9,431 req/s, 53 ms avg)

Heads up: ab's "Failed requests" number looks huge (176k out of 100k) but that's
just ab getting confused because the 200s and 503s are different sizes. The real
story is ~88% blocked, ~12% served, server fine.

![http flood rate limited](images/http-flood-rate-limited.png)

## What I learned

- nginx barely struggles against slowloris by default 
- This only covers app-layer stuff.
- 
## Limitations

- One machine, so there's no real "distributed" part to it.


## Cleanup (If nescessary)

```bash
docker rm -f target slow 2>/dev/null ; docker network rm doslab
```
