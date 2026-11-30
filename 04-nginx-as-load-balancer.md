# Section 4: Load balancing with NGINX

## 🎯 Goal

Use NGINX to distribute requests across multiple backend servers. Load
balancing can improve capacity and availability, but does not by itself make an
application highly available.

---

## 🧠 What is Load Balancing?

**Load balancing** is the process of distributing incoming network traffic across multiple backend servers.

Benefits:
- Prevents server overload
- Increases availability and fault tolerance
- Enables horizontal scaling

NGINX supports multiple load balancing algorithms out of the box.

---

## Load-balancing methods

| Algorithm         | Behavior                                                               |
|-------------------|-------------------------------------------------------------------------|
| `round-robin`     | Default — distributes requests in turn across eligible servers |
| `least_conn`      | Selects the server with the fewest active connections |
| `ip_hash`         | Uses the client IP address to choose a server consistently |

---

## 📝 Basic Load Balancer Configuration

On Debian/Ubuntu, edit:
```bash
sudo nano /etc/nginx/sites-available/default
```

Add or update the upstream and server configuration:

```nginx
upstream backend_app {
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
}

server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://backend_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## Demo: load balance two local backend servers

### Step 1: Create Backend Servers

We'll run two simple HTTP servers using Node.js.

#### Create script:
```bash
mkdir ~/load-test && cd ~/load-test
```

Create `server1.js`:
```js
require('http').createServer((req, res) => {
  res.end('Response from Server 1');
}).listen(3001, '127.0.0.1');
```

Create `server2.js`:
```js
require('http').createServer((req, res) => {
  res.end('Response from Server 2');
}).listen(3002, '127.0.0.1');
```

### Step 2: Run both servers
```bash
node server1.js &
node server2.js &
```

---

### Step 3: Validate and reload NGINX

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Step 4: Test the Load Balancer

Open a browser or use curl:

```bash
curl http://localhost
```

With the default round-robin method, repeated requests should alternate between
the two responses:

```
Response from Server 1
Response from Server 2
```

This example demonstrates request distribution. It does not configure
application-level health checks or session persistence.

---

## 🔄 Switching Load Balancing Methods

### Least connections
```nginx
upstream backend_app {
    least_conn;
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
}
```

### IP hash
```nginx
upstream backend_app {
    ip_hash;
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
}
```

`ip_hash` can distribute unevenly when client traffic is uneven, and it is not
a replacement for application session design. Open-source NGINX can mark a server unavailable after configured request
failures; active health checks require other approaches or NGINX Plus.

---
