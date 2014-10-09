##quiz_controller.js
<pre>
Quiz_controller contains most of the front-end functionality 
</pre>

##answer_formatter
<pre>
Answer_formatter handles formatting the contents of question and answer object into a format that the other
parts of the application can handle. It contains separate functions for formatting input and output.
Functions that are called by other modules are nested inside the _public variable. The functions contained
there use the module's formatting functions. The formatting functions for input are nested inside the
inpu_formatters variable and the functions for output inside the output_formatters variable.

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
</pre>
##api.js
<pre>
Api.js takes care of the communication between the front-end ant the back-end. It makes post-calls to pass
information from the front-end to the back end and get-calls to get data from the database in the back end.

Public functions:
  -get_guiz(options)
  -answer_quiz(options)
  -send_peer_review(options)
</pre>
##authentication.js
<pre>
Authentication.js handles the authentication of the users. The users are recognized by their user id, which
is stored into a cookie and into the applications storage. The functions that are called by other modules are
located inside var _public.

Functions:
  -add_to_storage(key, value)
  -fetch_from_storage(key)

Functions nested inside var _public:
  -log_user(username)
  -get_user()
  -log_out_user()
</pre>