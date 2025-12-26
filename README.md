# Daily Task App

Daily Task App adalah aplikasi web untuk manajemen tugas harian. Pengguna dapat menambahkan, mengedit, menghapus tugas, serta menentukan status (To Do, In Progress, Done) dan prioritas (Low, Medium, High). Dashboard responsif membantu memantau semua tugas dengan mudah.

---

## Cara Jalankan

### Clone Repository

```bash
git clone https://github.com/adeliamj/daily-task-app.git
cd daily-task-app
````

### Backend (Django)

```bash
python -m venv env
env\Scripts\activate

python manage.py migrate
python manage.py runserver
```

### Frontend (Next.js)

```bash
cd frontend
npm install
npm run dev
```

Frontend akan berjalan di: `http://localhost:3000/`
Backend akan berjalan di: `http://127.0.0.1:8000/`
