<pre>
**answer_reader_module**
Answer_reader_module reads question nad answer objects that are located inside quiz objects and returns the information that they contain. Functions that read the questions return its question field and its value fields. Read_answers iterates through all queswtions in a quiz object, adss every answer associated to the questions into a array and returns the array..
-Fumctions
  -open_question
  -multiple_choice_question
  -checkbox_question
  -read_answers

**api_module.js**

**authentication_module**
Authentication_module handles the authentication of the users. A user is recognized by its user id, which is stored into a cookie and into the applications storage.
-Functions
  -log_user
  -get_user

**template_module.js**
Template_module contains the HTML-templates used in the application and the functions that are used to render them.
-Templatet
  -loading
  -error
  -quiz_body
  -open_question
  -multiple_choice_question
  -checkbox_question
  -text_container
  -login
  -peer_review
-Functions
  -render_loading
  -render_error
  -render_peer_review
  -render_quiz
  -render_login

**view_module.js**
View_module handles presenting the views to the user. It uses template_module's rendering functions to achieve that.
-Functions
  -peer_review_display
  -quiz_authenticate_display
  -quiz_form_display
  -quiz_display
</pre>