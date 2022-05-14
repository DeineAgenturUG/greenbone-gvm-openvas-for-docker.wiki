To upgrade a old Postgresql database with a version below 13, you should run the following:

⚠️ You need to be sure your current GVM Docker Containers are all stopped!
🔔 Make a backup of your Database!

Create a folder for the new upgraded Database like `mkdir -p "$(pwd)/storage/database_new/"` and give the same permissions from your old database folder or give more permissions to the folder like `chmod 777 "$(pwd)/storage/database_new/"`.


[docker-compose.db_upgrade.yml](https://github.com/DeineAgenturUG/greenbone-gvm-openvas-for-docker/blob/main/GVMDocker/docker-compose.db_upgrade.yml) - this is not tested, I have run only the command line.

```Dockerfile
version: '3.1'
services:
  gvm_db_update:
    image: deineagenturug/gvm:latest
    command: "/opt/setup/scripts/db_upgrade.sh"
    volumes:
      - "./storage/database_old:/mnt/pg_old/data"
      - "./storage/database_new:/mnt/pg_new/data"
    restart: no
```

or as command: 

```shell
docker run --rm -ti -v "$(pwd)/storage/database_old:/mnt/pg_old/data" \
       -v "$(pwd)/storage/database_new:/mnt/pg_new/data" \
       deineagenturug/gvm:latest /opt/setup/scripts/db_upgrade.sh
```

