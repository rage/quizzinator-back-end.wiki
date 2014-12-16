```
DATABASE_NAME=database
DATABASE_USERNAME=user
DATABASE_PASSWORD=password

export DATABASE_NAME DATABASE_USERNAME DATABASE_PASSWORD

java -jar ohtu.war --spring.profiles.active=users --server.address=127.0.0.41 --server.port=21967 $1 2>&1 1>>ohtu-log &
JAVA_PID=$!
echo $JAVA_PID>.ohtutomcat.pid
echo Started ohtu tomcat spring boot thing with PID $JAVA_PID
```