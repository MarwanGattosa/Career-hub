# 💼 Career Hub - Full-Stack Job Portal & Career Platform

<p align="center">
  <img src="1797296633479.jpg" alt="Career Hub Banner" width="100%">
</p>

<p align="center">
  <strong>A full-stack, Dockerized web application designed to connect job seekers with top employers, featuring job discovery, application tracking, and candidate profile management.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
</p>

---

## 🌟 Key Features

### 👤 For Job Seekers
* **Advanced Job Search:** Filter listings by category, location, job type (Full-time, Part-time, Remote, Hybrid), and salary range.
* **Candidate Profiles:** Build professional profiles with resume upload, work experience, skill tags, and contact details.
* **One-Click Applications:** Apply instantly to open roles and attach tailored cover letters or resumes.
* **Application Tracker:** Real-time dashboard to monitor application statuses (Applied, Under Review, Interview, Offered, Rejected).

### 🏢 For Employers & Recruiters
* **Job Posting & Management:** Create, publish, update, and archive job postings with detailed job descriptions and requirements.
* **Applicant Tracking Dashboard (ATS):** Review applicant profiles, view resumes, and move candidates through the hiring pipeline.
* **Company Branding:** Customize company overview, industry, size, website, and active job openings.

### 🛡️ Core System Features
* **Role-Based Authentication:** Secure middleware separating Candidates, Employers, and Administrators.
* **Responsive Modern UI:** Fully custom responsive design built with Tailwind CSS.
* **Pre-configured Database:** Complete schema and seed data loaded via `career.sql`.
* **Containerized Environment:** Fully Dockerized setup for consistent development and seamless deployment.

---

## 🛠️ Tech Stack & Architecture

* **Backend Framework:** Laravel (PHP 8.x)
* **Frontend Design:** Tailwind CSS, Blade Templating, Alpine.js / Vanilla JS
* **Database:** MySQL 8.x (Relational schema via `career.sql`)
* **Environment Orchestration:** Docker & Docker Compose
* **Dependency Management:** Composer (PHP), NPM (Node.js)

---

## 🚀 Installation & Local Setup

### Option 1: Running with Docker (Recommended)

Make sure you have [Docker](https://www.docker.com/) and Docker Compose installed.

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/MarwanGattosa/Career-hub.git](https://github.com/MarwanGattosa/Career-hub.git)
   cd Career-hub
   
   2. Prepare Environment File:
      cp .env.example .env

   3. Spin Up Containers:
      docker-compose up -d --build
   
   4. Install Dependencies & Generate Key:
    docker-compose exec app composer
   install
   docker-compose exec app npm install &&      docker-compose exec app npm run build
   docker-compose exec app php artisan   key:generate

   5.Import the pre-configured database
      from the included SQL dump into the
      container:
     docker-compose exec -T db mysql -u root -p[YOUR_DB_PASSWORD] career < career.sql

   6.Access the App:
     Open http://localhost:8000 in your browser.

   📁 Repository Structure

   ├── app/                  # Core Laravel application logic (Models, Controllers, Middleware)
├── bootstrap/            # Application bootstrap and caching configuration
├── config/               # Application configuration files
├── database/             # Database migrations, seeders, and factories
├── resources/            # Views (Blade templates), CSS (Tailwind), JS assets
├── routes/               # HTTP Web & API routes
├── Dockerfile            # Multi-stage Docker build file
├── docker-compose.yml    # Container definitions (App, MySQL)
├── career.sql            # Core database dump & relational schema
├── tailwind.config.js    # Tailwind UI styling configuration
└── README.md             # Project documentation & guide

🤝 Contributing
Contributions are always welcome!
​1. Fork the Project
​2. Create your Feature Branch (git checkout -b feature/AmazingFeature)
​3. Commit your Changes (git commit -m 'Add some AmazingFeature')
​4. Push to the Branch (git push origin feature/AmazingFeature)
​5. Open a Pull Request



