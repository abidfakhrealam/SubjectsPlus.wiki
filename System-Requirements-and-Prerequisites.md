# System Requirements & Prerequisites

Before installing or upgrading to **SubjectsPlus v4.7.1**, ensure your server environment meets the following software, extension, and permission requirements.

---

## 1. Supported Platforms & Web Servers

SubjectsPlus v4.7.1 is tested and verified across Linux (Ubuntu 24.04 LTS, Debian, RHEL/Rocky) and Windows 10/11 (WampServer / XAMPP) environments.

- **Apache HTTP Server 2.4+**
  - Modules `rewrite`, `headers`, `proxy_fcgi`, and `setenvif` must be enabled (`sudo a2enmod rewrite headers proxy_fcgi setenvif`).
  - `AllowOverride All` must be configured for the SubjectsPlus VirtualHost directory so `.htaccess` routing and security rules take effect.
- **Nginx (1.18+)**
  - Use the shipped `docs/server/nginx-subjectsplus.conf`, which provides the `try_files` / front-controller rewrite rules and blocks direct web access to internal directories (`control/includes/`, `lib/`, `tools/`, `assets/records/`, etc.).
- **PHP-FPM** is required for Nginx and recommended for Apache.

---

## 2. PHP Runtime & Extensions

- **PHP Version:** **8.2, 8.3, 8.4, or 8.5** (8.1 still runs but no longer receives security updates)
- **Required Extensions:**
  - `pdo` and `pdo_mysql` — primary database abstraction layer
  - `mysqli` — installer checks and legacy database compatibility
  - `mbstring` — UTF-8 multi-byte string processing
  - `json` — configuration parsing, API endpoints, and pluslet serialization
  - `curl` — link checker, RSS/Atom feeds, oEmbed, and external API requests
  - `xml`, `dom`, and `simplexml` — XML exports, sitemaps, and feed parsing
  - `gd` — image uploads, resizing, and thumbnail generation
  - `session` — administrative authentication and session handling
  - `openssl` — HTTPS connections, SMTP TLS, and secure token generation
  - `fileinfo` — MIME-type validation for uploaded assets
- **Recommended Extensions:**
  - `zip` — packaging exports and backups
  - `intl` — locale-aware string sorting and formatting

### Quick Install on Ubuntu / Debian (LAMP)

```bash
sudo apt update
sudo apt install -y apache2 php-fpm php-mysql php-mbstring php-xml php-curl php-gd php-zip php-intl unzip
sudo apt install -y mariadb-server mariadb-client
sudo mariadb-secure-installation
```

### Verification

```bash
php -v
php -m        # confirm the required extensions are listed
apachectl -v
mariadb --version
```

---

## 3. Database Server

- **MariaDB:** **10.11+** or **11.x**, **or**
- **MySQL:** **8.4+** (8.0 is end-of-life)
- **Character Set & Collation:** `utf8mb4` with `utf8mb4_unicode_ci` (`utf8mb4_0900_ai_ci` is also fine on MySQL)
- **Database User Privileges:** Create a dedicated database and user with full privileges on that database (`GRANT ALL PRIVILEGES ON subjectsplus.*`), so `control/installer/` can initialize or migrate tables.

---