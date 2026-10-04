$ sudo lsof -nP -iTCP -sTCP:LISTEN


From a security perspective, the best practice is usually:
✅ Automatically install security updates
⚠️ Be more cautious with full package upgrades and major version upgrades
For the kind of systems you've discussed before (Ubuntu, Nextcloud, Docker, n8n, Cloudflare, home lab services), I would recommend:
Update type	Auto-install?	Why
Security patches	✅ Yes	Closes vulnerabilities quickly
Bug-fix updates	✅ Usually	Low risk, improves stability
Kernel updates	✅ Yes, but schedule reboots	Critical security fixes often land here
Major OS upgrades (24.04 → 26.04)	❌ No	Can break applications
Application upgrades (Nextcloud, n8n, Docker containers)	⚠️ Depends	Higher risk of compatibility issues

sudo apt install unattended-upgrades
sudo dpkg-reconfigure unattended-upgrades
