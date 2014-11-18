#Overview
<pre>
Here is the documentation for the front end/user interface code in the
ohtu project.

The front end code can be found in src/main/webapp/assets from the project
root. The actual Javascript files can be found from the path 
src/main/webapp/assets/js/app.
</pre>

#Controllers
<pre>
The controllers can be found in src/main/webapp/assets/js/app/controllers
</pre>

##create_quiz_controller
<pre>
Handels the creation of new quizes. Is the controller for the view new.html.
</pre>

##edit_quiz_controller
<pre>
Handels the editing of existing quizes. Is the controller for the view
edit.html. 
</pre>

##image_controller
<pre>
Handles sending images to the back end with POST-calls and getting them
with GET-calls. Is the controller for the image.html widget.
</pre>

##manage_quiz_controller
<pre>

</pre>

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
