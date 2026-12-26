NOTES - Class 1 

What is DevOps?
DevOps is a culture and set of practices that brings Development (Dev) and Operations (Ops) teams together to build, test, and release software faster and more reliably.

CI vs CD
- CI (Continuous Integration):Developers regularly merge their code into a shared repository.
- CD (Continuous Delivery / Deployment):
  - Continuous Delivery:Automatically prepares and tests the code so it is always ready to be released to production with a manual approval.
  - Continuous Deployment: Automatically pushes every change that passes tests straight to production with no manual step.

7 Basic Server Commands
1. `whoami` – Shows the current logged-in username (`ayush`).
2. `hostname` – Displays the system/server name (`DESKTOP-IA1KV7Q`).
3. `uname -a` – Prints kernel version and system architecture details.
4. `head -4 /etc/os-release` – Shows the OS name and Ubuntu version (`Ubuntu 24.04.5 LTS`).
5. `uptime` – Shows how long the system has been running and the load average.
6. `df -h /` – Checks total, used, and available disk space in human-readable format (`955G` free).
7. `free -h` – Displays total, used, and available RAM/memory.

Startup Folder Tree

startup/
├── app/
│   └── home.html
├── backup/
│   └── app.conf
├── config/
│   └── app.conf
├── logs/
│   ├── app.log
│   ├── feb.log
│   └── mar.log
└── scripts/
