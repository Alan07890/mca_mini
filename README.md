# Cardo-Fer 🌿

**Cardo-Fer** is an open-source, AI-integrated web platform built with Laravel to help cardamom farmers detect plant diseases early and get actionable treatment recommendations.

## About the Project
Small-scale cardamom growers often face delays in diagnosing crop infections due to limited access to agricultural specialists. Cardo-Fer provides an accessible, responsive web interface where farmers and researchers can analyze cardamom leaf symptoms, identify potential diseases, and follow recommended management practices.

## Tech Stack
- **Backend:** PHP, Laravel Framework
- **Frontend:** Blade Templates, Tailwind CSS, Vite
- **Testing:** PHPUnit
- **AI Integration:** Image-based plant disease detection workflow

## Local Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com
   cd mca_mini
   ```

2. **Install PHP and Node dependencies**
   ```bash
   composer install
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   *(Update your database credentials and any required API keys inside the `.env` file.)*

4. **Run database migrations**
   ```bash
   php artisan migrate
   ```

5. **Start the development servers**
   ```bash
   npm run dev
   php artisan serve
   ```
   Visit `http://127.0.0.1:8000` in your browser.

## Running Tests
```bash
php artisan test
```

## Contributing
Contributions, bug reports, and dataset improvements for cardamom disease classification are welcome. Feel free to open an issue or submit a pull request.

## License
This project is open-sourced under the [MIT License](https://opensource.org).
