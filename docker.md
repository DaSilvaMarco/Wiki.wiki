Start containers
```bash
docker-compose up -d
```

Lists all containers
```bash
docker-compose ps
```

Restart a container 
```bash
docker restart NAMEOFCONTAINER
```

Restart all containers
```bash
docker-compose restart
```

Watch logs of the container
```bash
docker logs sardine-box_php_1
```

Import SQL file to a container
```
docker exec -i CONTAINER_DB mysql --uUSERNAME -pPASSWORD NAME_DB < PATH_DU_FICHIER
```
