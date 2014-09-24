<pre>
**answer_reader_module**
Answer_reader_module lukee question- ja answer jotka sijaitsevat quiz-olioiden sisällä ja palauttavat niiden sisällä olevan tiedon. Questioneja lukevat funktiot palauttavat kysymyksen ja sen arvon. Read_answers käy läpi kaikki quizin kysymykset ja tallentaa niihin littyvät vaustaukset taulukkoon, jonka se sitten palauttaa.
-Funktiot
  -open_question
  -multiple_choice_question
  -checkbox_question
  -read_answers

**api_module.js**

**authentication_module**
Authentication_module huolehtii käyttäjien autentikoinnista. Käyttäjä tunnistetaan käyttäjänimen perusteella,
joka tallennetaan keksillä käyttäjän koneelle sekä sovelluksen jstorageen.
-Funktiot
  -log_user
  -get_user

**template_module.js**
Template_module sisältää sovelluksen HTML-templatet, sekä niiden renderöimiseen käytetyt funktiot.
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
-Funktiot
  -render_loading
  -render_error
  -render_peer_review
  -render_quiz
  -render_login

**view_module.js**
View_module huolehtii näkymien esittämisestä käyttäjälle, johon se käyttää hyväkseen template_modulen
renderöinti funktioita.
-Funktiot
  -peer_review_display
  -quiz_authenticate_display
  -quiz_form_display
  -quiz_display
</pre>