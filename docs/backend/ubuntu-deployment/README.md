# 🚀 How to Host a Node.js Project on Ubuntu Server

A beginner-friendly, step-by-step guide to deploying a Node.js backend on a Ubuntu VPS server — from cloning your project to running it live with HTTPS.

---

## 📋 What You Need Before Starting

- A Ubuntu server (VPS) — from providers like DigitalOcean, Linode, Hetzner, etc.
- Your server's **IP address**
- Your server's **root password** or SSH key
- A **domain name** (optional but recommended for HTTPS)
- Your project hosted on **GitHub**
- A local machine with a terminal (Windows: use PowerShell or Git Bash)

---

## 📑 Table of Contents

1. [Connect to Your Server](#1-connect-to-your-server)
2. [Update the Server](#2-update-the-server)
3. [Install Node.js](#3-install-nodejs)
4. [Install MySQL](#4-install-mysql)
5. [Create a Database and User](#5-create-a-database-and-user)
6. [Install Git and Clone Your Project](#6-install-git-and-clone-your-project)
7. [Configure Environment Variables](#7-configure-environment-variables)
8. [Install Dependencies and Build](#8-install-dependencies-and-build)
9. [Run Database Migrations and Seeds](#9-run-database-migrations-and-seeds)
10. [Run the App as a System Service](#10-run-the-app-as-a-system-service)
11. [Install Nginx and Set Up HTTPS](#11-install-nginx-and-set-up-https)
12. [Useful Commands](#12-useful-commands)
13. [Troubleshooting](#13-troubleshooting)

---

## 1. Connect to Your Server

From your local machine, connect to your server using SSH:

```bash
ssh root@YOUR_SERVER_IP
```

If your server uses a custom SSH port (e.g., 222):

```bash
ssh root@YOUR_SERVER_IP -p 222
```

You will be asked for your password. Type it and press **Enter**.

> 💡 **Tip:** You won't see any characters when typing your password — that is normal.

---

## 2. Update the Server

Always update your server first to get the latest security patches:

```bash
sudo apt update && sudo apt upgrade -y
```

This may take a few minutes. When it finishes, continue to the next step.

---

## 3. Install Node.js

We recommend installing Node.js using **NVM** (Node Version Manager) because it lets you easily switch between Node versions.

```bash
# Install NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Reload your terminal
source ~/.bashrc

# Install the latest LTS version of Node.js
nvm install --lts

# Verify installation
node -v
npm -v
```

You should see version numbers printed for both `node` and `npm`.

---

## 4. Install MySQL

```bash
# Install MySQL server
sudo apt install mysql-server -y

# Start MySQL and enable it to start on boot
sudo systemctl start mysql
sudo systemctl enable mysql

# Run the security setup wizard
sudo mysql_secure_installation
```

During the security wizard:
- Set a strong **root password**
- Answer **Y** (yes) to all other questions

---

## 5. Create a Database and User

Log in to MySQL as root:

```bash
mysql -u root -p
```

Then run these SQL commands (replace the values with your own):

```sql
-- Create a new database
CREATE DATABASE your_database_name;

-- Create a new user with a password
CREATE USER 'your_db_user'@'localhost' IDENTIFIED BY 'YourStrongPassword123!';

-- Give the user full access to the database
GRANT ALL PRIVILEGES ON your_database_name.* TO 'your_db_user'@'localhost';

-- Apply the changes
FLUSH PRIVILEGES;

-- Exit MySQL
EXIT;
```

> 💡 **Tip:** Write down your database name, username, and password — you will need them in the next steps.

---

## 6. Install Git and Clone Your Project

```bash
# Install Git
sudo apt install git -y

# Verify installation
git --version

# Create a folder for your projects
mkdir -p /root/projects
cd /root/projects

# Clone your project from GitHub
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Go into the project folder
cd YOUR_REPO_NAME
```

---

## 7. Configure Environment Variables

It is best practice to store your environment variables in a secure file outside your project folder.

**Create the env file:**

```bash
sudo vim /etc/your-app-name.env
```

Press `i` to start typing, then add your variables:

```env
# App
NODE_ENV=production
PORT=3000

# Database
DB_HOST=localhost
DB_PORT=3306
DB_USER=your_db_user
DB_PASSWORD=YourStrongPassword123!
DB_NAME=your_database_name

# JWT
JWT_ACCESS_SECRET=your_very_long_random_secret_key
JWT_ACCESS_EXPIRY=1d
JWT_REFRESH_SECRET=another_very_long_random_secret_key
JWT_REFRESH_EXPIRY=7d

# Add any other variables your app needs
```

Press `Esc`, then type `:wq` and press **Enter** to save and exit.

**Secure the file so only the server can read it:**

```bash
sudo chmod 600 /etc/your-app-name.env
sudo chown root:root /etc/your-app-name.env
```

---

## 8. Install Dependencies and Build

```bash
# Make sure you are in your project folder
cd /root/projects/YOUR_REPO_NAME

# Install all npm packages
npm install

# Build the TypeScript project to JavaScript
npm run build
```

> ⚠️ **Low RAM Warning:** If your server has less than 1GB of RAM and the build crashes with "heap out of memory", build the project on your **local machine** instead and upload the `dist` folder:
>
> On your local machine:
> ```bash
> npm run build
> ```
>
> Upload to server (run from your local machine):
> ```bash
> # Create the dist folder on the server first
> ssh root@YOUR_SERVER_IP -p 222 "mkdir -p /root/projects/YOUR_REPO_NAME/dist"
>
> # Upload the dist folder
> scp -P 222 -r dist/ root@YOUR_SERVER_IP:/root/projects/YOUR_REPO_NAME/
> ```

**Verify the build was successful:**

```bash
ls dist/
# You should see index.js listed
```

---

## 9. Run Database Migrations and Seeds

**Load your env variables and run migrations:**

```bash
# Export env variables for this session
export $(cat /etc/your-app-name.env | grep -v '#' | xargs)

# Run migrations to create all database tables
npm run db:migrate

# (Optional) Run seeds to insert initial data
npm run db:seed
```

---

## 10. Run the App as a System Service

Running your app as a **systemd service** means it will:
- Start automatically when the server reboots
- Restart automatically if it crashes

**Create the service file:**

```bash
sudo vim /etc/systemd/system/your-app-name.service
```

Press `i` and paste the following (update the paths and names):

```ini
[Unit]
Description=My Node.js App
After=network.target multi-user.target

[Service]
User=root
WorkingDirectory=/root/projects/YOUR_REPO_NAME
ExecStart=/usr/bin/node /root/projects/YOUR_REPO_NAME/dist/index.js
Restart=always
RestartSec=10
Environment=NODE_ENV=production
EnvironmentFile=/etc/your-app-name.env
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=your-app-name

[Install]
WantedBy=multi-user.target
```

Press `Esc`, then type `:wq` and press **Enter** to save.

**Start the service:**

```bash
# Reload systemd to read the new service file
sudo systemctl daemon-reload

# Enable the service to start on boot
sudo systemctl enable your-app-name

# Start the service now
sudo systemctl start your-app-name

# Check if it is running
sudo systemctl status your-app-name
```

You should see `Active: active (running)` in green. Your app is now live!

**Test it:**

```bash
curl http://localhost:3000
# Or with your server IP:
curl http://YOUR_SERVER_IP:3000
```

---

## 11. Install Nginx and Set Up HTTPS

Nginx works as a **reverse proxy** — it receives requests on port 80/443 (HTTP/HTTPS) and forwards them to your Node.js app running on port 3000.

> ⚠️ **Requirement:** You need a domain name pointing to your server's IP address for HTTPS to work.

**Point your domain to your server:**

Go to your domain registrar (Namecheap, Cloudflare, etc.) and add an **A Record**:
- Host: `@` (or `api` for a subdomain like `api.yourdomain.com`)
- Value: `YOUR_SERVER_IP`
- TTL: `Automatic`

Wait 5–30 minutes for DNS to update, then continue.

**Install Nginx and Certbot:**

```bash
sudo apt install nginx certbot python3-certbot-nginx -y
```

**Create an Nginx config for your app:**

```bash
sudo vim /etc/nginx/sites-available/your-app-name
```

Paste the following (replace `yourdomain.com` with your actual domain):

```nginx
server {
    server_name yourdomain.com www.yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_cache_bypass $http_upgrade;
    }
}
```

**Enable the site:**

```bash
# Create a link to enable the site
sudo ln -s /etc/nginx/sites-available/your-app-name /etc/nginx/sites-enabled/

# Test the Nginx config for errors
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx
```

**Get a free SSL certificate:**

```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

Follow the prompts. Certbot will automatically configure HTTPS for you.

Your app is now accessible at `https://yourdomain.com` 🎉

---

## 12. Useful Commands

### Service Management

```bash
# Start the app
sudo systemctl start your-app-name

# Stop the app
sudo systemctl stop your-app-name

# Restart the app
sudo systemctl restart your-app-name

# Check app status
sudo systemctl status your-app-name

# View live logs
sudo journalctl -u your-app-name -f

# View last 50 log lines
sudo journalctl -u your-app-name -n 50 --no-pager
```

### Deploying Updates

When you push new code to GitHub and want to update the server:

```bash
# Go to your project folder
cd /root/projects/YOUR_REPO_NAME

# Pull the latest code
git pull origin main

# Install any new packages
npm install

# Rebuild (or upload new dist from local machine)
npm run build

# Restart the service
sudo systemctl restart your-app-name
```

### Database

```bash
# Log in to MySQL
mysql -u your_db_user -p

# Show all databases
SHOW DATABASES;

# Use your database
USE your_database_name;

# Show all tables
SHOW TABLES;
```

### Nginx

```bash
# Test Nginx config
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx

# View Nginx logs
sudo tail -f /var/log/nginx/error.log
```

---

## 13. Troubleshooting

### App crashes immediately after starting

```bash
# Check the logs for the error
sudo journalctl -u your-app-name -n 50 --no-pager

# Or run manually to see the error directly
node /root/projects/YOUR_REPO_NAME/dist/index.js
```

### Cannot connect to database

```bash
# Test the database connection directly
mysql -u your_db_user -p -e "SELECT 1"

# Make sure MySQL is running
sudo systemctl status mysql
```

### Port already in use

```bash
# Find what is using the port (e.g., 3000)
sudo lsof -i :3000

# Kill the process (replace PID with the actual number)
kill -9 PID
```

### Out of memory during build

Add a swap file to give your server more virtual memory:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Make it permanent
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### SSL certificate not working

```bash
# Renew the certificate manually
sudo certbot renew

# Check certificate status
sudo certbot certificates
```

### Check server memory and disk usage

```bash
# Memory usage
free -m

# Disk usage
df -h

# Running processes
top
```

---

## 🔒 Security Tips for Beginners

- Never commit your `.env` file to GitHub — add it to `.gitignore`
- Use strong, unique passwords for your database
- Keep your server updated regularly: `sudo apt update && sudo apt upgrade -y`
- Consider creating a non-root user for running your app instead of using `root`
- Enable a firewall:
  ```bash
  sudo ufw allow OpenSSH
  sudo ufw allow 'Nginx Full'
  sudo ufw enable
  ```

---

## ✅ Quick Checklist

- [ ] Connected to server via SSH
- [ ] Server updated
- [ ] Node.js installed
- [ ] MySQL installed and secured
- [ ] Database and user created
- [ ] Project cloned from GitHub
- [ ] Environment variables configured
- [ ] Dependencies installed and project built
- [ ] Database migrations ran
- [ ] Systemd service created and running
- [ ] Nginx installed and configured
- [ ] SSL certificate installed
- [ ] App accessible at `https://yourdomain.com`

---

*Made with ❤️ for beginner developers. If you get stuck, check the logs first — they almost always tell you exactly what went wrong.*