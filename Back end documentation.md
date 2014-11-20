# Tables

![](https://github.com/kaint-ohtu/ohtu/blob/development/doc/ohtu-taulut2.jpg)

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
user:
The userhash of the user that answered the question.

username:
The username of the user that answered the question.

ip:

url:

answer:
Array containing the answers to a quiz.

reviewCount:
How many times this answer has been reviewed.

placeholder:
whether or not this answer is a placeholder.

answerDate:
The date this answer was given.
</pre>

##PeerReview
<pre>
review:
Contents of the review.

reviewCount:
How many times this peer review has been reviewed.
</pre>

##ReviewRating
<pre>
rating:
Sum of the ratings given to the review. A positive rating adds 1 and a
negative rating subtracts one. It is possigle for rating to be negative.
</pre>

##User
<pre>
hash:
Hash calculated from user's username.

name:
Username
</pre>

##ClickData
<pre>
saveTime:
Time when the clickData was written to memory.

clickTime:
Time when the click was made.

element:
Name of the element that was clicked.

action:

value:

childElement:
</pre>

##fileObject
<pre>
name:
Name of the file.

mediaType:
The type of the file.

size:
The file size.

content:
The data contained in the file.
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