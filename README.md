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
git clone https://github.com cd private-searxng-infrastructure

# Spin up the microservice orchestration in the background
docker compose up -d
```
Access the application layer via: `http://localhost:8080`

## 📁 Optimized Settings Breakdown
* **Image Proxy:** `image_proxy: true` prevents downstream asset nodes from tracing original client IP headers.
* **Autocompletion Engine:** Tethered to API streams for real-time search strings.
* **Microservice Sharding:** Docker abstracts internal service isolation between Redis memory caching hooks and the front-facing webapp.
## 🛠️ How To Install & Run Locallly

Follow these steps to deploy this private search engine infrastructure on your own machine:

### 1. Prerequisites
Ensure you have the following tools installed on your system:
* [Docker Desktop](https://docker.com)
* Git

### 2. Clone the Repository
Open your terminal, navigate to your desired projects directory, and clone this workspace:
```bash
git clone https://github.com cd private-searxng-infrastructure
```

### 3. Initialize Environment Variables
Create a localized environment file and generate a unique cryptographic secret key for the application instance:
```bash
cp .env.example .env
sed -i "" "s|SEARXNG_SECRET=|SEARXNG_SECRET=\$(openssl rand -hex 32)|g" .env
```

### 4. Spin Up the Orchestration
Ensure Docker Desktop is open and running in the background, then launch the multi-container stack:
```bash
docker compose up -d
```

Once the terminal process completes, access your isolated search dashboard via your web browser at: **`http://localhost:8080`**
