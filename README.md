# API для Yatube

## Описание
REST API для социальной сети Yatube на базе Django REST Framework с аутентификацией по JWT-токенам.
Поддерживает работу с публикациями, комментариями, сообществами и подписками пользователей, а также пагинацию и поиск по подпискам.

## Установка
1. Клонируйте репозиторий и перейдите в директорию проекта:
   ```bash
   git clone https://github.com/Redricks34/api-final-yatube.git
   cd api-final-yatube
   ```
2. Создайте и активируйте виртуальное окружение:
   ```bash
   python -m venv venv
   source venv/bin/activate
   ```
3. Установите зависимости и выполните миграции:
   ```bash
   pip install -r requirements.txt
   python yatube_api/manage.py migrate
   ```
4. Запустите сервер разработки:
   ```bash
   python yatube_api/manage.py runserver
   ```
   Документация API доступна по адресу `http://127.0.0.1:8000/redoc/`.

## Примеры запросов
- Получение JWT-токена:
  `POST /api/v1/jwt/create/` (`{"username": "...", "password": "..."}`)
- Получение публикаций с пагинацией:
  `GET /api/v1/posts/?limit=10&offset=0`
- Создание публикации (с заголовком `Authorization: Bearer <token>`):
  `POST /api/v1/posts/` (`{"text": "Текст поста", "group": 1}`)
- Подписка на пользователя:
  `POST /api/v1/follow/` (`{"following": "username"}`)
- Поиск подписок:
  `GET /api/v1/follow/?search=username`
