# JSK Foundation Web Project

![Stack](https://img.shields.io/badge/Stack-PHP%20%2F%20Laravel-0552df?style=flat-square) ![Project type](https://img.shields.io/badge/Project%20type-Web%20project-0f3cb0?style=flat-square)

[Walkthrough](#step-by-step-walkthrough) · [Project map](#project-map) · [Scope](#scope-and-limitations)

---

A Laravel 10 web project. The checked-in root route renders the welcome view.

## Repository map

- `routes/web.php`: browser-facing routes.
- `resources/`: view templates and frontend source.
- `public/`: public web root.
- `tests/`: PHP tests.

The Composer manifest requires PHP 8.1 or newer. Use a separate local environment for development and tests.

## Upstream Laravel documentation

<p align="center"><a href="https://ayamilcoders.com" target="_blank"><img src="https://itinstitute.ayamilcoders.com/assets/img/logo/logo-text-2.png" width="400" alt="Ayamil Logo"></a></p>


<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

You may also try the [Laravel Bootcamp](https://bootcamp.laravel.com), where you will be guided through building a modern Laravel application from scratch.

If you don't feel like reading, [Laracasts](https://laracasts.com) can help. Laracasts contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

## Laravel Sponsors

We would like to extend our thanks to the following sponsors for funding Laravel development. If you are interested in becoming a sponsor, please visit the [Laravel Partners program](https://partners.laravel.com).

### Premium Partners

- **[Vehikl](https://vehikl.com/)**
- **[Tighten Co.](https://tighten.co)**
- **[WebReinvent](https://webreinvent.com/)**
- **[Kirschbaum Development Group](https://kirschbaumdevelopment.com)**
- **[64 Robots](https://64robots.com)**
- **[Curotec](https://www.curotec.com/services/technologies/laravel/)**
- **[Cyber-Duck](https://cyber-duck.co.uk)**
- **[DevSquad](https://devsquad.com/hire-laravel-developers)**
- **[Jump24](https://jump24.co.uk)**
- **[Redberry](https://redberry.international/laravel/)**
- **[Active Logic](https://activelogic.com)**
- **[byte5](https://byte5.de)**
- **[OP.GG](https://op.gg)**

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).


## Step-by-step walkthrough

1. Install a PHP and Composer version that satisfies `composer.json`, plus the frontend tools declared in `package.json`.
2. Clone the repository and create a local `.env` from `.env.example`. Review backend and database values before running commands.
3. Install dependencies with `composer install` and install frontend dependencies as specified by `package.json`.
4. Generate a local app key with `php artisan key:generate`; use `php artisan serve` to preview the root welcome route.
5. Check `routes/web.php` and `resources/` before adding route or view changes. Run the repository's tests in a separate local test environment.

## Project map

| Path | Role |
| --- | --- |
| `routes/web.php` | Web route definitions |
| `resources/` | Views and frontend assets |
| `public/` | Web document root |
| `tests/` | PHP tests |

## Scope and limitations

> [!NOTE]
> Production deployment and the application's full business flow were not verified.
