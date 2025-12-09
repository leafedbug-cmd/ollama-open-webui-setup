# Ollama + Open WebUI (Windows 11)

This repo captures the enhanced Windows 11 installation plan you asked for. Follow these steps to get Ollama running locally with an Open WebUI front-end and secure remote access via Tailscale.

## Phase 1 – Core Setup (Ollama on Windows)
1. **Install Ollama**
   - Download the Windows installer from https://ollama.com/download and run it.
   - After installation you should see the Ollama icon in the system tray.
2. **Configure Network Access**
   - Quit Ollama from the tray icon.
   - Open PowerShell (Admin) and make Ollama listen on all interfaces:
     ```powershell
     [Environment]::SetEnvironmentVariable("OLLAMA_HOST", "0.0.0.0", "User")
     ```
   - Close the terminal and relaunch Ollama.
3. **Download Your Model**
   - In PowerShell, pull the model you want:
     ```powershell
     ollama pull llama3
     ```
     (Use `ollama pull mistral` for a smaller model.)
   - Test with `ollama run llama3 "Hello!"` and exit with `/bye`.

## Phase 2 – Interface (Open WebUI via Docker)
4. **Install Docker Desktop**
   - Download Docker Desktop for Windows.
   - Ensure “Use WSL 2 instead of Hyper-V” is selected.
   - Restart if prompted.
5. **Launch Open WebUI**
   - In PowerShell, run:
     ```powershell
     docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway `
       -v open-webui:C:/app/backend/data --name open-webui --restart always `
       ghcr.io/open-webui/open-webui:main
     ```
   - `--add-host=host.docker.internal:host-gateway` lets the container reach the Windows-hosted Ollama service.
6. **Verify Local Access**
   - Visit http://localhost:3000 in a browser and create the admin account.

## Phase 3 – Secure Remote Access (Tailscale)
7. **Open Windows Firewall**
   - PowerShell (Admin):
     ```powershell
     New-NetFirewallRule -DisplayName "Open WebUI Allow" -Direction Inbound `
       -LocalPort 3000 -Protocol TCP -Action Allow
     ```
8. **Install Tailscale**
   - Install and log into Tailscale on the PC and your remote devices.
   - Grab the Tailscale IP for the PC from the tray icon (looks like 100.x.y.z).
9. **Connect Remotely**
   - Disable Wi-Fi on your phone to test via mobile data.
   - Browse to `http://<TAILSCALE_IP>:3000` and log into Open WebUI.

## Troubleshooting
- **Ollama connection error in Open WebUI**: Set the base URL to `http://host.docker.internal:11434` in Settings ▸ Connections.
- **Docker RAM usage**: Limit Docker Desktop resources (Settings ▸ Resources) to ~4 GB if it hogs memory.
- **Tailscale key expiry**: Turn off key expiry for the PC in the Tailscale admin console to avoid periodic disconnects.
