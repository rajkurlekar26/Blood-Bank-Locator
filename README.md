# Blood Bank Locator

Blood Bank Locator is a mini web project that helps users discover nearby blood banks and lets admins register/login to add blood bank details.

### What this project does
- **Public view**: Open the dashboard and allow **browser geolocation** to see your detected suburb and a map of blood banks.
- **Admin flow**: Admins can **register** and **log in** (PHP + MySQL). After login, they can submit blood bank details which are appended to a CSV file.

### Tech stack
- **Frontend**: HTML, CSS, Bootstrap 4, JavaScript
- **Backend**: PHP (form handling + auth)
- **Database**: MySQL (admin users)
- **Data store for blood banks**: `bank_deets.csv`
- **APIs / embeds**:
  - OpenCage reverse geocoding (used in `location.js`)
  - Atlist embedded map (used in `homepage.html`)

### Project structure (key files)
- **Landing page**: `index.html`
- **Public dashboard**: `homepage.html`
  - Loads `location.js` to show the detected suburb
  - Embeds an Atlist map via `<iframe>`
- **Admin register page**: `register.html` → submits to `register.php`
- **Admin login page**: `login.html` → submits to `login.php`
- **Admin “add blood bank” form**: `register_test.php` (appends rows to `bank_deets.csv`)
- **DB connection**: `conn.php`
- **Seed/example blood banks**: `bank_deets.csv`
- **Node test script (optional/experimental)**: `logic.js` (tests MySQL query using Node’s `mysql` package)

## Getting started (local setup)

### Prerequisites
- **PHP** (e.g., XAMPP/WAMP/MAMP or system PHP)
- **MySQL**
- (Optional) **Node.js** if you want to run `logic.js`

### 1) Create the MySQL database + table
This project expects a MySQL database named **`blood bank`** and a `user` table used by `register.php`/`login.php`.

Run something like this in MySQL:

```sql
CREATE DATABASE IF NOT EXISTS `blood bank`;
USE `blood bank`;

CREATE TABLE IF NOT EXISTS `user` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `username` VARCHAR(100) NOT NULL,
  `phone` BIGINT NOT NULL,
  `email` VARCHAR(255) NOT NULL,
  `password` VARCHAR(255) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uniq_username` (`username`)
);
```

### 2) Configure DB credentials
Edit `conn.php` if your MySQL host/user/password differ:
- **Host**: `localhost`
- **User**: `root`
- **Password**: *(empty by default)*
- **Database**: `blood bank`

### 3) Ensure CSV is writable
`register_test.php` appends new rows to `bank_deets.csv`. Make sure the file is writable by your PHP server process.

### 4) Run the project
You have two easy options:

- **Option A (recommended for beginners)**: Use XAMPP/WAMP/MAMP
  - Put the project folder inside your web root (e.g. XAMPP `htdocs`)
  - Start **Apache** + **MySQL**
  - Open `index.html` (or navigate to it via `http://localhost/...`)

- **Option B**: PHP built-in server (from the project directory)

```bash
php -S localhost:8000
```

Then open `http://localhost:8000/index.html`.

## How to use

### Public (user)
1. Open `index.html`
2. Click **Blood Bank**
3. Allow **location permission** in your browser
4. The page will display your detected suburb and show the embedded map

### Admin
1. Open `register.html` to create an admin account
2. Log in via `login.html`
3. After login you’re redirected to `register_test.php`
4. Submit a blood bank entry (name, address, lat/long, notes) — it will be appended to `bank_deets.csv`

## Optional: run the Node DB test script
`logic.js` is a small Node script that queries `select * from user` using the `mysql` npm package.

```bash
npm install
node logic.js
```

## Notes / limitations
- **Security**: passwords are stored and compared as **plain text** and SQL queries are not parameterized (demo-only; do not use as-is in production).
- **Sessions**: `login.php` assigns `$_SESSION[...]` but does not call `session_start()` (sessions aren’t relied on elsewhere in the current code).
- **API key**: `location.js` contains an OpenCage API key inline. For a public GitHub repo, you should replace this with your own key and/or move it server-side.
- Some navbar links (e.g. `aboutus.html`) appear referenced but are not present in this repository snapshot.

## Credits
UI footer credits list: Arjun, Rajvardhan, Shreyash, Sujit.

## License
ISC (per `package.json`).


