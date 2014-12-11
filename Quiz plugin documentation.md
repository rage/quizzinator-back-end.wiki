#Overview

Here is the documentation for the quiz-lib project. The project can be found
in https://github.com/kaint-ohtu/quiz-lib. The purpose of the plugin is to
offer the functionality for users to answer the quizes created with the ohtu
application. 

#Adding a quiz to your website

##Include the files

Add these inside your <code>head</code>-tag:

```
<!-- Font awesome for the icons -->
<link href="//maxcdn.bootstrapcdn.com/font-awesome/4.2.0/css/font-awesome.min.css" rel="stylesheet">

<link rel="stylesheet" href="API_URL/assets/css/quiz-plugin.min.css">

<script src="API_URL/assets/js/quiz-plugin.min.js"></script>
```

Change the <code>API_URL</code> depending on in which url the Quiznator application can be found.

##Set up the application

Change your <code>body</code>-tag like this:

```
<body ng-app="QuizApp" ng-controller="MainController" ng-init="init({ 'api': 'API_URL' })" ...>
```

Change the <code>API_URL</code> like you did before.

##Add a quiz

```
<div ng-controller="QuizController" ng-init="init({ 'id': QUIZ_ID })" quiz><div ng-include="view"></div></div>
```
Change the <code>QUIZ_ID</code> to be the id of your quiz.

##Add a peer review form

```
<div ng-controller="PeerReviewController" ng-init="init({ 'id': QUIZ_ID })" quiz><div ng-include="view"></div></div>
```
Change the <code>QUIZ_ID</code> like you did before.

#License

MIT

##Third party licenses

| Component | License |
| ----------- | -------- |
| AngularJS   | MIT      |
| Bootstrap   | MIT      |
| Font Awesome | SIL OFL 1.1 |
| Font Awesome code | MIT |
| highlight.js | BSD |
| jQuery | MIT |
| jStorage | Unlicense |
| lz-string | WTFPL |
| Raphaël | MIT |
| Raphael SketchPad | MIT |

#Developing

##Installing the dependencies

Run <code>npm install</code> in the root of the plugin to install all the dependecies.

##Developing with Grunt

Run <code>grunt</code> to run the default task descriped in the <code>Gruntfile.js</code>. Other tasks are <code>template-cache</code> (for caching the templates) and <code>build</code> for uglifying the js-files, compiling less-files and caching the templates. Default tasks performs the same tasks, including <code>watch</code>.

##Running the tests with Karma

Run <code>karma start</code> in the root of the plugin (after installing the dependencies of course).

#Controllers

##MainController

Main_controller is the outermost controller in the plugin, its scope is
visible to all other controllers. Main controller's scope contains username,
meta information concerning the quiz (different deadlines, if the user has
answered the quiz already) and url to where the quiz can be found. The url
can be set in index.html, which can be found in the project root.

##QuizController

Quiz-controller handles logging in and out, viewing quiz to the user,
answering the quiz and logging and sending events to the back end in
certain intervals. It is also responsible for selecting which quiz to
get and getting it. The quiz is selected by giving the numerical id of
desired quiz to the quiz_controllers init function as a parameter. The
parameter can be set in index.html.


##PeerReviewController

Peer_review_controller is responsible for fetching and viewing answers other
users have given and then sending the reviews that the current user gives
to those answers to the back end. Only one answer can be reviewed at a time,
but it is possible to set several rounds to the review process. In each round
the user chooses a answer and gives it a review. The number of rounds is set
when the quiz is created.


##PeerReviewViewerController

Peer_review_viewer_controller is the controller for the peer_reviews.html
widget. Peer_review_viewer_controller fetches peer reviews other users have
given and then shows those to the user. User can then rate them by clicking
the thumb up or thumb down buttons under each peer review. Buttons can be
clicked multiple times, but the sequential clicks replace the previous
ratings. For example if user rates a peer review positively at first he can
change it into a negative later. Clicking the same button more than once has
no effect. The number of reviews that are shown is set at the creation of the
quiz.


##ReviewsController

Reviews_controller fetches and shows peer reviews given to the user for the
current quiz. The peer reviews can also be rated in the in the same way as
in the peer_review_viewer_controller. Reviews_controller always fetches and
shows every peer review the user has recieved.



#Directives

Mostly small jQuery-plugin turned in to directives. Most important directive is most likely the <code>sketchpad</code> directive, which is used in the sketchpad widget.

#Services

##AnswerFormatter

AnswerFormatter service formats the user's answer to the quiz before it's sent and also the widgets before they are displayed to the user. 

## API

API service is used to handle the communication between the API and the application.

## Authentication

Authentication service is used to login and logout users inside controllers. It saves logged user in a cookie. To login user call <code>Authentication.login('nameOfTheUser')</code> and to logout call <code>Authentication.logout</code>

## Auth

Basic authentication plugin, which can be called outside the controllers to login and logout users. Login a user by calling <code>Auth.login('nameOfTheUser')</code> and logout the user by calling <code>Auth.logout()</code>.

#Views
All templates are in the <code>views</code>-folder. Most common files are in the root of the folder. In the <code>widgets</code> folder there are templates for displaying the widgets (f.e. open question, multiple choice question) in the quiz and in the <code>answers</code> folders there are templates for displaying the answers to these widgets.