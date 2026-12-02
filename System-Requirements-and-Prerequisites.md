# System Requirements & Prerequisites (SubjectsPlus v4.7.1)

Before installing or upgrading to **SubjectsPlus v4.7.1**, ensure your server environment meets the following software, extension, and permission requirements.

---

## 1. Supported Platforms & Web Servers

SubjectsPlus v4.7.1 is tested and verified across Linux (Ubuntu 24.04 LTS, Debian, RHEL/Rocky) and Windows 10/11 (WampServer / XAMPP) environments.

- **Apache HTTP Server 2.4+**
  - `mod_rewrite` must be enabled (`sudo a2enmod rewrite`).
  - `AllowOverride All` must be configured for the SubjectsPlus VirtualHost directory so `.htaccess` routing and security rules take effect.
- **Nginx (1.18+)**
  - Must be configured with `try_files` / front-controller rewrite rules and rules blocking direct web access to internal directories (`control/includes/`, `lib/`, etc.).

---

## 2. PHP Runtime & Extensions

- **PHP Version:** **8.1, 8.2, 8.3, 8.4, or 8.5**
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
sudo apt install -y php php-mysql php-mbstring php-xml php-curl php-gd php-zip php-intl
sudo apt install -y mariadb-server mariadb-client
sudo mysql_secure_installation
```

### Verification

```bash
php -v
apache2 -v
mariadb -v
```

---

## 3. Database Server

- **MariaDB:** **10.11+** or **11.x**, **or**
- **MySQL:** **8.0+** or **8.4+**
- **Character Set & Collation:** `utf8mb4` (`utf8mb4_unicode_ci` or `utf8mb4_0900_ai_ci`)
- **Database User Privileges:** Create a dedicated database and user with full schema and data privileges (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `ALTER`, `INDEX`, `DROP`) so `control/installer/` can initialize or migrate tables.

---