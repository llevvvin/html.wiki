Welcome to the html wiki!
🎭 Театральний сайт

Це вебзастосунок для театру, створений з використанням Django. Він дозволяє керувати інформацією про вистави, акторів, повідомлення, продаж квитків і багато іншого.

🔧 Основні можливості
📅 Відображення афіші вистав
🎟 Онлайн-бронювання квитків
🎭 Інформація про акторів театру
💬 Форум / повідомлення для глядачів
📥 Подання заявок на участь у постановках
🔐 Авторизація для адміністрації театру
🧱 Моделі
Performance: інформація про виставу (дата, жанр, опис)
Actor: актори, що беруть участь у виставах
Message: повідомлення / коментарі відвідувачів
Ticket: електронні квитки
User: вбудована модель Django для авторизації
🖥 Сторінки
/ — головна сторінка з інформацією про театр
/performances/ — афіша
/actors/ — список акторів
/forum/ — форум глядачів
/tickets/ — сторінка замовлення квитків
/apply/ — подача заявки актором
/admin/ — адміністративна панель
🛠 Технології
Django 4+
Python 3.10+
HTML5, CSS3
JavaScript (AJAX для форми заявок)
SQLite (або PostgreSQL/MySQL)
⚙️ Встановлення
git clone https://github.com/your_username/theater_site.git
cd theater_site
python -m venv venv
source venv/bin/activate  # або venv\Scripts\activate на Windows
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
📂 Структура
theater_site/
├── theater/           # Основна логіка сайту
│   ├── models.py      # Моделі
│   ├── views.py       # Представлення
│   ├── urls.py        # Маршрути
│   ├── templates/     # Шаблони
│   └── static/        # Статичні файли
├── manage.py
└── requirements.txt
