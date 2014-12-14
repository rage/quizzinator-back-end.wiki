#Overview

Here is the documentation for the front-end and user interface code in the
ohtu project.

The front-end code can be found in <code>src/main/webapp/assets</code> from the project
root. The actual Javascript files can be found from the path 
<code>src/main/webapp/assets/js/app</code>.

#Development

##Grunt

The <code>Gruntfile.js</code> is located in the root of the <code>assets</code> folder. The default task runs <code>uglify</code>, <code>less</code>, <code>cssmin</code> and <code>watch</code>. Run the default task by executing <code>grunt</code> in the <code>assets</code> folder.

##Tests

The front-end tests are made with <a href="http://jasmine.github.io/">Jasmine</a> testing framework and can be run with <code>mvn jasmine:bdd</code> in the root of the project. Test files can be found in <code>js/test/app</code> folder.

#Controllers

The controllers can be found in <code>src/main/webapp/assets/js/app/controllers</code>.

##CreateQuizController

Handels the creation of new quizes. Is the controller for the view <code>quiz/new.html</code>.

##EditQuizController

Handels the editing of existing quizes. Is the controller for the view
<code>quiz/edit.html</code>. 

##ImageController

Handles sending images to the back end with POST-calls and getting them
with GET-calls. Is the controller for the image widget and its template can be found in <code>quiz/widgets/image.html</code>.

#ManageQuizController
Holds are widget (like open question, multiple choice question etc.) information and their manipulation functions. It is the parent controller of <code>CreateQuizController</code> and <code>EditQuizController</code>.

##QuizAnswersController
Handles getting the answers given by the users for the quizes from the
back end and removing existing answers. Is the controller for the view
<code>quiz/quiz_answers.html</code>.

##QuizDefaultAnswersController

Handles creating default answers for quizes so the first user who
answers the quiz can see and review an existing answer. Is the
controller for the view <code>quiz/default_answers.html</code>.


##QuizListController

Handles listing and cloning existing quizes. The cloning is done by creating a
quiz that is otherwise identical to the cloned quiz except that it
has a different id.


##ReviewsController

Handles getting peer reviews given to the users and up- or downvoting
them. Is the controller for the view <code>quiz/reviews.html</code>.


##ShareQuizController

Exists only to pass the quiz id and the URL for the API so the view
<code>quiz/share.html</code> can show them to the user.


#Directives

Mostly jQuery plugins which have been turned into directives. Directives can be found in <code>src/main/webapp/assets/js/app/directives</code>.


#Services

Services are located in <code>src/main/webapp/assets/js/app/services</code>.

##AnswerFormatter

Formats the quiz before sending it to the backend and also formats the quiz before displaying it to the user.

##QuizAPI

Contains functions for making HTTP GET and POST calls for creating and listing quizes, retrieving answers to a quiz etc. The functions are used by functions belonging to the controllers.

#Views
The HTML views are located in <code>src/main/webapp/assets/js/app/services</code>.
The views folder contains two other folders: quiz and widgets.
The quiz folder contains views for different operations, such as
creating or editing a quiz. The widgets folder contains HTML files
for the components that quizes consists of, such as different
question types.
