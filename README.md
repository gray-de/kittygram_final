#  Как работать с репозиторием финального задания

## Что нужно сделать

Настроить запуск проекта Kittygram в контейнерах и CI/CD с помощью GitHub Actions

## Как проверить работу с помощью автотестов

В корне репозитория создайте файл tests.yml со следующим содержимым:
```yaml
repo_owner: ваш_логин_на_гитхабе
kittygram_domain: полная ссылка (https://доменное_имя) на ваш проект Kittygram
taski_domain: полная ссылка (https://доменное_имя) на ваш проект Taski
dockerhub_username: ваш_логин_на_докерхабе
```

Скопируйте содержимое файла `.github/workflows/main.yml` в файл `kittygram_workflow.yml` в корневой директории проекта.

Для локального запуска тестов создайте виртуальное окружение, установите в него зависимости из backend/requirements.txt и запустите в корневой директории проекта `pytest`.

## Чек-лист для проверки перед отправкой задания

- Проект Taski доступен по доменному имени, указанному в `tests.yml`.
- Проект Kittygram доступен по доменному имени, указанному в `tests.yml`.
- Пуш в ветку main запускает тестирование и деплой Kittygram, а после успешного деплоя вам приходит сообщение в телеграм.
- В корне проекта есть файл `kittygram_workflow.yml`.

## Локальный запуск Kittygram

Скопируйте `.env.example` в `.env` и измените пароль и секретный ключ. При необходимости добавьте свои адреса в `ALLOWED_HOSTS`. Запустите Docker Desktop, затем в корне проекта выполните:

```bash
docker compose up --build -d
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py collectstatic --noinput
```

Приложение доступно на http://localhost:9000. Для остановки используйте `docker compose down`; том базы данных сохраняется.

## GitHub Actions и Docker Hub

В настройках GitHub Actions добавьте секреты `DOCKER_USERNAME`, `DOCKER_PASSWORD` (токен доступа Docker Hub), `TELEGRAM_TOKEN` и `TELEGRAM_CHAT_ID`. При отправке в main запускаются проверки Ruff, тесты backend и frontend, затем публикуются три образа и отправляется уведомление. Для запуска production-конфигурации задайте `DOCKER_USERNAME` в `.env`, выполните `docker compose -f docker-compose.production.yml up -d`, затем миграции и collectstatic командами выше с добавлением `-f docker-compose.production.yml` после `docker compose`.

Для автопроверки заполните `tests.yml` реальными адресами обоих проектов и именем Docker Hub, как описано выше. Секреты в этот файл помещать нельзя.
