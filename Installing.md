## 🖥️ **Manual install (Arch Linux)**
Best for direct installation on your system.

**1. Clone the repository**
```bash
git clone [https://github.com/kotleni/MeowTG](https://github.com/kotleni/MeowTG)
cd MeowTG
```

**2. Install dependencies**
```bash
# Install system-wide tools (as root)
sudo pacman -Sy nodejs npm

# Install project-specific packages
npm i
```

**3. Run the user bot**
```bash
npm run run
```
---

## 🐳 **Docker deployment**
The recommended method for a clean, containerized setup.

**1. Pull the Docker Image**
```bash
docker pull kotleni/meowtg:latest
```

**2. Run as a Background Service**

Use this command to run the bot in the background.

```bash
docker run -d --restart always --name meowtg kotleni/meowtg:latest