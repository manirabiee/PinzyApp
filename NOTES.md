## FastAPI


## To Do


## Local Development

### Web server
uvicorn app.main:app --reload
celery -A app.celery.celery_app.celery_instance worker --loglevel=info
cd vuejs && npm run dev
celery -A app.celery.celery_app.celery_instance beat --loglevel=info

### Migrations & Postgre
psql -U evalshine -d pinterest
alembic revision --autogenerate -m "init"
alembic upgrade head

### Test Postgres
psql -U evalshine -d pinterest_test_db

### Redis
#### Redis tokens revoke
redis-cli -h localhost -p 6379 -n 1
#### Redis cache
redis-cli -h localhost -p 6379 -n 2
#### Redis celery BROKER
redis-cli -h localhost -p 6379 -n 3
#### Redis celery RESULT
redis-cli -h localhost -p 6379 -n 4
#### Redis celery REDBEAT
redis-cli -h localhost -p 6379 -n 5
#### Redis Limiter
redis-cli -h localhost -p 6379 -n 6


### MongoDB
mongosh "mongodb://evalshine:docent1315@localhost:27017/pinterest_mongo_db"

### Mysql
mysql -u evalshine -p
USE pinterest_mysql_db

### Flower
celery -A app.celery.celery_app.celery_instance flower

### RabbitMQ
http://localhost:15672/#/ - guest guest

## Production Development

### server
ssh root@185.239.50.119
kKAn1XUfFl1la38M94
ssh root@shutsuensha.ru
kKAn1XUfFl1la38M94

### Before commit Gitlab
pytest
ruff check --fix
ruff format

### Monitoring
df -h
free -h
htop
docker stats
dmesg | grep -i kill

### Builds
/builds/k67jB0VlX/0/shutsuensha/pinterest-clone-vue3-fastapi

### Nginx auth_basic
/home/auth

### Sentry
https://pint3restxyz.sentry.io/issues/

### Gitlab
https://gitlab.com/shutsuensha/pinterest-clone-vue3-fastapi

### Project Architecture
https://www.figma.com/board/cYwXGylDz5JMIv8rdZvYmX/Pint3rest-Architecture?node-id=0-1&p=f&t=83PG2M1vGBCNhEja-0

### Adminvps
https://my.adminvps.ru/clientarea.php?action=productdetails&id=155181

### scp
scp -r /home/evalshine/pinterest-media/notauth root@shutsuensha.ru:/home/evalshine/pinterest-media
scp -r /home/evalshine/pinterest-media/stream root@shutsuensha.ru:/home/evalshine/pinterest-media/stream

### Backup
Backup для media
cp -r pinterest-media/ backup/

Backup for database
docker exec -t postgres_db_container pg_dump -U evalshine -F c -b -v -f /tmp/pinterest_backup.dump pinterest
docker cp postgres_db_container:/tmp/pinterest_backup.dump /home/evalshine/backup/pinterest_backup.dump
docker exec -it postgres_db_container rm /tmp/pinterest_backup.dump

Backup Respore database
docker cp /home/evalshine/backup/pinterest_backup.dump postgres_db_container:/tmp/
docker exec -it postgres_db_container pg_restore -U evalshine -d pinterest --data-only -v /tmp/pinterest_backup.dump
