* edit file `lab4/docker-compose.yaml`
```yaml
version: '3.8'

services:
  todo-web:
    image: timowang1991/todo-web
    ports:
      - 3000:3000
    environment:
      - BE_HOST=todo-server
      - BE_PORT=3001
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager

  todo-server:
    image: timowang1991/todo-server
    ports:
      - 3001:3001
    environment:
      - SQL_HOST=todo-sql
      - SQL_USER=postgres
      - SQL_PASSWORD=password
      - SQL_DATABASE=postgres
    deploy:
      replicas: 3
      placement:
        constraints:
          - node.role == manager


  todo-sql:
    image: postgres:14-alpine
    user: postgres
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=postgres
    volumes:
      - ./sql/psql_init.sql:/docker-entrypoint-initdb.d/psql_init.sql
    ports:
      - 5432:5432
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
```

* change directory
```
cd lab4/
```

* initialize docker swarm
```
docker swarm init
```

* run docker stack deploy
```
docker stack deploy -c docker-compose.yaml lab4
```

* check if services are available
```
$ docker service ls

ID             NAME               MODE         REPLICAS   IMAGE                             PORTS
yakxu8zq5x21   lab4_todo-server   replicated   3/3        timowang1991/todo-server:latest   *:3001->3001/tcp
nl99f0xci5df   lab4_todo-sql      replicated   1/1        postgres:14-alpine                *:5432->5432/tcp
moin2ke0j2h0   lab4_todo-web      replicated   1/1        timowang1991/todo-web:latest      *:3000->3000/tcp
```

* open browser at http://localhost:3000

* check out `overlay` network
```
docker network ls
NETWORK ID     NAME                            DRIVER    SCOPE
d11a7348de44   bridge                          bridge    local
5a64b4049fec   docker_gwbridge                 bridge    local
5d4830581942   host                            host      local
q9gx6lq7rsre   ingress                         overlay   swarm
iqbfdv6z0la1   lab4_default                    overlay   swarm
4a16c631ff4f   none                            null      local
```

* shutdown stack
```
docker stack rm lab4
```

* shutdown swarm
```
docker swarm leave -f
```