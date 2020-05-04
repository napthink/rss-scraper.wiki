Ubuntu 18.04

```
sudo snap install docker
cd ~
git clone git@github.com:hk03ne/rss-scraper.git
git pull
sudo docker-compose build
sudo docker-compose up -d
```