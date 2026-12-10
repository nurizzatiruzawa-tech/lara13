# Lara13

A Laravel 13 web application built with the official Laravel Livewire starter kit, featuring authentication, two-factor authentication (2FA), passkeys, and user settings.

## Tech Stack

- **Backend:** PHP 8.3+, Laravel 13, Laravel Fortify
- **Frontend:** Livewire 4, Flux UI, Tailwind CSS v4, Vite (`vite-plus`)
- **Authentication & Security:** Login, Registration, Email Verification, Password Reset, 2FA, and Passkeys (`@laravel/passkeys`)
- **Tooling & Testing:** Pest 5, Larastan (PHPStan), Laravel Pint

---

## Prerequisites

Make sure your environment has the following installed before setting up the project:

- **PHP** `>= 8.3` (PHP 8.4 recommended) with standard Laravel extensions (`bcmath`, `ctype`, `curl`, `dom`, `fileinfo`, `mbstring`, `openssl`, `pcre`, `pdo`, `pdo_sqlite` / `pdo_mysql` / `pdo_pgsql`, `tokenizer`, `xml`)
- **Composer** `v2`
- **Node.js** `>= 22` and **npm**
- **Git**
- **Database:** SQLite (default, no extra server required) or MySQL / MariaDB / PostgreSQL

---

## Quick Installation (SQLite — Default)

If you want to get up and running quickly using SQLite:

```bash
# 1. Clone the repository
git clone https://github.com/nurizzatiruzawa-tech/lara13.git
cd lara13

# 2. Run the automated setup script
composer setup
```

`composer setup` automatically runs:
1. `composer install`
2. Copies `.env.example` to `.env` (if `.env` does not exist)
3. `php artisan key:generate`
4. `php artisan migrate --force`
5. `npm install`
6. `npm run build`

> **Note:** If `php artisan migrate` prompts or fails because `database/database.sqlite` does not exist on your system, create it first with `touch database/database.sqlite` and re-run `php artisan migrate`.

---

## Manual Installation (Custom Environment / MySQL / PostgreSQL)

Follow these steps if you want to configure your own database (e.g., MySQL, MariaDB, or PostgreSQL) or customize `.env` before running migrations:

1. **Clone the repository**
   ```bash
   git clone https://github.com/nurizzatiruzawa-tech/lara13.git
   cd lara13
   ```

2. **Install PHP dependencies**
   ```bash
   composer install
   ```

3. **Create your environment file and application key**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Configure `.env`**

   Update `.env` to match your environment:
   ```env
   APP_NAME="Lara13"
   APP_ENV=local
   APP_DEBUG=true
   APP_URL=http://localhost:8000
   ```

   - **Option A: SQLite (default)**
     ```env
     DB_CONNECTION=sqlite
     ```
     Create the database file if it doesn't exist yet:
     ```bash
     touch database/database.sqlite
     ```

   - **Option B: MySQL / MariaDB**
     ```env
     DB_CONNECTION=mysql
     DB_HOST=127.0.0.1
     DB_PORT=3306
     DB_DATABASE=lara13
     DB_USERNAME=root
     DB_PASSWORD=your_password
     ```

   - **Option C: PostgreSQL**
     ```env
     DB_CONNECTION=pgsql
     DB_HOST=127.0.0.1
     DB_PORT=5432
     DB_DATABASE=lara13
     DB_USERNAME=postgres
     DB_PASSWORD=your_password
     ```

5. **Run database migrations (and optional seeders)**
   ```bash
   php artisan migrate
   ```

   *(Optional)* Seed a default test user:
   ```bash
   php artisan db:seed
   ```
   This creates a sample user (`DatabaseSeeder`):
   - **Email:** `test@example.com`
   - **Password:** `password`

6. **Install Node dependencies and build frontend assets**
   ```bash
   npm install
   npm run build
   ```

---

## Running the Application

### Development Mode (Recommended)

Start the Laravel server, queue listener, Pail log tailing, and Vite dev server concurrently with one command:

```bash
composer dev
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

### Running Processes Separately

If you prefer separate terminal windows (or are using Laravel Herd / Valet / Nginx):

```bash
# Terminal 1: Laravel HTTP server (skip if using Herd/Valet/Nginx)
php artisan serve

# Terminal 2: Vite hot-reload asset server
npm run dev

# Terminal 3 (optional): Queue worker
php artisan queue:listen --tries=1
```

---

## Testing & Code Quality

Run the full CI check suite (config clear, Pint style check, PHPStan static analysis, and Pest tests):

```bash
composer test
```

Individual commands:

| Command | Description |
| :--- | :--- |
| `php artisan test` | Run the Pest test suite (uses in-memory SQLite by default) |
| `composer lint` | Auto-format PHP code using Laravel Pint |
| `composer lint:check` | Check PHP formatting without modifying files |
| `composer types:check` | Run PHPStan / Larastan static analysis |

---

## Production Deployment Notes

When deploying to a staging or production server:

1. Update `.env` for production:
   ```env
   APP_ENV=production
   APP_DEBUG=false
   APP_URL=https://your-domain.com
   ```
   > **Note:** Passkeys (WebAuthn) require HTTPS in production (`localhost` works in local development).

2. Install production dependencies and build assets:
   ```bash
   composer install --no-dev --optimize-autoloader
   npm ci
   npm run build
   ```

3. Run migrations and cache framework files:
   ```bash
   php artisan migrate --force
   php artisan optimize
   ```

4. Ensure `storage/` and `bootstrap/cache/` are writable by your web server user, and run a queue worker (e.g., via Supervisor) since `QUEUE_CONNECTION=database` is enabled by default.
