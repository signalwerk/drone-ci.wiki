


## docker-compose.yml
```
version: '2'

services:
  drone-server:
    image: drone/drone:1
    ports:
      - 80:80
      - 443:443
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/data
    restart: always
    environment:
      - DRONE_SERVER_HOST=${DRONE_SERVER_HOST}
      - DRONE_GITHUB_CLIENT_ID=${DRONE_GITHUB_CLIENT_ID}
      - DRONE_GITHUB_CLIENT_SECRET=${DRONE_GITHUB_CLIENT_SECRET}
      - DRONE_RPC_SECRET=${DRONE_RPC_SECRET}
      - DRONE_SERVER_PROTO=${DRONE_SERVER_PROTO}
```


## .env
```
DRONE_SERVER_PROTO=https
DRONE_SERVER_HOST=ci.signalwerk.ch
DRONE_RPC_SECRET=🤓
DRONE_GITHUB_CLIENT_ID=🤓
DRONE_GITHUB_CLIENT_SECRET=🤓
```
