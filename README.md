# 📝 FastAPI Todo List Application

A clean and scalable Todo List API built using **FastAPI**. This project demonstrates how to design RESTful APIs with proper structure, authentication, and database integration. It’s ideal for learning backend development concepts like CRUD operations, dependency injection, and API testing.

---

## 🚀 Features

* User registration and authentication (JWT-based)
* Create, update, delete, and fetch todos
* Each user manages their own todo list
* Secure API endpoints with authentication
* Database integration using SQLAlchemy
* Clean and modular project structure
* Easy testing with Pytest

---

## 🛠️ Tech Stack

* **Backend Framework:** FastAPI
* **Database:** PostgreSQL / SQLite
* **ORM:** SQLAlchemy
* **Authentication:** JWT (JSON Web Tokens)
* **Testing:** Pytest
* **Server:** Uvicorn

---

## 📁 Project Structure

```
TodoApp/
│── app/
│   ├── main.py          # Entry point
│   ├── models.py        # Database models
│   ├── schemas.py       # Pydantic schemas
│   ├── database.py      # DB connection
│   ├── routers/         # API routes
│   ├── auth/            # Authentication logic
│   └── utils/           # Helper functions
│
│── test/                # Test cases
│── requirements.txt
│── README.md
```

---

## ⚙️ Installation

1. Clone the repository:

```
git clone https://github.com/your-username/todo-fastapi.git
cd todo-fastapi
```

2. Create virtual environment:

```
python -m venv venv
venv\Scripts\activate   # Windows
```

3. Install dependencies:

```
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```
uvicorn app.main:app --reload
```

Open your browser:

```
http://127.0.0.1:8000/docs
```

Interactive API docs will be available using Swagger UI.

---

## 🔐 Authentication Flow

1. User registers with email & password
2. Logs in to receive JWT token
3. Token is used to access protected routes
4. Each request validates user identity

---

## 📌 API Endpoints

### Auth

* `POST /register` → Register new user
* `POST /login` → Login and get token

### Todos

* `GET /todos` → Get all todos
* `POST /todos` → Create todo
* `PUT /todos/{id}` → Update todo
* `DELETE /todos/{id}` → Delete todo

---

## 🧪 Running Tests

```
pytest
```

---

## 💡 Example Use Case

Think of this app like a personal notebook:

* You sign up (create account)
* You log in (prove identity)
* You write tasks (create todos)
* You edit or delete tasks anytime

Each user has their own private notebook.

---

## 📈 Future Improvements

* Add task deadlines and reminders
* Pagination for large todo lists
* Role-based access control (admin/user)
* Docker support for deployment
* CI/CD pipeline integration

---

## 🤝 Contribution

Feel free to fork this project and improve it. Pull requests are welcome.

---

## 📄 License

This project is open-source and available under the MIT License.
