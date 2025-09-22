<p align="center">
    <a href="https://laravel.com" target="_blank">
        <img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="300" alt="Laravel Logo">
    </a>
</p>

# 🚗 Erd Car Wash Booking System

Erd sederhana untuk manajemen booking cuci mobil berbasis [Laravel](https://laravel.com).

## ⚙️ Installation & Setup

Jalankan perintah berikut secara berurutan:

```bash
# 1. Clone repository
git clone https://github.com/rendy-ptr/erd-car-wash-booking.git

# 2. Masuk ke folder project
cd erd-car-wash-booking

# 3. Install dependency PHP
composer install

# 4. Install dependency frontend (JS/CSS)
npm install

# 5. Copy file .env
cp .env.example .env

# 6. Generate app key
php artisan key:generate

# 7. Jalankan migrasi database
php artisan migrate

# 8. Jalankan server Laravel
php artisan serve

# 9. Jalankan Vite untuk asset (frontend)
npm run dev
```
