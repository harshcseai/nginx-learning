# Section 5: Local HTTPS with a self-signed certificate

## 🎯 Goal

Configure HTTPS for local development or a private test environment using a
self-signed certificate. For a public service, use a certificate issued by a
trusted certificate authority and follow your organization's TLS policy.

---

## 🧠 Why Use HTTPS (Even in Dev)?

- Encrypts traffic between client and server
- Simulates production-like environment for testing
- Helps catch mixed-content issues early
- Required by modern frontend frameworks and APIs

---

## Create a self-signed certificate

### Step 1: Generate SSL Certificate and Key

```bash
sudo install -d -m 700 /etc/ssl/private/nginx-selfsigned
sudo openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout /etc/ssl/private/nginx-selfsigned/nginx-selfsigned.key \
  -out /etc/ssl/certs/nginx-selfsigned.crt \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
sudo chmod 600 /etc/ssl/private/nginx-selfsigned/nginx-selfsigned.key
```

The `subjectAltName` extension is needed for modern hostname verification.
This command assumes an OpenSSL version that supports `-addext`.

---

### Step 2: Update NGINX Configuration

On Debian/Ubuntu, edit the default site config:
```bash
sudo nano /etc/nginx/sites-available/default
```

Add an HTTPS server block (adjust the application address if needed):

```nginx
server {
    listen 443 ssl;
    server_name localhost;

    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned/nginx-selfsigned.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# Optional: Redirect HTTP to HTTPS
server {
    listen 80;
    server_name localhost;
    return 301 https://localhost$request_uri;
}
```

For other Linux distributions, put the server block in a file included by the
main NGINX configuration (often `/etc/nginx/conf.d/`).

---

### Step 3: Reload NGINX

Check and reload configuration:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

### Step 4: Test HTTPS Locally

Open your browser and visit:

```
https://localhost
```

The browser will not trust this certificate by default. Do not ignore a
certificate warning on an unfamiliar site; for local testing, explicitly trust
the generated certificate in your test client instead.

---

## 📁 SSL File Paths Recap

| Path                                         | Purpose               |
|----------------------------------------------|------------------------|
| `/etc/ssl/certs/nginx-selfsigned.crt`        | SSL certificate        |
| `/etc/ssl/private/nginx-selfsigned/nginx-selfsigned.key` | Private key |
| `/etc/nginx/sites-available/default`         | HTTPS proxy config     |

---

## Test with curl

```bash
curl --cacert /etc/ssl/certs/nginx-selfsigned.crt https://localhost
```

Using `--cacert` verifies the certificate. Avoid `curl -k` except for temporary
diagnostics because it disables certificate verification.

---

## Summary

- Self-signed certificates are for development and controlled test environments.
- Include a subject alternative name matching the hostname used by clients.
- Keep the private key readable only by privileged users.
- Use a trusted certificate authority for public services.

---
