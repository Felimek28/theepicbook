# Task 4: Reverse Proxy Routing and CORS

**Full Name:** Felix Emeka Nwobodo

## 1. Reverse Proxy Selection

Nginx was selected as the reverse proxy for The EpicBook application.

The configuration is stored at:

`proxy/nginx/default.conf`

Nginx listens on port 80 and forwards incoming HTTP requests to the appropriate Docker Compose service.

## 2. Proxy Routing

The reverse proxy uses Docker Compose service names instead of fixed IP addresses.

| Request path | Destination | Purpose |
|---|---|---|
| `/assets/` | `http://frontend` | Serves frontend static assets such as CSS, JavaScript and images. |
| `/` and other paths | `http://backend:8080` | Handles application pages and other backend requests. |
| `/api/cart` | `http://backend:8080` | Handles cart API requests. |
| `/health` | `http://backend:8080` | Returns application and database health status. |

The `/assets/` location is matched specifically by Nginx. The general `/` location forwards all other requests to the backend.

## 3. Docker Compose Port Publishing

Only the `reverse-proxy` service publishes a host port:

- Host port 80 maps to container port 80.
- The frontend service does not publish a host port.
- The backend service does not publish a host port.
- The database service does not publish a host port.

Users access the application through the VM public IP address over HTTP port 80. Internal communication takes place between Docker Compose services using their service names.

## 4. CORS Configuration

CORS was not required for this deployment.

The browser accesses the application through one public origin:

`http://<VM_PUBLIC_IP>`

The application pages, API requests and static assets are all accessed using the same scheme, hostname and port.

Although Nginx forwards requests internally to separate frontend and backend containers, those internal Docker service addresses are not separate browser origins.

Therefore, no CORS headers or additional CORS middleware were necessary.

## 5. Reverse Proxy Testing

The following requests were tested through the VM public IP:

| Test | Request | Result |
|---|---|---|
| Application page | `GET /` | HTTP 200 |
| Cart API | `GET /api/cart` | HTTP 200 |
| Static CSS asset | `GET /assets/css/style.css` | HTTP 200 |
| Health endpoint | `GET /health` | HTTP 200 |

The health endpoint returned:

`{"status":"ok","database":"connected"}`

All four requests completed successfully through the Nginx reverse proxy.

## 6. Conclusion

Nginx successfully routes application traffic to the appropriate Docker Compose services. Only the reverse proxy exposes port 80 to external users, while the frontend, backend and database remain accessible through internal Docker networks.

The single-origin architecture eliminates the need for CORS configuration.
