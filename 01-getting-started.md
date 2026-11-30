# Section 1: Getting started with NGINX

## ✅ What is NGINX?

**NGINX** is an open-source web and proxy server. Depending on the edition and
configuration, it can also provide:
- A reverse proxy
- Load balancer
- HTTP cache
- Mail proxy

Its event-driven architecture handles many concurrent connections efficiently.
Actual performance depends on workload, configuration, and available resources.

---

## Reverse Proxy

<img width="1536" height="1024" alt="nginx-reverse-proxy" src="https://github.com/user-attachments/assets/1c9fbec8-b7b6-4385-bf96-dd6598842b81" />

---

## NGINX and Apache

| Feature         | NGINX                          | Apache                      |
|-----------------|--------------------------------|-----------------------------|
| Architecture    | Event-driven (asynchronous)    | Process/thread-based        |
| Performance     | Efficient event-driven model   | Supports process- and thread-based models |
| Memory usage    | Depends on modules and workload | Depends on modules and workload |
| Static content  | Efficient                      | Efficient                    |
| Configuration   | Server and location directives | Directives and optional per-directory configuration |
| Common uses     | Web server, reverse proxy, load balancer | Web server, application hosting |

Neither server is universally faster or better; choose based on your
application, operational needs, and existing expertise.

---

## 🧰 Common DevOps Use Cases for NGINX

| Use Case                              | Example                                                                 |
|--------------------------------------|-------------------------------------------------------------------------|
| Web server                           | Serving static React/Angular apps                                      |
| Reverse proxy                        | Forwarding requests to backend apps (Node.js, Python, Java)            |
| Load balancer                        | Distributing load between multiple backend servers                     |
| SSL termination                      | Handling HTTPS at the edge                                             |
| Caching                              | Reducing load on upstream services                                     |
| Ingress controller (Kubernetes)      | Managing traffic inside Kubernetes clusters                            |
| Rate limiting & security enforcement | Protecting APIs from abuse or bots                                     |

---

## 🛠️ Installing NGINX

### Ubuntu/Debian
```bash
sudo apt update
sudo apt install nginx -y
```

### Fedora/RHEL-family distributions
```bash
sudo dnf install nginx -y
```

On older CentOS releases, package availability and supported repositories vary.
Use the instructions for that distribution and release rather than assuming
the same package source.

Docker is another option; see the hands-on demo below.

---

## Common NGINX paths on Debian/Ubuntu

| File/Directory        | Purpose                                      |
|-----------------------|----------------------------------------------|
| `/etc/nginx/nginx.conf` | Main configuration file                     |
| `/etc/nginx/sites-available/` | Stores virtual host (server block) configs |
| `/etc/nginx/sites-enabled/`   | Symlinks to active site configs         |
| `/var/www/html`       | Default web root directory                   |
| `/var/log/nginx/`     | Contains access and error logs               |

Other distributions may use different site-configuration paths. Check the
`include` directives in `/etc/nginx/nginx.conf`.

---

## Run NGINX using Docker

### Step 1: Run container
```bash
docker run --name nginx-demo -p 8080:80 -d nginx
```

### Step 2: Test in browser
Visit: `http://localhost:8080`  
You should see the default NGINX welcome page.

### Step 3: View Logs
```bash
docker logs nginx-demo
```

### Step 4: Clean up
```bash
docker stop nginx-demo
docker rm nginx-demo
```

---

## Summary

- NGINX can serve static content and proxy requests to application servers.
- Install it using the package manager for your distribution or run it in Docker.
- Validate configuration with `nginx -t` before reloading the service.
