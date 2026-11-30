# Section 2: NGINX as a web server

## 🚀 Goal

Learn how to use NGINX to serve static content such as HTML, CSS, JavaScript,
and images.

---

## 🧠 What is a Web Server?

A **web server** is software that serves static files (like `.html`, `.css`, `.js`, `.png`) over HTTP.  
When users visit your website, the web server responds with these files.

NGINX is one of the fastest and most popular web servers used for this purpose.

---

## 📁 Default Web Root in Linux

| Directory             | Purpose                          |
|-----------------------|----------------------------------|
| `/var/www/html`       | Default directory for static files |
| `/etc/nginx/sites-available/default` | Common default site path on Debian/Ubuntu |

Other distributions often load site configuration from
`/etc/nginx/conf.d/*.conf`. Check the `include` directives in
`/etc/nginx/nginx.conf` for your system.

---

## 📝 Anatomy of a Basic `server` Block

```nginx
server {
    listen 80;
    server_name localhost;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Breakdown:
- `listen 80;` → Listens on HTTP port 80
- `server_name localhost;` → Domain or IP to respond to
- `root` → Path where NGINX looks for files
- `index` → Default file to serve (usually index.html)
- `location /` → URL path handling

---

## 🧪 Demo: Serve a Static Website Using NGINX

### 🔧 Option 1: Using Native Linux NGINX

1. Create an HTML file:
```bash
echo "<h1>Hello from NGINX Web Server</h1>" | sudo tee /var/www/html/index.html
```

2. Reload NGINX:
```bash
sudo systemctl reload nginx
```

3. Test:
Visit: `http://localhost` or your server’s IP in browser.

---

### 🐳 Option 2: Serve HTML from Docker

1. Create a project folder:
```bash
mkdir nginx-static && cd nginx-static
```

2. Add `index.html`:
```html
<!-- index.html -->
<h1>Hello from NGINX in Docker!</h1>
```

3. Run NGINX Docker container:
```bash
docker run --name web-nginx -v $PWD:/usr/share/nginx/html:ro -p 8080:80 -d nginx
```

4. Open in browser:
```
http://localhost:8080
```

---

## 🔄 Root vs Alias

These two directives behave differently inside `location` blocks.

### `root` example:
```nginx
location /static/ {
    root /data/www;
}
# /static/img.png → /data/www/static/img.png
```

### `alias` example:
```nginx
location /static/ {
    alias /data/www/;
}
# /static/img.png → /data/www/img.png
```

Use `alias` when the location prefix should be replaced by a different
filesystem path. Keep the trailing slashes consistent, as shown above.

---

## 🧯 Common Errors & Fixes

| Error                             | Solution                                 |
|----------------------------------|------------------------------------------|
| 403 Forbidden                    | Check file permissions (use `chmod`/`chown`) |
| 404 Not Found                    | Ensure correct `root` or `alias`         |
| NGINX not reloading changes     | Run `sudo nginx -t`, then `sudo systemctl reload nginx` |
| Port already in use             | Check listeners with `sudo ss -ltnp` |

---

## Summary

- NGINX can serve static files efficiently.
- `root` appends the request URI; `alias` replaces the matched location prefix.
- A read-only Docker bind mount prevents the container from modifying the source files.
- Test configuration with `sudo nginx -t` before reloading.

---
