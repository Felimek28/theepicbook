# Task 3: Health Checks and Startup Dependencies

**Project:** The EpicBook Capstone
**Author:** Felix Emeka Nwobodo

## 1. Purpose

Health checks verify that the database, backend, frontend, and reverse proxy are ready to serve requests.

## 2. Service Health Checks

### Database
- Service: database
- Check: mysqladmin ping
- Verifies that the MySQL server responds.
- Interval: 10 seconds
- Timeout: 5 seconds
- Retries: 10
- Start period: 40 seconds

### Backend
- Service: backend
- Port: 8080
- Endpoint: /health
- Check: Node.js fetch request to the local health endpoint.
- The endpoint uses Sequelize authenticate() to verify database connectivity.
- Returns HTTP 200 when connected and HTTP 503 when unavailable.

### Frontend
- Service: frontend
- Check: wget requests /assets/css/style.css.
- Confirms Nginx can serve the static CSS file.

### Reverse Proxy
- Service: reverse-proxy
- Published port: 80
- Check: wget requests /health through the local Nginx proxy.
- Confirms the proxy can reach the backend health endpoint.

## 3. Startup Order

Docker Compose uses depends_on with condition: service_healthy.

1. Database starts and becomes healthy.
2. Backend starts after the database is healthy.
3. Frontend starts independently.
4. Reverse proxy starts after both backend and frontend are healthy.

This prevents the reverse proxy from starting before its upstream services are ready.

## 4. Public Health Endpoint

The application exposes:

GET /health

Public URL:

http://<EC2-PUBLIC-IP>/health

Expected successful response:

HTTP 200 OK

{"status":"ok","database":"connected"}

## 5. Verification Commands

Validate Compose:

docker compose --env-file .env config --quiet

Check service status:

docker compose --env-file .env ps

Test the public health endpoint:

curl -i http://<EC2-PUBLIC-IP>/health

## 6. Conclusion

Health checks monitor service readiness. The service_healthy dependency conditions enforce startup order and improve deployment reliability.
