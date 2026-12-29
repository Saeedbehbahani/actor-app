# Bilingual Artist Portfolio Website

A responsive, Persian/English portfolio website built with PHP, designed for an independent film and television professional. This repository is a **sanitized public showcase** of the implementation (source snapshot based on release 2.2.0). Production credentials, client biography data, private uploads and client-owned media are intentionally excluded.

## Live project

[Mehdi Golabi — bilingual artist portfolio](https://mehdigolabi.ir)

Client-owned production content and media are omitted from this public source snapshot.

## Developed by

**Saeed Behbahani** — website architecture, UI implementation, bilingual content system, admin dashboard, media workflows and technical SEO implementation.

## Project highlights

- Persian (RTL) and English (LTR) experiences with dedicated language routes.
- Responsive portfolio pages for biography, acting, directing, artistic activities, interviews and gallery.
- JSON-backed content architecture with separate language data.
- Admin dashboard for editing page content, metadata, works, posters, images and videos.
- Media upload, replacement, thumbnail and gallery workflows.
- Page-level titles and descriptions, canonical URLs, `hreflang`, JSON-LD structured data, and sitemap/robots templates.
- Session hardening, CSRF validation, login throttling and password hashing.
- Apache rewrite and security headers.

## Technology

- PHP 8.1+
- JSON file-based content storage
- HTML, CSS and vanilla JavaScript
- Apache with `mod_rewrite`

## Repository contents

- `source/actor-portfolio-source.tar.gz` — sanitized source archive, including PHP application files, admin modules, styles, scripts and example configuration/data templates.
- `README.fa.md` — Persian project overview.

## Security and privacy boundary

The public snapshot does **not** include:

- `config/admin.php`, admin usernames, password hashes, salts or runtime authentication files.
- Production JSON content, personal biography details or client-specific admin data.
- Client photographs, posters, videos, profile images, gallery uploads or other media assets.
- Production host configuration, live `robots.txt`, or the live sitemap.

The archive contains `.example` configuration and data templates only. Do not upload production credentials, client data or media to a public repository.

## Running locally

This is a source showcase, not a ready-to-deploy production package. To run a local copy:

1. Download and extract `source/actor-portfolio-source.tar.gz`.
2. Copy `config/admin.php.example` to `config/admin.php`.
3. Generate a password hash using PHP: `php -r "echo password_hash('YOUR_LONG_PASSWORD', PASSWORD_DEFAULT), PHP_EOL;"` and place it in the config file.
4. Copy `data/content.example.json` to `data/content.json`, `data/content-en.example.json` to `data/content-en.json`, `data/gallery.example.json` to `data/gallery.json`, and `data/media.example.json` to `data/media.json`.
5. Configure your own canonical domain and add media you own or are licensed to use.
6. Ensure `data/` and `assets/uploads/` are writable by the PHP process and remain protected from direct access where appropriate.

## Attribution and reuse

This repository is public for portfolio and review purposes. Unless a separate written permission is provided, all rights are reserved; publication does not grant permission to reuse the source, branding, client content or media.
