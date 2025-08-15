# Instagram Login Kit

Proyek ini adalah contoh implementasi Login Instagram menggunakan OAuth 2.0 (Instagram Basic Display API).

---

## 📂 Struktur Folder
```
instagram-login-kit/
├── src/
│   ├── app.py               # File utama Flask
│   ├── db.py                # Modul SQLite untuk menyimpan akun
│   ├── oauth_instagram.py   # Proses OAuth Instagram
│
├── requirements.txt         # Dependensi Python
├── .env.example             # Template file environment (App ID, Secret)
└── README.md                # Dokumentasi proyek
```

---

## 🚀 Cara Menjalankan
1. Install dependensi:
```bash
pip install -r requirements.txt
```

2. Buat file `.env` berdasarkan `.env.example`:
```
INSTAGRAM_APP_ID=your_app_id
INSTAGRAM_APP_SECRET=your_app_secret
INSTAGRAM_REDIRECT_URI=http://localhost:5000/callback
```

3. Jalankan server:
```bash
python -m src.app
```

4. Buka browser ke:
```
http://localhost:5000/login
```

---

## 📌 Catatan
- Bisa menyimpan hingga **5 akun Instagram**.
- Token disimpan di database `accounts.db`.
