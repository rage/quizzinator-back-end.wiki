# Tables

![](https://github.com/kaint-ohtu/ohtu/blob/development/doc/ohtu-taulut2.jpg)

## Quiz

<pre>
title:
Name of the quiz.
items:
The questions and the values associated with them, such as the possible choices or maximum length for the answer. It is in JSON-format.

reviewable:
Wether those that take the quiz should review each others' answers.

answered:
If someone has completed the quiz.

open:
Are the questions set to be collapsed by default in the UI.



## OpenQuestion

<pre>
question:text
order:integer
id:integer
quiz_id:integer
</pre>

# Controllers

## POST /quiz
<pre>
{
   title: 'My quiz',
   items: [
      {
         type: 'open_question',
         order: 0,
         question: 'My question'
      },
      ...
   ]
}
</pre>

## GET /quiz/{id}
<pre>
{
   title: 'My quiz',
   items: [
      {
         type: 'open_question',
         order: 0,
         question: 'My question'
      },
      ...
   ]
}
</pre>