```
DATABASE_NAME=database
DATABASE_USERNAME=user
DATABASE_PASSWORD=password
DATABASE_SERVER=localhost:5342

export DATABASE_NAME DATABASE_USERNAME DATABASE_PASSWORD

java -jar ohtu.war --spring.profiles.active=production --server.address=127.0.0.1 --server.port=8080 $1 2>&1 1>>ohtu-log &
JAVA_PID=$!
echo $JAVA_PID>.ohtutomcat.pid
echo Started ohtu tomcat spring boot thing with PID $JAVA_PID
```