---

# 📝 **Django Todo App**

A simple and clean Todo application built using **Django**, featuring task creation, status updates, and deletion. 
This project is perfect for beginners learning Django forms, views, templates, and CRUD operations.

---

## 🚀 Features

* Add new todos using Django Forms
* Display all todos in a clean list
* Mark a todo as **completed**
* Delete any todo
* Individual todo detail page
* SQLite database (default Django setup)
* Basic Bootstrap styling

---

## 📂 Project Structure

```
djangoTo-Do/
│── todo/                 # Main app
│   ├── migrations/
│   ├── templates/
│   │   ├── base.html
│   │   ├── todos.html
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   ├── views.py
│
│── todo_site/            # Project settings
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   ├── asgi.py
│
│── db.sqlite3            # Database
│── manage.py
│── README.md
│── .venv/                # Virtual environment
```

---

## 🛠️ Installation & Setup

Follow these steps to run the project on your local machine:

---

### 1️⃣ **Clone the repository**

```
git clone <your-repository-url>
cd djangoTo-Do
```

---

### 2️⃣ **Create & activate a virtual environment**

#### Windows:

```
python -m venv .venv
.venv\Scripts\activate
```

#### Mac / Linux:

```
python3 -m venv .venv
source .venv/bin/activate
```

---

### 3️⃣ **Install dependencies**

```
pip install -r requirements.txt
```

(If you don't have `requirements.txt`, run:

```
pip freeze > requirements.txt
```

)

---

### 4️⃣ **Apply migrations**

```
python manage.py migrate
```

---

### 5️⃣ **Run the development server**

```
python manage.py runserver
```

Open in browser:

```
http://127.0.0.1:8000/
```

---

## 🧩 Main Components

### **Model (Todo)**

* title
* description
* is_done
* date_added

### **Forms**

* Uses Django ModelForm for todo creation.

### **Views**

* Show all todos
* Add new todo
* View single todo
* Mark as done
* Delete a todo

---

## 🖼️ Screenshots

(Add screenshots here, for example:)

```
/screenshots/home.png
/screenshots/detail.png
```

---

## 📌 Future Improvements

* Add user authentication
* Add edit/update functionality
* Improve UI with Bootstrap / Tailwind
* Add categories and due dates
* Add pagination

---

## 🤝 Contributing

Pull requests are welcome!
Feel free to open issues for suggestions or improvements.

---

## 📜 License

This project is open-source and available under the **MIT License**.

---


