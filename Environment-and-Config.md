# 🌱 Environment and Config

Morphine separates **environment variables** (like DB credentials, allowed directories, etc.) from **application configuration** (routes, channels, rules, authentication, roles, etc.) for security, clarity, and ease of upgrade.

---

## 📄 .env — Environment Variables

- Located at the project root (`.env`)
- Stores sensitive data: **DB credentials**, API keys, and framework-level settings
- Never committed to version control (add `.env` to `.gitignore`)
- Created automatically by the CLI installer, or copy from `.env.example`
- Example:

  ```ini
  DB_HOST=127.0.0.1
  DB_NAME=morphine_app
  DB_USER=root
  DB_PASS=yourpassword
  DOWNLOAD_ALLOWED_DIRS=/uploads,/public_files
  # Add any other environment-level settings here
  ```
- `DOWNLOAD_ALLOWED_DIRS` controls which directories are permitted for secure file downloads (see [Framework Utils](./17.-Framework-Utils.md)).

---

## 🗂 Application/config/ — App Configuration

All app-specific config is in `Application/config/`:
- `routes.php` — Route definitions (URL to channel mapping)
- `channels.php` — Channel and surface definitions (core of Morphine's routing and access control)
- `rules.php` — Validation rules (as closures, for input validation)
- `auth.php` — Authentication provider config (local, OAuth, session key, user table, role column, etc.)
- `roles.php` — Role-based access control (array of closures for custom roles)
- `files.php` — File operations security (allowed directories for create, delete, etc.)
- Add more as needed for your app (e.g., feature toggles, service endpoints, etc.)

**All config files are standard PHP returning arrays or closures.**
- You can use any logic, closures, or structure you want in your config files.
- **Never edit files in `/Base` for app setup or config.**

---

## 🛡️ File Operations Security: files.php

All file operations (create, rename, delete, copy, move, upsert) are strictly limited to directories you specify in `Application/config/files.php`:

```php
return [
    'ALLOWED_DIRS' => [
        '/uploads',
        '/public_files',
    ],
];
```

- Any attempt to access or modify files outside these directories is blocked.
- All paths are sanitized and validated to prevent traversal, symlink, and privilege attacks.
- See [File Operations](./File-Operations.md) for full details on industrial-grade security and best practices.

---

## 🚀 Onboarding & .env.example

- New developers should copy `.env.example` to `.env` and fill in their credentials
- The installer (`php Base/CLI/morph.php install`) will also create or update `.env` and set up the database

---

## 🛡️ Never Edit Core Files

- All app setup and config is outside `/Base` (core)
- This makes upgrades safe and onboarding easy
- If you need new config, add a file to `Application/config/`

---

## 🛠️ Troubleshooting: Missing .env

- If `.env` is missing, Morphine will show a clear error message in the browser or CLI
- To fix: run the install command or copy `.env.example` to `.env` and fill in your credentials

---

## ♻️ Composer Autoload

- If you add new classes or config files, run:
  ```bash
  composer dump-autoload
  ```
  to refresh Composer's autoloader

---

## 🔑 Authentication, Roles, and Validation

- **Authentication** is configured in `Application/config/auth.php` (see [Security](./13.-Security.md) and [Framework Utils](./17.-Framework-Utils.md)).
- **Roles** are defined as closures in `Application/config/roles.php` (see [Security](./13.-Security.md)).
- **Validation rules** are defined as closures in `Application/config/rules.php` (see [Validation Rules](./11.-Validation-Rules.md)).
- All access control, validation, and authentication logic is centralized in config files—no need to touch core code.

---

## 📚 More Info

- See [Getting Started](./01.-Getting-Started.md) for installation
- See [Project Structure](./02.-Project-Structure.md) for layout
- See [Validation Rules](./11.-Validation-Rules.md) for rules system
- See [Security Practices](./13.-Security.md) for security and authentication
- See [Framework Utils](./17.-Framework-Utils.md) for file upload/download and utility features
- See [CLI](./15.-CLI.md) for command-line usage

--- 