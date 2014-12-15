##Prerequisites

This application needs JDK, Maven. For development you also need npm and grunt.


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
installing everything run grunt on those locations. And Lastly yuo need to run
"mvn spring-boot:run" on ohtu's project root.

##Adding a quiz to your website

<strong><a href="https://github.com/kaint-ohtu/ohtu/wiki/Quiz-plugin-documentation">Read the instructions here</a></strong>

##Starting the application

To run the application you need to run "mvn spring-boot:run" on ohtu's project
root on terminal or on command prompt. You also must not close that process,
or the application ceases to work.
