# Self-Hosted n8n v2, Next.js 15 & PHP 8.4 — Production Nginx & PM2 Templates

Battle-tested **Nginx reverse proxy** (modern `http2 on;`, Let's Encrypt TLS 1.3, WebSocket upgrades, `proxy_buffering off` for n8n v2, security headers) and **PM2 `ecosystem.config.js`** templates for self-hosting production apps without memory crashes or editor disconnects.

> **Interactive Config Generator (Zero Sign-Up):** Customize your domain, port, SSL, upload cap, and PM2 memory ceiling directly in the browser at **[gadohost.com/tools/nginx-pm2-generator](https://gadohost.com/tools/nginx-pm2-generator)**.

---

## Included Production Templates

### 1. Self-Hosted n8n v2 Nginx Config (WebSockets & Streaming Fixed)

Avoids the #1 n8n self-hosting bug (editor disconnects & stalled webhook executions) by disabling proxy buffering and setting `proxy_read_timeout 3600s`:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name n8n.example.com;
    return 301 https://n8n.example.com$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name n8n.example.com;

    ssl_certificate /etc/letsencrypt/live/n8n.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/n8n.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;

    client_max_body_size 50M;
    server_tokens off;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

    location / {
        proxy_pass http://127.0.0.1:5678;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        chunked_transfer_encoding off;
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 3600s;
    }
}
```

### 2. PM2 `ecosystem.config.js` for Self-Hosted n8n v2

Enforces `max_memory_restart` so heavy JSON workflows never trigger the Linux OOM killer:

```js
module.exports = {
  apps: [
    {
      name: "n8n-engine",
      script: "n8n",
      args: "start",
      cwd: "/var/www/n8n-engine",
      exec_mode: "fork",
      instances: 1,
      autorestart: true,
      watch: false,
      max_memory_restart: "1024M",
      kill_timeout: 5000,
      env_production: {
        N8N_HOST: "n8n.example.com",
        N8N_PORT: 5678,
        N8N_PROTOCOL: "https",
        WEBHOOK_URL: "https://n8n.example.com/",
        GENERIC_TIMEZONE: "UTC",
      },
    },
  ],
};
```

### 3. Next.js 15 Nginx Block (Static Cache + Preserved Security Headers)

Note: In Nginx, adding `add_header` inside a nested `location` block drops parent `server`-level `add_header` directives, so HSTS and `nosniff` are explicitly preserved on `/_next/static/`:

```nginx
location /_next/static/ {
    proxy_pass http://127.0.0.1:3000;
    expires 365d;
    add_header Cache-Control "public, max-age=31536000, immutable" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    add_header X-Content-Type-Options "nosniff" always;
}
```

---

## Companion Zero-Sign-Up Developer Utilities

- **[Nginx & PM2 Config Generator](https://gadohost.com/tools/nginx-pm2-generator)** — Instant configs for Next.js 15, n8n v2, Express & PHP 8.4
- **[DNS, SPF/DKIM/DMARC & SSL Inspector](https://gadohost.com/tools/dns-ssl-checker)** — Verify TLS 1.3 cert chains and email auth live
- **[TTFB Speed & Security Headers Audit](https://gadohost.com/tools/speed-check)** — Live A+–F security headers & Brotli/Gzip check
- **[Cloud & n8n Self-Hosting Cost Estimator](https://gadohost.com/tools/cost-calculator)** — Compare self-hosted n8n vs n8n Cloud, Render, Railway, Vercel & Replit

---

## Want 1-Click Managed n8n v2 + Databases Without VPS Maintenance?

Maintained by **[GadoHost Cloud](https://gadohost.com/n8n-hosting)** — flat-rate EU-1 NVMe hosting starting at **$2.99/mo** with 1-Click Self-Hosted n8n v2 (unlimited executions), WordPress/PHP 8.4, Node.js 18–24, local Managed PostgreSQL, MySQL 8, MongoDB 7, Redis, and the built-in **[GadoAI Studio Cloud IDE](https://gadohost.com/gadoai)**.
