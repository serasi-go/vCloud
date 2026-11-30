📄 File name: .devcontainer/devcontainer.json
📋 Config (copy & paste):
{
  "name": "Free VPS",
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
  "features": {
    "ghcr.io/devcontainers/features/sshd:1": {}
  },
  "hostRequirements": { "cpus": 4 }
}

💻 Commands
nproc
free -h
sudo apt install -y htop
echo "Hello from my Cloud VPS" | tee index.html
python3 -m http.server 8000
→ Ports tab → right-click 8000 → Port Visibility → Public

🔑 SSH from your PC (GitHub CLI):
gh auth login
gh codespace ssh
