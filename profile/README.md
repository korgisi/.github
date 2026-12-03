# Korgi

Self-hosted, single-user personal AI agent with native mobile clients. Bring your own OpenRouter key, Postgres, and S3-compatible storage — one Docker container runs the API, agent step loop, MCP integrations, and background jobs.

🌐 **[korgi.si](https://korgi.si)** · 🐳 **[Docker Images](https://github.com/orgs/korgisi/packages)**

## Repositories

| Repository | What it is |
|---|---|
| [**`korgisi/korgi`**](https://github.com/korgisi/korgi) | Self-hosted Python server, Docker Compose stack, and deployment templates |
| [**`korgisi/push-relay`**](https://github.com/korgisi/push-relay) | Stateless APNs push relay (`push.korgi.si`) — no database, no payload logging |
| [**`korgisi/website`**](https://github.com/korgisi/website) | Marketing site, legal pages, and iOS universal links (`korgi.si`) |
| [**`korgisi/korgi-ios`**](https://github.com/korgisi/korgi-ios) | Native iOS app |

## Quick Start

Start your own server in a few minutes with Docker Compose from [`korgisi/korgi`](https://github.com/korgisi/korgi):

```bash
git clone https://github.com/korgisi/korgi.git
cd korgi
cp .env.example .env
# Fill in OPENROUTER_API_KEY, SECRET_KEY, ADMIN_USERNAME, ADMIN_PASSWORD, POSTGRES_PASSWORD, and S3_*
docker compose up -d
```

## Security & Support

- Found a security vulnerability? Please report it privately — see our [Security Policy](https://github.com/korgisi/.github/blob/main/SECURITY.md).
- Need help or have questions? Open an issue on the relevant repository or email [hello@korgi.si](mailto:hello@korgi.si).
