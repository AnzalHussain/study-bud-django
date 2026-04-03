# StudyBud 📚

A Discord-like web application for creating and joining study rooms, built with Django.

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Django](https://img.shields.io/badge/Django-5.2-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## 🚀 Features

- **User Authentication** - Register, login, and logout functionality
- **Study Rooms** - Create, update, and delete study rooms by topic
- **Real-time Messaging** - Send messages within study rooms
- **Topic Filtering** - Browse rooms by topics
- **Search Functionality** - Search rooms by name, topic, or description
- **User Profiles** - View user activity and their created rooms
- **Participant Tracking** - See who's participating in each room

## 🛠️ Tech Stack

- **Backend:** Django 5.2
- **Database:** SQLite
- **Frontend:** HTML, CSS, Django Templates
- **Authentication:** Django's built-in auth system

## 📁 Project Structure

```
studybud/
├── base/                   # Main application
│   ├── models.py          # Database models (Room, Topic, Message)
│   ├── views.py           # View functions
│   ├── forms.py           # Django forms
│   ├── urls.py            # URL routing
│   └── Templates/         # App-specific templates
├── studybud/              # Project configuration
│   ├── settings.py        # Django settings
│   └── urls.py            # Root URL configuration
├── Templates/             # Global templates
├── static/                # Static files (CSS, JS, images)
├── manage.py              # Django management script
└── db.sqlite3             # SQLite database
```

## 🏃‍♂️ Getting Started

### Prerequisites

- Python 3.x
- pip (Python package manager)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/studybud.git
   cd studybud
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv myenv
   ```

3. **Activate the virtual environment**
   
   - Windows:
     ```bash
     myenv\Scripts\activate
     ```
   - macOS/Linux:
     ```bash
     source myenv/bin/activate
     ```

4. **Install dependencies**
   ```bash
   pip install django
   ```

5. **Run database migrations**
   ```bash
   python manage.py migrate
   ```

6. **Create a superuser (optional)**
   ```bash
   python manage.py createsuperuser
   ```

7. **Start the development server**
   ```bash
   python manage.py runserver
   ```

8. **Open your browser** and navigate to `http://127.0.0.1:8000/`

## 📊 Database Models

### Topic
- `name` - Topic name (e.g., Python, JavaScript, Django)

### Room
- `host` - User who created the room
- `topic` - Associated topic
- `name` - Room name
- `description` - Room description
- `participants` - Users participating in the room
- `created` / `updated` - Timestamps

### Message
- `user` - Message author
- `room` - Associated room
- `body` - Message content
- `created` / `updated` - Timestamps

## 🔗 API Endpoints

| Endpoint | Description |
|----------|-------------|
| `/` | Home page with room listing |
| `/login/` | User login |
| `/logout/` | User logout |
| `/register/` | User registration |
| `/room/<id>/` | Individual room view |
| `/profile/<id>/` | User profile |
| `/create-room/` | Create new room |
| `/update-room/<id>/` | Update existing room |
| `/delete-room/<id>/` | Delete room |
| `/delete-message/<id>/` | Delete message |

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Inspired by Discord's room/channel functionality
- Built as a learning project for Django web development

---

⭐ Star this repo if you find it helpful!
