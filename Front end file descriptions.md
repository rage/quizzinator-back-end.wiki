<pre>
**answer_formatter**
Answer_formatter handles formatting the contents of question and answer object into a format that the other parts of the application can handle. It contains separate functions for formatting input and output. Functions that are called by other modules are nested inside the _public variable. The functions contained there use the module's formatting functions. The formatting functions for input are nested inside the inpu_formatters variable and the functions for output inside the output_formatters variable.

Private functions:
  -basic_input_formatter(item, type)
  -var input_formatters {
    -open_question(item)
    -checkbox_question(item)
    -multiple_choice_question(item)
    -test_container(item) }
  -basic_output_formatter(item)
  -var output_formatters {
    -open_question(item)
    -checkbox_question(item)
    -multiple_choice_question(item) }

Public functions:
  -_public.input(quiz)
  -_public.output(quiz)

**api_module.js**

**authentication.js**
Authentication.js handles the authentication of the users. The users are recognized by their user id, which is stored into a cookie and into the applications storage. The functions that are called by other modules are located inside var _public.

Functions:
  -add_to_storage(key, value)
  -fetch_from_storage(key)

Functions nested inside var _public:
  -log_user(username)
  -get_user()
  -log_out_user()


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