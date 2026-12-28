### How to Point Domain and Deploy FastAPI Project using Github on Uvicorn & Nginx Remote Server or VPS
- Get Access to Remote Server via SSH
```sh
Syntax:- ssh -p PORT USERNAME@HOSTIP
Example:- ssh -p 1034 raj@216.32.44.12
```
- Verify that all required softwares are installed
```sh
nginx -v
python --version  OR python3 --version
- SQLite is Included with Python
  python -c "import sqlite3; print(sqlite3.sqlite_version)"
git --version
psql --version
uv --version
```
- Install Software (If required)
```sh
sudo apt update
sudo apt upgrade
sudo apt install nginx
sudo apt install python OR sudo apt install python3
sudo apt install git
sudo apt install postgresql postgresql-contrib
curl -LsSf https://astral.sh/uv/install.sh | sh
```
- Verify Nginx is Active and Running
```sh
sudo service nginx status
```
- Verify Web Server Ports are Open and Allowed through Firewall (If not then allow them)
```sh
sudo ufw status verbose
sudo ufw allow ssh
sudo ufw allow www
sudo ufw allow https
sudo ufw enable

```
- Exit from Remote Server
```sh
exit
```
- Login to Your Domain Provider Website
- Navigate to Manage DNS
- Add Following Records:

| Type | Host/Name | Value |
| :---: | :---: | :--- |
| A     | @     | Your Remote Server IP |
| A     | www   | Your Remote Server IP |
| AAAA  | @     | Your Remote Server IPv6 |
| AAAA  | www   | Your Remote Server IPv6 |

- Copy Project from Local Machine to Remote Server or VPS. There are two ways to do it:-
  1. Using Command Prompt
      - On Local Windows Machine Make Your Project Folder a Zip File using any of the software e.g. winzip
      - Open Command Prompt
      - Copy Zip File from Local Windows Machine to Linux Remote Server
      ```sh
      Syntax:- scp -P Remote_Server_Port Source_File_Path Destination_Path
      Example:- scp -P 1034 backend.zip raj@216.32.44.12:
      ```
      - Copied Successfully
      - Get Access to Remote Server via SSH
      ```sh
      ssh -p 1034 raj@216.32.44.12
      ```
      - Unzip the Copied Project Zip File
      ```sh
      unzip backend.zip
      ```
      
  2. Using Github (Recommended)
      - Open Project on VS Code then Create a .gitignore File (If needed)
      - Push your Poject to Your Github Account as Private Repo
      - Make Connection between Remote Server and Github Repo via SSH Key
      - Generate SSH Keys
      ```sh
      ssh-keygen -f ~/.ssh/backend_ed25519 -t ed25519 -C "backend_github"
      ```
      - If Permission Denied then Own .ssh then try again to Generate SSH Keys
      ```sh
      Syntax:- sudo chown -R user_name .ssh
      Example:- sudo chown -R raj .ssh
      ```
      - Open Public SSH Keys then copy the key
      ```sh
      cat ~/.ssh/file_name.pub
      ```
      - Go to Your Github Repo
      - Click on Settings Tab
      - Click on Deploy Keys option from sidebar
      - Click on Add Deploy Key Button and Paste Remote Server's Copied SSH Public Key then Click on Add Key
      - Create SSH Config File inside .ssh folder then config host
        ```sh 
        cd ~/.ssh
        sudo touch config
        sudo nano config
        ```
        - Copy Paste below code inside config file
          ```sh
          Host backend
            HostName github.com
            User rajsolodev
            IdentityFile ~/.ssh/backend_ed25519
            IdentitiesOnly yes
          ```
        - Verify the Github Connection using your config ``` ssh -T git@backend ```
      - Clone Project from your github Repo using SSH Path It requires to setup SSH Key on Github
      ```sh
      Syntax:- git clone ssh_repo_path
      Example:- git clone git@backend:rajsolodev/backend.git
      ```
