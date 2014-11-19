# Tables

![](https://github.com/kaint-ohtu/ohtu/blob/development/doc/tables.jpg)

## Quiz

<pre>
title:
Name of the quiz.

items:
An array containing the questions and the values associated with them and
other widegts such as peer revies or code samples.

reviewRounds:
How many times user givs reviews after answering the quiz.

myLatestAnswer:
User's previous answer to this quiz.

reviewable:
Wether those that take the quiz should review each others' answers.

answered:
If someone has completed the quiz.

isOpen:
Are the questions set to be collapsed by default in the UI.

answerDeadline:
Deadline to answering the quiz. After deadline has passed answering becomes
impossible. This and all other dates are in form: yyyy-mm-dd.

reviewDeadline:
Deadline for giving peer reviews. After deadline has passed reviewing becomes
impossible.

answerImproveStart:
The date when improving one's answer becomes possible.

answerImproveDeadline:
Deadline for improving one's answer. After deadline has passed answering
becomes impossible.
</pre>

##QuizAnswers
<pre>

</pre>

# Controllers

## POST /quiz
<pre>
{
   title: 'My quiz',
   items: [
      {
         id: 1,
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
   id: 1,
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