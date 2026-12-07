# Node.js App Deployment Guide
 
A step-by-step guide to deploying a Node.js application on a Linux server with PM2 and Nginx.
 
## Table of Contents
 
1. [System Update](#1-system-update)
2. [Install Node.js via NVM](#2-install-nodejs-via-nvm)
3. [Install Git](#3-install-git)
4. [Clone Project from GitHub](#4-clone-project-from-github)
5. [Install & Configure PM2](#5-install--configure-pm2)
6. [Install & Configure Nginx](#6-install--configure-nginx)
7. [Postman Token Script](#7-postman-token-script)
8. [Install MongoDB](#8-install-mongodb)
 
---
 
## 1. System Update
 
Keep your system packages up to date before starting.
 
```bash
sudo apt update && sudo apt upgrade -y
```
 
---
 
## 2. Install Node.js via NVM
 
NVM (Node Version Manager) allows you to install and switch between Node.js versions easily.
 
### Install NVM
 
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.6/install.sh | bash
```
 
### Load NVM into your shell session
 
```bash
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```
 
> [!TIP]
> Add the above lines to your `~/.bashrc` or `~/.zshrc` to load NVM automatically on login.
 
### Install and use Node.js 24
 
```bash
nvm install 24
nvm use 24
nvm alias default 24
```
 
---
 
## 3. Install Git
 
```bash
sudo apt install git -y
```
 
---
 
## 4. Clone Project from GitHub
 
### Generate an SSH Key
 
Run the following command on your server to generate an SSH key pair:
 
```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```
 
### Add the Public Key to GitHub
 
1. Copy your public key:
 
```bash
cat ~/.ssh/id_ed25519.pub
```
 
2. Go to **GitHub → Settings → SSH and GPG Keys → New SSH Key**
3. Paste the copied key and save.
 
### Clone Your Repository
 
```bash
git clone git@github.com:your-username/your-repo.git
```
 
---
 
## 5. Install & Configure PM2
 
PM2 is a process manager for Node.js applications that keeps your app running in the background.
 
### Install PM2 globally
 
```bash
npm install pm2 -g
```
 
### Start your application
 
```bash
pm2 start src/main.js
```
 
> [!NOTE]
> **For the CrossENV:**
>
> ```bash
> NODE_ENV=dev pm2 start src/main.js --name my-backend
> ```
 
### Useful PM2 commands
 
| Command           | Description                     |
| ----------------- | ------------------------------- |
| `pm2 list`        | List all running processes      |
| `pm2 logs`        | View application logs           |
| `pm2 restart all` | Restart all processes           |
| `pm2 stop all`    | Stop all processes              |
| `pm2 startup`     | Auto-start PM2 on system reboot |
 
---
 
## 6. Install & Configure Nginx
 
Nginx acts as a reverse proxy, forwarding incoming HTTP traffic to your Node.js app.
 
### Install Nginx
 
```bash
sudo apt install nginx -y
```
 
### Create the config directories (if they don't exist)
 
```bash
sudo mkdir -p /etc/nginx/sites-available
sudo mkdir -p /etc/nginx/sites-enabled
```
 
### Edit the default site configuration
 
```bash
sudo nano /etc/nginx/sites-available/default
```
 
### Add the reverse proxy location block
 
Inside your `server` block, replace or add the following location block:
 
```nginx
location / {
    proxy_pass http://localhost:3000;  # Forward requests to the Node.js app
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
}
```
 
### Test and restart Nginx
 
```bash
sudo nginx -t
sudo systemctl restart nginx
```
 
> [!NOTE]
> Always run `nginx -t` before restarting to catch configuration errors.
 
---
 
## 7. Postman Token Script
 
Use this script in the **Tests** tab of a Postman login request to automatically save your tokens as environment variables.
 
```javascript
const response = pm.response.json();
pm.environment.set("BEARER_ACCESS_TOKEN", response.data.access_token);
pm.environment.set("BEARER_REFRESH_TOKEN", response.data.refresh_token);
console.log("Tokens saved successfully.");
```
 
> [!NOTE]
> The original script saved the `access_token` to both variables. The script above correctly saves `refresh_token` to `BEARER_REFRESH_TOKEN`. Verify your API response structure and adjust the field names if needed.
 
---
 
## 8. Install MongoDB
 
MongoDB is the NoSQL database that your Node.js app connects to. This section installs MongoDB Community Edition on Ubuntu from the official MongoDB repository.
 
### Install required packages
 
```bash
sudo apt install gnupg curl -y
```
 
### Import the MongoDB public GPG key
 
```bash
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
```
 
### Add the MongoDB repository
 
```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu $(lsb_release -cs)/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```
 
> [!TIP]
> `$(lsb_release -cs)` automatically detects your Ubuntu version name (e.g. `jammy` for 22.04 or `noble` for 24.04).
 
### Install MongoDB
 
```bash
sudo apt update
sudo apt install -y mongodb-org
```
 
### Start MongoDB and enable it on boot
 
```bash
sudo systemctl start mongod
sudo systemctl enable mongod
```
 
### Verify that MongoDB is running
 
```bash
sudo systemctl status mongod
```
 
### Connect to the database
 
```bash
mongosh
```
 
Use this connection string in your app's `.env` file:
 
```bash
MONGODB_URI=mongodb://localhost:27017/your-database-name
```
 
### Useful MongoDB commands
 
| Command                       | Description                      |
| ----------------------------- | -------------------------------- |
| `sudo systemctl start mongod`   | Start MongoDB                  |
| `sudo systemctl stop mongod`    | Stop MongoDB                   |
| `sudo systemctl restart mongod` | Restart MongoDB                |
| `sudo systemctl status mongod`  | Check MongoDB status           |
| `mongosh`                     | Open the MongoDB shell           |
 
> [!NOTE]
> MongoDB listens on `localhost:27017` by default and is not exposed to the internet. Keep it that way unless you enable authentication and configure your firewall.
 
---
 
## Summary
 
| Step | Tool          | Purpose                        |
| ---- | ------------- | ------------------------------ |
| 1    | apt           | Update system packages         |
| 2    | NVM + Node.js | JavaScript runtime             |
| 3    | Git           | Version control                |
| 4    | SSH + GitHub  | Secure repository access       |
| 5    | PM2           | Keep app running in background |
| 6    | Nginx         | Reverse proxy for HTTP traffic |
| 7    | Postman       | Automate token management      |
| 8    | MongoDB       | Database for the Node.js app   |
 
---
 
Written by **Eng. Mahmoud Sakr**
 