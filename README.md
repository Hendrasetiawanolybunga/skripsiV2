

````markdown
# 🛒 Proyek Barokah (Django E-Commerce)

Proyek ini dibangun menggunakan Django dengan Jazzmin untuk Admin, dan Celery/Redis untuk manajemen tugas asinkron (Notifikasi, Diskon Otomatis, dan Tugas Latar Belakang).

## 🚀 Cara Menjalankan Aplikasi (Setup Development)

Untuk menjalankan semua fungsionalitas aplikasi (Web, Admin, Notifikasi Real-time, dan Tugas Terjadwal) secara penuh, Anda perlu menjalankan **empat terminal** secara simultan.

### Prasyarat

Pastikan Anda telah menginstal dan menjalankan layanan **Redis Server** (berjalan di port default `6379`).

### 1. Aktivasi Environment

Buka terminal pertama, navigasi ke direktori utama proyek, dan aktifkan *virtual environment* Anda:

```bash
# Ganti dengan nama environment Anda jika berbeda
source env1/bin/activate
# atau
.\env1\Scripts\activate
````

Semua perintah berikut diasumsikan dijalankan di dalam *virtual environment* (`(env1)`).

-----

## 💻 Jalankan 4 Terminal

Buka empat jendela terminal terpisah.

### Terminal 1: Web Server (Django)

Terminal ini menjalankan aplikasi web utama, melayani permintaan HTTP, dan menampilkan Dasbor Admin.

```bash
python manage.py runserver 8001
```

  * **Tujuan:** Mengakses aplikasi melalui *browser* di `http://127.0.0.1:8001/`.
  * **Catatan:** Menggunakan port `8001` sesuai konfigurasi Anda.

-----

### Terminal 2: Celery Worker (Pemroses Tugas Asinkron)

Terminal ini bertanggung jawab untuk **mengeksekusi tugas-tugas** yang dikirim ke antrian Redis secara *real-time* (misalnya, Notifikasi, Diskon Manual).

```bash
celery -A ProyekBarokah worker --loglevel=info -P solo
```

  * **Tujuan:** Memproses tugas seperti `send_notification_task` yang dipicu oleh aktivitas pengguna atau admin.
  * `--loglevel=info -P solo`: Mode solo direkomendasikan untuk pengembangan dan *debugging* Windows.

-----

### Terminal 3: Celery Beat (Penjadwal Tugas Terjadwal)

Terminal ini bertindak sebagai "detak jantung" yang **memicu tugas-tugas terjadwal** sesuai interval yang ditentukan (misalnya, setiap hari pada tengah malam).

```bash
celery -A ProyekBarokah beat -l info --scheduler django_celery_beat.schedulers.DatabaseScheduler
```

  * **Tujuan:** Memastikan tugas harian seperti **`check_birthday_and_loyalty_task`** (Diskon Ulang Tahun Otomatis) dieksekusi tepat waktu.

-----

### Terminal 4: Redis Server (Broker Pesan & Channel Layer)

Terminal ini menjalankan **Broker Pesan** (Antrian Tugas Celery) dan **Channel Layer** (Notifikasi Real-time/Websockets). Redis harus berjalan sebelum Celery dan Server Web dapat berfungsi penuh.

**Jika Redis diinstal secara lokal:**

```bash
redis-server
```

  * **Tujuan:** Menyediakan antrian (broker) yang menghubungkan Celery Beat/Web dengan Celery Worker, serta menangani komunikasi WebSocket (*real-time notification*).

-----

### 🛑 Penting\! (Jika Notifikasi Gagal)

Jika Anda mengalami masalah notifikasi *real-time* meskipun semua Celery berjalan, pastikan `ASGI_APPLICATION` di `settings.py` sudah dikonfigurasi dengan benar, dan Anda telah menginstal `channels` dan `channels-redis`. (Masalah ini seharusnya sudah teratasi).

```python
# settings.py
ASGI_APPLICATION = 'ProyekBarokah.asgi.application'
CHANNEL_LAYERS = {
    'default': {
        'BACKEND': 'channels_redis.core.RedisChannelLayer',
        'CONFIG': {
            'hosts': [('127.0.0.1', 6379)],
        },
    },
}
```