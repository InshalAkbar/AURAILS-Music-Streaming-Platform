# AURAILS — Music Streaming Platform

A full-stack music streaming web application built with **Laravel 11, MySQL, and Bootstrap 5**. Designed for smooth audio discovery, playback, and library management.

## ✨ Key Features
- **Music Streaming Player** — Clean audio playback interface with track controls.
- **Catalog & Discovery** — Browse songs, albums, and artists with responsive layouts.
- **Admin / Content Management** — Manage uploaded tracks, metadata, and categories.
- **User Experience** — Dark-themed modern UI built with Bootstrap 5.

## 🛠 Tech Stack
- **Backend:** PHP, Laravel 11
- **Database:** MySQL
- **Frontend:** Blade, HTML5, CSS3, Bootstrap 5, JavaScript

## 💻 Local Setup
```bash
git clone [https://github.com/InshalAkbar/AURAILS-Music-Streaming-Platform.git](https://github.com/InshalAkbar/AURAILS-Music-Streaming-Platform.git)
cd AURAILS-Music-Streaming-Platform

composer install
cp .env.example .env
php artisan key:generate

# Configure database credentials in .env
php artisan migrate --seed
php artisan serve
