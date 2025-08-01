## 🐳 **Docker Compose deployment (Recommended)**
The recommended method for a clean, containerized setup.

**1. Clone repository**
```bash
git clone https://github.com/kotleni/meowtg
cd meowtg
```

**2. Configure ENV variables**<br>
Rename `example.env` to `.env` and fill Telegram App values from [https://my.telegram.org/](https://my.telegram.org/)

**3. Build & up docker container**
```bash
docker compose up -d --build
```

**4. Start wizard mode to authorize**
```bash
docker compose exec -it prod npm run prod -- --wizard
```

**5. Restart container**
```bash
docker compose restart
```

Next time when you want to start userbot do `docker compose up -d` or `docker compose down` to stop.

## 🖥️ **Manual install (Arch Linux)**
Best for direct installation on your system.

**1. Clone the repository**
```bash
git clone https://github.com/kotleni/meowtg
cd MeowTG
```

**2. Configure ENV variables**<br>
Rename `example.env` to `.env` and fill Telegram App values from [https://my.telegram.org/](https://my.telegram.org/)

**3. Install dependencies**
```bash
# Install system-wide tools (as root)
sudo pacman -Sy nodejs npm

# Install project-specific packages
npm i
```

**4. Run the user bot**
```bash
npm run run
```
---