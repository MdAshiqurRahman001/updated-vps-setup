# VPS Setup Guide 🚀

Complete VPS setup guide for:

- Node.js
- Next.js
- Express.js
- MongoDB Replica Set
- PM2
- Nginx
- SSL (Certbot)
- WebSocket Server

---

# 📌 STEP 1 — Connect to VPS

```bash
ssh root@YOUR_SERVER_IP
```

Enter your VPS password.

---

# 📌 STEP 2 — Update System Packages

```bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y
```

---

# 📌 STEP 3 — Configure Firewall (UFW)

Enable firewall:

```bash
sudo ufw enable
```

Allow required ports:

```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 3000
sudo systemctl start ssh
sudo systemctl enable ssh
```

Check firewall status:

```bash
sudo ufw status
```

Reload firewall:

```bash
sudo ufw reload
```

---

# 📌 STEP 4 — Install NVM & Node.js

Install NVM:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
```

Reload terminal:

```bash
source ~/.bashrc
```

Check NVM version:

```bash
nvm -v
```

Install latest LTS Node.js:

```bash
nvm install --lts
```

Install specific version:

```bash
nvm install 18.17.1
```

Check versions:

```bash
node -v
npm -v
```

> If Node.js does not appear, restart the terminal.

---

# 📌 STEP 5 — GitHub SSH Setup

Check SSH folder:

```bash
ls -al ~/.ssh
```

Generate SSH key:

```bash
ssh-keygen -t rsa -b 4096 -C "your-email@example.com"
```
```bash
ssh-keygen -t rsa -b 4096 -C "github@smtech24.com"
```

Start SSH agent:

```bash
eval "$(ssh-agent -s)"
```

Show public key:

```bash
cat ~/.ssh/id_rsa.pub
```

Copy the key and add it to:

GitHub → Settings → SSH and GPG Keys → New SSH Key

Test connection:

```bash
ssh -T git@github.com
```

---

# 📌 STEP 6 — Install Nginx

Install Nginx:

```bash
sudo apt install nginx -y
```

Start Nginx:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

Check status:

```bash
sudo systemctl status nginx
```

Allow Nginx through firewall:

```bash
sudo ufw allow 'Nginx Full'
```

---

# 📌 STEP 7 — Configure Nginx for Next.js

Create config file:

```bash
sudo nano /etc/nginx/sites-available/yourdomain.com
```

Add this configuration:

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';

        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable site:

```bash
sudo ln -s /etc/nginx/sites-available/yourdomain.com /etc/nginx/sites-enabled/
```

Test Nginx:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

---

# 📌 STEP 8 — Configure Backend Server

Create backend config:

```bash
sudo nano /etc/nginx/sites-available/api.yourdomain.com
```

Add:

```nginx
server {
    listen 80;
    server_name api.yourdomain.com;

    location / {
        proxy_pass http://localhost:5000;

        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Enable configuration:

```bash
sudo ln -s /etc/nginx/sites-available/api.yourdomain.com /etc/nginx/sites-enabled/
```

Reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

# 📌 STEP 9 — Configure WebSocket Server

Create config file:

```bash
sudo nano /etc/nginx/conf.d/websocket.conf
```

Add:

```nginx
server {
    listen 80;
    server_name socket.yourdomain.com;

    client_max_body_size 1000M;

    location / {
        proxy_pass http://localhost:5008;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";

        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_cache_bypass $http_upgrade;
    }
}
```

Reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

# 📌 STEP 10 — Clone & Run Project

Clone repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Go to project folder:

```bash
cd project-folder
```

Install dependencies:

```bash
npm install
```

Build project:

```bash
npm run build
```

Start project:

```bash
npm run start
```

---

# 📌 STEP 11 — Install & Configure PM2

Install PM2:

```bash
npm install -g pm2
```

Check version:

```bash
pm2 --version
```

## Next.js Frontend

```bash
pm2 start npm --name "nextjs-frontend" -- start
```

## Backend Server

```bash
pm2 start dist/server.js --name "backend-api"
```

Useful PM2 commands:

```bash
pm2 list
pm2 logs
pm2 restart all
pm2 stop backend-api
pm2 delete backend-api
```

Enable auto start:

```bash
pm2 startup
pm2 save
```

---

# 📌 STEP 12 — MongoDB Replica Set Setup

Allow MongoDB port:

```bash
sudo ufw allow 27017
```

Open MongoDB config:

```bash
sudo nano /etc/mongod.conf
```

Add:

```yaml
replication:
  replSetName: "rs0"
```

Restart MongoDB:

```bash
sudo systemctl restart mongod
```

Open Mongo shell:

```bash
mongosh
```

Initialize replica set:

```javascript
rs.initiate()
```

Example `.env`:

```env
DATABASE_URL="mongodb://127.0.0.1:27017/appdb?replicaSet=rs0"
```

---

# 📌 STEP 13 — Install SSL Certificate

Install Certbot:

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Generate SSL:

```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

For API subdomain:

```bash
sudo certbot --nginx -d api.yourdomain.com
```

Test renewal:

```bash
sudo certbot renew --dry-run
```

---

# 📌 Useful Commands

Restart Nginx:

```bash
sudo systemctl restart nginx
```

Check ports:

```bash
sudo lsof -i -P -n
```

View PM2 logs:

```bash
pm2 logs
```

Check server resources:

```bash
htop
```

---

# 📌 Recommended Folder Structure

```bash
/var/www/
    ├── frontend/
    ├── backend/
    └── websocket/
```

---

# 📌 Security Recommendations

- Disable root login
- Use SSH keys instead of passwords
- Keep server updated
- Use environment variables
- Never expose MongoDB publicly
- Install fail2ban

Install fail2ban:

```bash
sudo apt install fail2ban -y
```

Enable fail2ban:

```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

---

# 👨‍💻 Author

MD Hasan Akon

GitHub: https://github.com/md-hasan1
```
