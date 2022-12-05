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