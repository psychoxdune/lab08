# Lab08
# Dockerfile
```sh
FROM python:3.11-slim

WORKDIR /app

COPY app/requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app/ .

EXPOSE 5000

CMD ["python", "app.py"]
```

Dockerfile описывает образ приложения: берётся Python, устанавливаются зависимости, копируется код и запускается app.py.



# Docker Compose
```sh
services:
  app:
    build: .
    container_name: lab08_app
    ports:
      - "7777:5000"
    environment:
      DB_HOST: ${DB_HOST}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
      DB_NAME: ${DB_NAME}
    depends_on:
      db:
        condition: service_healthy

  db:
    image: mysql:8.0
    container_name: lab08_mysql
    restart: always
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
    expose:
      - "3306"
    volumes:
      - db_data:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h localhost -uroot -p$${MYSQL_ROOT_PASSWORD} || exit 1"]

volumes:
  db_data:
```


docker-compose.yml запускает два контейнера: приложение и MySQL.
Порт приложения проброшен как 7777:5000, поэтому сайт открывается по адресу:

http://localhost:7777

Для MySQL используется expose: 3306, без проброса наружу, потому что база нужна только внутри docker-сети.



# Переменные окружения
```sh
cat > .env <<'EOF'
DB_HOST=db
DB_USER=labuser
DB_PASSWORD=labpass
DB_NAME=labdb
DB_ROOT_PASSWORD=rootpass
EOF
```
Файл .env хранит параметры подключения к MySQL.








# Проверка Docker
```sh
sudo docker build -t lab08-docker .

sudo docker run -d \
  --name lab08_docker_app \
  -p 7777:5000 \
  lab08-docker
```
Команды собирают Docker-образ и запускают контейнер приложения.

```sh
sudo docker cp README.md lab08_docker_app:/home/README.md
sudo docker exec -it lab08_docker_app sh
ls -l /home
exit
```



# Запуск через Docker Compose
```sh
sudo docker compose down -v
sudo docker compose up --build
```





<img width="1273" height="798" alt="Снимок экрана 2026-06-08 в 23 52 52" src="https://github.com/user-attachments/assets/3e4ff892-de25-436b-884c-47b20dd57ead" />
