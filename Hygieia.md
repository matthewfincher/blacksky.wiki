### [Setup Hygieia](https://github.com/capitalone/Hygieia/blob/master/Setup.md)
```
mvn clean install package
mvn install
mvn clean package -pl api docker:build
mvn clean package -pl UI docker:build
mvn docker:build
docker-compose up -d

docker exec -t -i mongodb2 bash
mongo 192.168.64.2/admin  --eval 'db.getSiblingDB("dashboard").createUser({user: "db", pwd: "dbpass", roles: [{role: "readWrite", db: "dashboard"}]})'

docker-compose restart
docker port hygieia-ui
```