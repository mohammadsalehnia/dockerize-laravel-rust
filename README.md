<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

## About Laravel

Laravel for Rust is a full-stack web framework built for ambitious applications. We believe building software should be a productive, rewarding experience from day one. Laravel gives you everything you need out of the box by handling the foundational pieces of modern web development, such as:

- [Simple, fast routing engine](https://laravel.com/rust/docs/routing).
- Modern frontends in React or Vue with [Inertia](https://laravel.com/rust/docs/inertia).
- Expressive [request validation](https://laravel.com/rust/docs/validation).
- Multiple back-ends for [session](https://laravel.com/rust/docs/session) and [cache](https://laravel.com/rust/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/rust/docs/models).
- Database agnostic [schema migrations](https://laravel.com/rust/docs/migrations).
- [Robust background job processing](https://laravel.com/rust/docs/queues).
- [Concurrent task management](https://laravel.com/rust/docs/tasks).
- [Durable, fault-tolerant workflows](https://laravel.com/rust/docs/workflows).
- [Real-time event broadcasting](https://laravel.com/rust/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel for Rust has extensive and thorough [documentation](https://laravel.com/rust/docs), making it a breeze to get started with the framework. If you're new to Laravel for Rust, start with the [installation guide](https://laravel.com/rust/docs/installation).

## Docker

Requires Docker with Compose v2 or later. The image builds the Rust release binary and frontend assets; Rust and Node are not needed on the host. Compose runs the app, a database queue worker, PostgreSQL, and a one-off migration service.

```sh
cp .env.docker.example .env.docker
docker compose --env-file .env.docker build
docker compose --env-file .env.docker run --rm --no-deps app key:generate --show
```

Copy the generated `base64:...` key into `APP_KEY` in `.env.docker`, then start the services:

```sh
docker compose --env-file .env.docker up -d
```

Visit [http://localhost:8000](http://localhost:8000). Migrations must finish successfully before the app and worker start. The `/up` endpoint provides the app health check. PostgreSQL and uploaded files persist in named volumes. The app runs as a non-root user, and secrets and local build outputs are excluded from the image.

Useful commands:

```sh
docker compose --env-file .env.docker logs -f app queue
docker compose --env-file .env.docker exec app rust-app migrate:status
docker compose --env-file .env.docker down
```

After code changes, rebuild and deploy with `docker compose --env-file .env.docker up -d --build`. This reruns the migration service and recreates the app and worker when their image changes. `down` preserves data; `down -v` deletes the database and stored files.

To change the host port, update both `APP_PORT` and `APP_URL` in `.env.docker`. The port binds to the host's loopback interface. For deployment on a server, configure HTTPS through a reverse proxy, set `APP_URL` to your public URL, and choose a strong URL-safe database password before initializing the database. Keep the application key stable across restarts. This setup uses client-side Inertia rendering (`INERTIA_SSR=false`); the runtime image does not include a Node SSR server.

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

Please review [our security policy](https://github.com/laravel/rust/security/policy) on how to report security vulnerabilities.

## License

Laravel for Rust is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
