* edit file `lab3/docker-compose.yaml`

```yaml
version: '3'

services:
  app1:
    container_name: app1
    image: alpine
    ports:
      - 8000:8000
    healthcheck:
      test: ["CMD", "curl", "http://localhost:8000"]
      interval: 5s
      timeout: 10s
      retries: 5
      start_period: 10s
    command:
      - sh
      - -c
      - |
        apk add python3 curl
        python3 -m http.server
  
  app2:
    container_name: app2
    image: alpine
    depends_on:
      app1:
        condition: service_healthy
    command:
      - sh
      - -c
      - |
        apk add curl
        curl http://app1:8000
```

* run command
```bash
cd lab3/

docker compose up
```

* check healthy or not
```
docker compose ps
NAME                COMMAND                  SERVICE             STATUS              PORTS
app1                "sh -c 'apk add pyth…"   app1                running (healthy)   0.0.0.0:8000->8000/tcp
app2                "sh -c 'apk add curl…"   app2                exited (0)
```

* health check continues (see logs)
```bash
app1  | 127.0.0.1 - - [05/Dec/2022 10:43:43] "GET / HTTP/1.1" 200 -
app1  | 127.0.0.1 - - [05/Dec/2022 10:43:48] "GET / HTTP/1.1" 200 -
app1  | 127.0.0.1 - - [05/Dec/2022 10:43:53] "GET / HTTP/1.1" 200 -
app1  | 127.0.0.1 - - [05/Dec/2022 10:43:58] "GET / HTTP/1.1" 200 -
app1  | 127.0.0.1 - - [05/Dec/2022 10:44:03] "GET / HTTP/1.1" 200 -
app1  | 127.0.0.1 - - [05/Dec/2022 10:44:08] "GET / HTTP/1.1" 200 -
app1  | 127.0.0.1 - - [05/Dec/2022 10:44:13] "GET / HTTP/1.1" 200 -
app1  | 127.0.0.1 - - [05/Dec/2022 10:44:19] "GET / HTTP/1.1" 200 -
app1  | 127.0.0.1 - - [05/Dec/2022 10:44:24] "GET / HTTP/1.1" 200 -
```