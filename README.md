# WordPress CMS Recipe

This repository provides a modern, flexible WordPress CMS "recipe" that uses **Docker Compose** for orchestration and **Composer** for managing plugins and themes.

## Features

- **Docker Compose**: Orchestrates WordPress, MariaDB, WP-CLI, and Composer services.
- **Composer Integration**: Manage plugins and themes using `composer.json` via the [WPackagist](https://wpackagist.org/) repository.
- **WP-CLI**: Integrated for easy command-line management, sharing a volume with the main WordPress app.
- **Persistent Data**: Named volumes persist database data and the WordPress core, while a bind mount handles `wp-content`.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (included with Docker Desktop)

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```

2. **Configure environment variables:**
   Copy the example environment file and update the credentials:
   ```bash
   cp .env.example .env
   ```
   **Warning:** Always change the default passwords in `.env` for any production-facing deployment.

3. **Install plugins via Composer:**
   Run the following command to install the plugins defined in `composer.json`:
   ```bash
   docker compose run --rm composer install
   ```

4. **Start the services:**
   ```bash
   docker compose up -d
   ```

5. **Access your WordPress site:**
   Open your browser and navigate to `http://localhost:8080`.

## Managing Plugins and Themes with Composer

This recipe uses Composer to manage plugins and themes. This approach ensures that your dependencies are versioned and reproducible.

To add a new plugin:
1. Add the plugin to `composer.json` (use the `wpackagist-plugin/` prefix).
2. Run:
   ```bash
   docker compose run --rm composer update
   ```

Plugins will be automatically installed into `wp-content/plugins/` thanks to `composer/installers`.

## Using WP-CLI

You can run WP-CLI commands using the `wp-cli` service. It is pre-configured to share the WordPress root with the application container.

```bash
docker compose run --rm wp-cli <command>
```

Example:
```bash
docker compose run --rm wp-cli plugin list
```

## Troubleshooting & Tips

### Permissions (Linux)
On Linux, files created by Docker containers (like those from Composer or WordPress uploads) may be owned by the `root` user. You may need to adjust permissions on the `wp-content` directory:
```bash
sudo chown -R $USER:$USER wp-content
```

### Security
The `.env.example` file provides a template. Never commit your actual `.env` file to a public repository.

## Folder Structure

- `docker-compose.yml`: Infrastructure definition.
- `composer.json`: Application dependency management.
- `.env.example`: Template for configuration variables.
- `wp-content/`: Local directory for themes, plugins, and uploads.

## License

This project is licensed under the MIT License.
