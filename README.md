# Nginx Provisioning with Vagrant

## 📌 Project Overview

This project provisions an Ubuntu virtual machine using Vagrant and installs Nginx as the web server.

The virtual machine automatically:

- Installs Nginx
- Removes Apache (if installed)
- Copies a custom `index.html` file into the Nginx web directory
- Starts and enables the Nginx service
- Serves the HTML page through port forwarding

The provisioning process is fully automated using a shell script defined inside the Vagrantfile.

---

## 🛠 Technologies Used

- Vagrant
- Ubuntu (ubuntu/focal64)
- Nginx
- Bash (Shell Scripting)
- VirtualBox (or any supported Vagrant provider)

---

## 📁 Project Structure
nginx-provisioning/
│
├── Vagrantfile
├── index.html
└── README.md


---

## ⚙️ Prerequisites

Before running this project, ensure you have the following installed:
- Vagrant
- VirtualBox (or another Vagrant-supported provider)

To verify installation:

```bash
vagrant --version

🚀 Setup Instructions
1️⃣ Clone the Repository

```bash
git clone https://github.com/FavieCodes/nginx-provisioning.git
cd nginx-provisioning

2️⃣ Start the Virtual Machine
```bash
vagrant up

🌐 Access the Web Server
After provisioning completes, open your browser and visit:
http://localhost:8080

🔄 Re-Provision the Server
If you update the Vagrantfile or modify provisioning steps
```bash
vagrant reload --provision

🛑 Stop the Virtual Machine
```bash
vagrant halt

❌ Destroy the Virtual Machine
```bash
vagrant destroy