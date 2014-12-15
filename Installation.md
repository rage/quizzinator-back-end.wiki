##Prerequisites
<pre>
This application needs JDK, Maven. For development you also need npm and grunt.
</pre>

##Installation
<pre>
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
</pre>

##Adding answer form to a web page
<pre>
To add the answer form to a webpage you need to replace the current url
on line 16 in ng-init="init({ 'api' : [URL]})" with the url where the back end
is located. Similarly you will need to replace the id on line 18 with the
current quiz id of the quiz you want to be shown in the form.
</pre>

##Starting the application
<pre>
To run the application you need to run "mvn spring-boot:run" on ohtu's project
root on terminal or on command prompt. You also must not close that process,
or the application ceases to work.
</pre>