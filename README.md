# Invoice System

A **Laravel 7** invoice management system: issue and track invoices by payment status, archive them, attach files, and generate invoice/customer reports with Excel export.

## What's included

- **Invoices** — full CRUD with section/product selection (AJAX product lookup by section), printable invoices, and payment-status views: paid, unpaid, partially paid, and post-paid (deferred).
- **Invoice archive** — archived invoices with restore-style management.
- **Attachments** — upload files per invoice, view/download them, and delete attachments.
- **Sections & products** management.
- **Reports** — invoices report and customers report with search.
- **Excel export** of invoices via Maatwebsite Excel.
- **Notifications** — database notifications with a mark-all-read action.
- **Users, roles & permissions** — Spatie Laravel Permission, with permission-gated sections (Arabic permission names) for unpaid/part-paid/post-paid invoices, archive, sections, and products.
- **Charts** — Chart.js integration via `fx3costa/laravelchartjs`.
- A MySQL dump (`invoice_system.sql`) is included alongside the migrations.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 7.2.5+ / 8.0+, Laravel 7 |
| Frontend | Blade, Bootstrap 4, Vue 2, Laravel Mix |
| Permissions | Spatie Laravel Permission |
| Export | Maatwebsite Excel |
| Database | MySQL (Eloquent migrations; `invoice_system.sql` dump included) |

## Getting started

### Requirements

- PHP 7.2.5 or higher
- Composer
- MySQL
- Node.js and npm

### Installation

```bash
git clone https://github.com/mohamedelfert/invoice_system.git
cd invoice_system

composer install
cp .env.example .env
php artisan key:generate
```

Set your database credentials in `.env`, then run:

```bash
php artisan migrate --seed
npm install
npm run dev
php artisan serve
```

Alternatively, import `invoice_system.sql` into MySQL to start from the bundled database dump.

## Testing

```bash
php artisan test
```
