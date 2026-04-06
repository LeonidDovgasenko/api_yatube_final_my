# API Yatube

`API Yatube` — это REST API для социальной платформы с публикациями, комментариями, сообществами и подписками.

## Описание

Проект позволяет:
- получать список публикаций и отдельные публикации;
- создавать, редактировать и удалять публикации (только для автора);
- работать с комментариями к публикациям;
- получать список сообществ;
- подписываться на авторов и просматривать свои подписки.

Аутентификация реализована через JWT-токены.

## Технологии

- Python 3
- Django 3.2
- Django REST Framework
- Simple JWT
- SQLite (по умолчанию)

## Установка и запуск

1. Клонируйте репозиторий:

```bash
git clone <ваш_url_репозитория>
cd api-final-yatube-ad
```

2. Создайте и активируйте виртуальное окружение:

```bash
python -m venv venv
source venv/Scripts/activate  # Windows (Git Bash)
# или
venv\Scripts\activate         # Windows (PowerShell/cmd)
```

3. Установите зависимости:

```bash
pip install -r requirements.txt
```

4. Выполните миграции:

```bash
cd yatube_api
python manage.py migrate
```

5. Запустите сервер:

```bash
python manage.py runserver
```

API будет доступно по адресу: `http://127.0.0.1:8000/api/v1/`  
Документация Redoc: `http://127.0.0.1:8000/redoc/`

## Примеры запросов к API

### Получение JWT-токена

`POST /api/v1/jwt/create/`

```json
{
  "username": "test_user",
  "password": "test_password"
}
```

### Получение списка публикаций

`GET /api/v1/posts/`

### Создание публикации (требуется JWT)

`POST /api/v1/posts/`

```json
{
  "text": "Новый пост",
  "group": 1
}
```

### Подписка на пользователя (требуется JWT)

`POST /api/v1/follow/`

```json
{
  "following": "another_user"
}
```

### Получение своих подписок (требуется JWT)

`GET /api/v1/follow/?search=another`