- Copy .envexample to .env then change values (if needed)
```sh
cd ~/backend
cp .envexample .env
```
- Install Dependencies
```sh
cd ~/backend
uv sync --frozen --no-dev
```
- Install Gunicorn and uvicorn worker
```sh
cd ~/backend
uv add gunicorn uvicorn-worker
```
- Create System Service File for Gunicorn
```sh
sudo nano /etc/systemd/system/backend.gunicorn.service
```
- Write below code inside backend.gunicorn.service File
```sh
[Unit]
Description=Gunicorn instance to serve backend FastAPI App
After=network.target

[Service]
User=raj
Group=www-data
WorkingDirectory=/home/raj/backend
Environment="PATH=/home/raj/backend/.venv/bin:/home/raj/.local/bin:/usr/local/bin:/usr/bin:/bin"
Environment="PYTHONUNBUFFERED=1"
ExecStart=/home/raj/backend/.venv/bin/gunicorn app.main:app \
    --workers 4 \
    --worker-class uvicorn_worker.UvicornWorker \
    --bind 127.0.0.1:8000 \
    --access-logfile - \
    --error-logfile -
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```
- Start Gunicorn Service
```sh
sudo systemctl start backend.gunicorn.service
```
- Enable Gunicorn Service
```sh
sudo systemctl enable backend.gunicorn.service
```
- Check Gunicorn Status
```sh
sudo systemctl status backend.gunicorn.service
```
- Restart Gunicorn (You may need to restart everytime you make change in your project code)
```sh
sudo systemctl daemon-reload
sudo systemctl restart backend.gunicorn
```
- Create Virtual Host File
```sh
sudo nano /etc/nginx/sites-available/backend
```
- Write following Code in Virtual Host File
```sh
# Redirect www to non-www
server {
    listen 80;
    server_name www.example.com;
    return 301 $scheme://example.com$request_uri;
}

# Main FastAPI App
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
- Enable Virtual Host or Create Symbolic Link of Virtual Host File
```sh
sudo ln -s /etc/nginx/sites-available/backend /etc/nginx/sites-enabled/backend
```
- Check Configuration is Correct or Not
```sh
sudo nginx -t
```
- Restart Nginx
```sh
sudo service nginx restart
```
- Restart Gunicorn (You need to restart everytime you make change in your project code)
```sh
sudo systemctl daemon-reload
sudo systemctl restart backend.gunicorn
```

- Create Database and Role
```sh
sudo -u postgres psql
CREATE USER raj WITH PASSWORD 'YOUR_STRONG_PASSWORD';
CREATE DATABASE sotenodb OWNER raj ENCODING 'UTF8' TEMPLATE template0;
ALTER SCHEMA public OWNER TO raj;
\q
```
- Verify TCP + password auth works (this is exactly how the app will connect):
```sh
PGPASSWORD='YOUR_STRONG_PASSWORD' psql -h 127.0.0.1 -U raj -d sotenodb -c "SELECT version();"
```
- Run Alembic migrations on the Server
```sh
cd ~/backend
uv run alembic upgrade head
```
- Restart Gunicorn (You may need to restart everytime you make change in your project code)
```sh
sudo systemctl daemon-reload
sudo systemctl restart backend.gunicorn
```
- Restart Nginx
```sh
sudo service nginx restart
```
- Now you can make some changes in your project local development VS Code and Pull it on Remote Server (Only if you have used Github)
- Pull the changes from github repo
```sh
cd ~/backend
git pull
```
- Restart Gunicorn (You may need to restart everytime you make change in your project code)
```sh
sudo systemctl daemon-reload
sudo systemctl restart backend.gunicorn
```
## Secure with HTTPS using Certbot

- Install Certbot:
```sh
sudo apt install certbot python3-certbot-nginx
```

- Generate SSL certificates and auto-configure Nginx:
```sh
sudo certbot --nginx -d example.com -d www.example.com
```
