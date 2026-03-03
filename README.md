# Перенаправление на другой url
Простой пример кода для перенаправления входящих запросов на другой url

## Requirements
- docker & docker-compose

## Launch
1. Клонировать репозиторий
```
git clone https://github.com/KIriLOsck/redirect_to_url.git
```

2. Отредактировать `nginx.conf`
> Подставить ссылку на которую нужен редирект

3. Запустить прокси
```
docker-compose up
```
> Теперь все запросы необходимо отсылать на `host:8080`.
> Тоесть вместо `https://generativelanguage.googleapis.com/api/...` -> `http://host:8080/api/...`,
где `host` это айпи сервера на котором стоит прокси.
