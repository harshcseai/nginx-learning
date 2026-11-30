# Section 6: NGINX troubleshooting and safe operations

This checklist covers common configuration and request failures on Linux.
Commands using `systemctl` assume a systemd-based distribution; log paths and
site-configuration directories vary by distribution.

## Start with the basics

Check the installed version and validate configuration before reloading:

```bash
nginx -v
sudo nginx -t
```

If the test fails, fix the reported file and line before reloading. To inspect
the running service and recent systemd messages:

```bash
sudo systemctl status nginx --no-pager
sudo journalctl -u nginx -n 50 --no-pager
```

On systems that write NGINX logs to files, common locations are
`/var/log/nginx/error.log` and `/var/log/nginx/access.log`:

```bash
sudo tail -n 50 /var/log/nginx/error.log
sudo tail -n 50 /var/log/nginx/access.log
```

Use the paths configured by your distribution if those files do not exist.
Configuration dumps and logs can contain hostnames, internal paths, client IP
addresses, or other sensitive details; review and redact them before sharing.

## Diagnose common HTTP errors

| Symptom | Likely causes | What to check |
| --- | --- | --- |
| `403 Forbidden` for a static file | NGINX cannot traverse a parent directory or read the file; an index file is missing and directory listing is disabled | Confirm the configured `root` or `alias`, check the file and parent-directory permissions, and make sure an `index` file exists |
| `404 Not Found` | The requested file or route does not exist; `root`, `alias`, or `try_files` does not match the URL | Compare the request URI with the filesystem path produced by the active location block |
| `502 Bad Gateway` | An upstream application is stopped, listening on another address or port, or unreachable by NGINX | Check the NGINX error log, verify the upstream is listening, and request it directly from the NGINX host |
| `504 Gateway Timeout` | The upstream accepted or received the request but did not respond before the configured timeout | Check application health and latency first; increase proxy timeouts only when the workload requires it |
| TLS certificate warning | The certificate is expired, untrusted, or does not match the hostname | Check the certificate names, validity dates, and trust chain; a self-signed development certificate is not trusted automatically |

For static-file permission problems, inspect each directory in the path. NGINX
needs permission to traverse parent directories and read the requested file.
Avoid making files or directories world-writable as a workaround.

For a reverse proxy, test the upstream from the same host as NGINX. For example,
if the configured backend is `127.0.0.1:3000`:

```bash
sudo ss -ltnp
curl -i http://127.0.0.1:3000/
curl -i http://127.0.0.1/
```

If the direct backend request fails, investigate the application address,
port, process, and logs before changing NGINX. A backend bound to `127.0.0.1`
is reachable only from the same host.

## Apply configuration changes safely

After editing a configuration file, test it and reload the service:

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl status nginx --no-pager
```

If validation fails, do not reload. Correct the reported error and run
`sudo nginx -t` again. If a reload reports an error, inspect the service status
and error log to confirm which configuration is active before making further
changes. Prefer a reload over a restart for routine configuration updates.

The `sudo nginx -T` command can print the full loaded configuration, which may
include sensitive values or internal details. Use it only when needed, and
never publish its output without reviewing and redacting it.

## Basic security checks

- Keep application backends on loopback or restrict them with a firewall when
  they should only accept traffic from NGINX.
- Give NGINX read access only to the files it must serve. Do not solve
  permission issues with `chmod 777`.
- Trust forwarded client-IP and protocol headers only from known proxy hops;
  clients can otherwise supply misleading header values.
- Use a certificate from a trusted certificate authority for public services.
  Keep private keys restricted to privileged users.
- Expose only required ports through the host or cloud firewall.
- Do not share unredacted logs, configuration dumps, private keys, or
  credentials in issue reports.

This checklist helps with basic operations; it is not a full production
security review.
