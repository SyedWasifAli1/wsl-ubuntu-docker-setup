# WSL + Ubuntu + Docker Setup

The commands below assume you are running PowerShell as an administrator on Windows 10/11 with WSL2 support. Adjust paths as needed.

## 1. Install WSL with Ubuntu
```powershell
wsl --install -d Ubuntu
```
- Reboot if prompted.
- On first launch, create the Linux username/password.

## 2. Update Ubuntu packages
```bash
sudo apt update && sudo apt upgrade -y
```

## 3. Install basic tooling inside Ubuntu
```bash
sudo apt install -y build-essential curl git ca-certificates gnupg lsb-release
```

## 4. Install Docker Engine in Ubuntu
1. Add Dockers official GPG key and repo:
   ```bash
   sudo install -m 0755 -d /etc/apt/keyrings
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   sudo apt update
   ```
2. Install Docker packages:
   ```bash
   sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   ```
3. Allow your user to run Docker without sudo:
   ```bash
   sudo usermod -aG docker $USER
   newgrp docker
   ```

## 5. Optional: Integrate with Docker Desktop
- Install [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/).
- In Docker Desktop settings  Resources  WSL Integration, enable the Ubuntu distro.
- This lets Docker Desktop manage the daemon while containers run inside Ubuntu.

## 6. Verify everything
```bash
docker version
docker run --rm hello-world
```

## 7. Handy start shortcut (optional)
Create a PowerShell script in this folder if you want a quick launcher:
```powershell
# .\start-ubuntu.ps1
wsl -d Ubuntu
```
Run with `powershell -ExecutionPolicy Bypass -File .\start-ubuntu.ps1`.

---
You can now clone repositories into `\\wsl$\Ubuntu\home\<user>` and use Docker from within Ubuntu under WSL2. Adjust or extend this README as your setup evolves.
