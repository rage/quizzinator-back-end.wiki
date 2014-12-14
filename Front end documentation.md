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

##quiz_answers_controller
<pre>
Handles getting the answers given by the users for the quizes from the
back end and removing existing answers. Is the controller for the view
quiz_answers.html.
</pre>

##quiz_default_answers_controller
<pre>
Handles creating default answers for quizes so the first user who
answers the quiz can see and review an existing answer. Is the
controller for the view default_answers.html.
</pre>

##quiz_list_controller
<pre>
Handles cloning existing quizes. The clonin is done by creating a
quiz that is otherwise identical to the cloned quiz except that it
has a different id.
</pre>

##reviews_controller
<pre>
Handles getting peer reviews given to the users and up- or downvoting
them. Is the controller for the view reviews.html.
</pre>

##share_quiz_controller
<pre>
Exists only to pass the quiz id and the URL for the API so the view
share.html can show them to the user.
</pre>

#Directives
<pre>
Directives used in the HTML-pages are located in
src/main/webapp/assets/js/app/directives.
</pre>

#Services
<pre>
Services are located in src/main/webapp/assets/js/app/services.
</pre>

##answer_formatter
<pre>

</pre>

##quiz_api_service
<pre>
Contains functions for making HTTP GET and POST calls. The functions are used
by functions belonging to the controllers.
</pre>

#Views
<pre>
The HTML views are located in src/main/webapp/assets/js/app/services.
The views folder contains two other folders: quiz and widgets.
The quiz folder contains views for different operations, such as
creating or editing a quiz. The widgets folder contains HTML files
for the components that quizes consists of, such as different
question types.
</pre>
