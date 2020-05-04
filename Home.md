How to install on Ubuntu
========================

Version: Ubuntu 18.04

Installation

```bash
git clone git@github.com:hk03ne/rss-scraper.git
git pull
sudo docker-compose build
sudo docker-compose up -d
```

Create user.

```bash
sudo docker-compose exec web python create_user.py
```

Input user name and password.

```bash
username: <username>
password: <password>
```

