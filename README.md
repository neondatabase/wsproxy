# wsproxy (Discontinued & Archived)

> **Warning: Discontinued.** This fork is retired and archived as of 2026-12-12. Do not use it in production or in any environment where security matters. Its Go/Alpine dependencies are unmaintained and stale, and the proxy includes no built-in authentication. Use a managed TCP pooler or proxy with TLS and least-privilege database roles (for example, Cloudflare Hyperdrive + Workers VPC) instead.

---

Lightweight websocket->TCP proxy. Look at `main.go` for available configuration options.

Read more about how to deploy with Neon Serverless proxy: https://github.com/neondatabase/serverless/blob/main/DEPLOY.md

Run:

```bash
docker run -d -p 80:80 -p 2112:2112 --name wsproxy ghcr.io/neondatabase/wsproxy:latest
```
