# The EpicBook – Environment Variables and Ports

## 1. Application Architecture

The EpicBook is a Node.js application built with Express and Handlebars.
It uses Sequelize ORM to communicate with a MySQL database.

The current application serves its HTML pages, static assets, and API
endpoints through the Express application.

## 2. Technology Stack

| Component | Technology |
|---|---|
| Runtime | Node.js |
| Web framework | Express 4.17.1 |
| View engine | Handlebars |
| ORM | Sequelize 6.3.0 |
| Database driver | mysql2 |
| Database engine | MySQL 5.7 (version specified in installation guide) |
| Database name | bookstore |
| Application entry point | server.js |

## 3. Application Ports

| Service | Internal Port | Description |
|---|---:|---|
| Node.js / Express | 8080 | Application listening port |
| MySQL | 3306 | Database service port |
| Nginx reverse proxy | 80 | Planned public HTTP entry point |

The application uses PORT from the environment, defaulting to 8080.

Only the reverse proxy will expose a public application port.
The backend and database will communicate through internal Docker networks.

## 4. Environment Variables

| Variable | Purpose |
|---|---|
| NODE_ENV | Selects the application configuration environment |
| PORT | Sets the Express application listening port |
| JAWSDB_URL | Production Sequelize database connection URL |

No credential values are documented here.

## 5. Frontend and Static Assets

The original application uses server-rendered Handlebars templates.

- Templates: views/
- Main layout: views/layouts/main.handlebars
- Static assets: public/assets/
- CSS: public/assets/css/
- JavaScript: public/assets/js/
- Images: public/assets/img/

Express currently serves the public directory as static content.

## 6. API Routes

The cart API uses the /api prefix.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/cart | Add a book to the cart |
| GET | /api/cart | Retrieve cart information |
| DELETE | /api/cart/delete | Delete cart records |

The application also serves pages at /, /cart, and /gallery.

## 7. Database and Persistent Data

- Database engine: MySQL 5.7 (as specified by the installation guide).
- Database name: bookstore.
- ORM: Sequelize.
- Schema file: db/BuyTheBook_Schema.sql
- Author seed file: db/author_seed.sql
- Book seed file: db/books_seed.sql

For container deployment, MySQL data will be persisted using a named
Docker volume mounted at /var/lib/mysql inside the database container.

## 8. Health Check

The original application does not currently define a /health endpoint.
A dedicated backend health endpoint will be implemented and tested
during Task 3.

## 9. Docker Network Plan

- front-tier: connects the reverse proxy, frontend static-file service,
  and backend application.
- back-tier: connects the backend application and MySQL database.
- The database will not publish its port to the public host.
- The backend will not publish its application port to the public host.
- Only the reverse proxy will publish port 80.
