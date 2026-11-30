# NGINX Operations Notes

Practical, Linux-focused notes for learning NGINX as a web server, reverse
proxy, load balancer, and HTTPS endpoint.

Maintained by **Harsh** · [harshcse.in](https://harshcse.in)

## Contents

| Section | Topic | What you'll learn |
| --- | --- | --- |
| [01](./01-getting-started.md) | Getting started | NGINX fundamentals, installation, and basic operations |
| [02](./02-nginx-as-web-server.md) | Web server | Static files, `root`, and `alias` |
| [03](./03-nginx-as-reverse-proxy.md) | Reverse proxy | Forwarding requests to an application |
| [04](./04-nginx-as-load-balancer.md) | Load balancing | Distributing requests across local backends |
| [05](./05-nginx-with-ssl-or-tls.md) | TLS | Local HTTPS with a self-signed certificate |
| [06](./06-nginx-troubleshooting.md) | Troubleshooting | Common errors, logs, safe reloads, and security checks |

## Prerequisites

- Basic command-line experience
- A Linux host or VM for the systemd-based examples
- `sudo` access to install packages and edit NGINX configuration
- Docker is optional for the container examples

Commands and paths are written for Linux. Distribution defaults differ: Ubuntu
and Debian commonly use `sites-available` and `sites-enabled`, while other
distributions may load configuration from `conf.d`.

## How to use these notes

Work through the sections in order, or use the contents table to jump to a
specific task. Before reloading NGINX after a configuration change, validate
the configuration with `sudo nginx -t`. Do not expose a test configuration or
self-signed certificate as a production setup.

## Contributing

Corrections and suggestions are welcome through issues or pull requests.
Please include the NGINX version and operating system when reporting a
distribution-specific problem.
