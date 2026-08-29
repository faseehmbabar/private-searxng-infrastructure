# Infrastructure As Code: Optimized Private SearXNG Stack 🐋

A highly optimized, custom metasearch platform containerized locally via Docker Compose. This infrastructure acts as a secure, decentralized proxy that aggregates query details from upstream endpoints (Google, Bing, Wikipedia) while stripping out intrusive tracking profiles, analytics, and advertising scripts.

## 🛠️ Architecture Stack
* **Orchestrator:** Docker Compose
* **Caching Layer:** Redis 
* **Core Wrapper Platform:** SearXNG Engine (Asynchronous Python Environment)
* **Configuration Ingress:** Customized `settings.yml` (Image Proxying, Multi-Engine Shortcodes)
* **Public Route Layer:** Localtunnel SSH Port Forward Engine

## ⚙️ How to Deploy This Infrastructure

```bash
# Clone the repository workspace
git clone https://github.com
cd private-searxng-infrastructure

# Spin up the microservice orchestration in the background
docker compose up -d
```
Access the application layer via: `http://localhost:8080`

## 📁 Optimized Settings Breakdown
* **Image Proxy:** `image_proxy: true` prevents downstream asset nodes from tracing original client IP headers.
* **Autocompletion Engine:** Tethered to API streams for real-time search strings.
* **Microservice Sharding:** Docker abstracts internal service isolation between Redis memory caching hooks and the front-facing webapp.
