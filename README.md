# wiki-js
Wiki

```bash
cd /opt
mkdir wikijs
```

```bash
nano docker-compose.yml
```


docker-compose.yml
```yml
services:
  db:
    image: postgres:15-alpine
    container_name: wikijs-db
    environment:
      POSTGRES_DB: wiki
      POSTGRES_PASSWORD: change_me_please
      POSTGRES_USER: wikijs
    logging:
      driver: "none"
    restart: unless-stopped
    volumes:
      - ./db-data:/var/lib/postgresql/data

  wiki:
    image: ghcr.io/requarks/wiki:2
    container_name: wikijs-app
    depends_on:
      - db
    environment:
      DB_TYPE: postgres
      DB_HOST: db
      DB_PORT: 5432
      DB_USER: wikijs
      DB_PASS: change_me_please
      DB_NAME: wiki
    restart: unless-stopped
    ports:
      - "3000:3000"
```
