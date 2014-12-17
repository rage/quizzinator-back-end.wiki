##Prerequisites

This application needs Java 6 runtime and uses Maven for building and testing automation. For development you also need npm and grunt.

##Installation

The application is composed of two parts: ohtu and quiz-lib. There are
two ways of installing both of them: downloading a zip file that contains
the projects and extracting it to a desired location on the computer or
downloading the projects using Git.

The download button can be found on the project's front page on the right side
under settings. After downloading, extract the project to a location of your
liking.

Another way of getting the projects is via Git. On Windows this can be done
with Git Bash, on Linux you can use terminal. Just go to a folder where you
want the project to be and use git clone, for example:
"git clone https://github.com/kaint-ohtu/ohtu".

You will need both projects: ohtu at https://github.com/kaint-ohtu/ohtu and
quiz-lib at https://github.com/kaint-ohtu/quiz-lib.

After succesfully getting the projects on your computer you need to run "npm
install" on quiz-lib's root and ohtu's /src/webapp/assets/. You might also
need to run "npm install -g grunt" on those locations to install grunt. After
installing everything run grunt on those locations.

##Building

Build the application WAR package with Maven by running `mvn package`. To skip the tests, run the command with `-DskipTests` option. The WAR package can be found from `target` directory. By default Maven attempts to download latest version of **quiz-lib** js and css files from github. This can be skipped by using `-DskipDownload` option. `src/main/webapp/assets/css/quiz-plugin.min.css` and `src/main/webapp/assets/js/quiz-plugin.min.js` should exists to succesfully serve plugin files from the same server.

##Adding a quiz to your website

<strong><a href="https://github.com/kaint-ohtu/ohtu/wiki/Quiz-plugin-documentation">Read the instructions here</a></strong>

##Starting the application

###Testing and development
To run the application you need to run "mvn spring-boot:run" on ohtu's project
root on terminal or on command prompt. The application uses a development profile and an in-memory database by default. You also must not close that process,
or the application ceases to work.

###Production
The project contains a `Procfile` and can be used with Heroku without extra configuration.

WAR file can be run with `java -jar ohtu.war`. Without other options the application is run using the same in-memory database. The default production configuration is made for PostgreSQL database and can be activated with option `--spring.active.profile=production`. This profile uses following environment variables to connect to a PostgreSQL database.

| variable          | example        |
| ----------------- | -------------- |
| DATABASE_SERVER   | localhost:5432 |
| DATABASE_NAME     | quizprod       |
| DATABASE_USERNAME | quizusr        |
| DATABASE_PASSWORD | d8f1a700       |

Options `--server.address` and `--server.port` determine the IP-address and TCP-port to listen to.

This script has been used to test the application in production like-environment.

```
DATABASE_NAME=quizdb
DATABASE_USERNAME=quizusr
DATABASE_PASSWORD=f0d0aa7b6
DATABASE_SERVER=localhost:5432

export DATABASE_SERVER DATABASE_NAME DATABASE_USERNAME DATABASE_PASSWORD

java -jar ohtu.war --spring.profiles.active=production --server.address=127.0.0.41 --server.port=21967 $1 2>&1 1>>ohtu-log &
JAVA_PID=$!
echo $JAVA_PID>.ohtutomcat.pid
echo Started ohtu tomcat spring boot thing with PID $JAVA_PID
```

Changing the database to something else requires editing profile configuration files under `src/main/resources/`. Simply changing `spring.datasource.driverClassName` setting, adding the new driver to `pom.xml` and recompiling might be enough.