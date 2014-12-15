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
Ip address where the answer came from. Can be useful for
removing spam and for other security reasons.

url:
URL of the answer submitting POST-request.

answer:
Array containing the answers to a quiz.

placeholder:
whether or not this answer is a placeholder.

answerDate:
The date this answer was given.
</pre>

##PeerReview
<pre>
review:
Contents of the review.

ratings:
How the review has been rated, every time the review is rated
its rating has 1 added to or subtracted from it.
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

##EventData
<pre>
saveTime:
Time when the clickData was written to memory.

eventTime:
Time when the event ocurred.

element:
Name of the element that had an action performed on it.

action:
The action user did, a click for example.

value:
Value of element after the action.

childElement:
If element clicked has child elements.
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
<pre>
Controllers listen certain paths and then call services or repositories
to perform database operation according to the received HTTP calls.
</pre>

##EventDataController
<pre>
Controller Responsible for path events/. Handles sending and recieving event
data.
</pre>

##ImageController
<pre>
Listens to path images/, handles calls related to up- and downloading images.
</pre>

##IndexController
<pre>
Returns Ohtu's frontpage's address.
</pre>

##PeerReviewController
<pre>
Listens to various different paths. Handles recieving and sending information
concerning peer reviews. This includes the reviews themselves, answers for
reviewing and deciding which users have higher probability to recieve peer
reviews.
</pre>

##Plugincontroller
<pre>

</pre>

##PointController
<pre>
Allows admin to check which users have answered the quiz, how many times
they have answered, how many times they have reviewed other users' answers
and how their reviews have been rated. When queried by user name data for
that single user is returned in form of UserPointModel, and when queried
by quiz the data is returned in the form of QuizPointModel.
</pre>

##QuizAnswerController
<pre>
Is responsible for recieving, sending and deleting answers to quisez.
It is also responsible for returning a list of users that have answered
the quiz.
</pre>

##QuizController
<pre>
Is responsible for creating, editing and returning quizes. It is also
responsible for handling placeholder answers and returning user data.
</pre>

#Domains
<pre>
Domains are classes that have their own repository(database table).
</pre>

##EventData
<pre>
Domain representing events that are consequence of user actions,
such as clicking a button, when users answer the quizes.
</pre>

##FileObject
<pre>
Domain for saving pictures into the database.
</pre>

##PeerReview
<pre>
Domain for reviews that the users give to each others answers.
</pre>

#Models
<pre>
Models are classes for objects that contain information, but do
not have their own repositories and thus are not saved in the
database. Instead they are composed from information gathered from 
different repositories and formatted into a form in that certain methods
can use.
</pre>

##EventDataModel
<pre>
EventDataModel is the form in which the front end sends the event data for
the back end. It is reformatted by the EventDataService into a form that can
be saved into the EventDataRepository.
</pre>

##NewAnswerResponseModel
<pre>
Model for when the user makes a new answer to the quiz. It is used by
QuizService's submit answer and contains less information than the domain
QuizAnswer.
</pre>

##QuizPointModel
<pre>
This model is used by point service, it contains the quiz, list of
users that have answered it, list of users that have reviewed other
user's answer and list of users that have rated other user's review.
</pre>

##UserDataModel
<pre>
Model containing username, the number of answers given and wether
the user has improved his answer after recieving a peer review.
User data is implicitly connected to one quiz, because of the
way the data is collected from the repositories.
</pre>

##UserPointModel
<pre>
This model is used by PointService it contains user's username,
how many times the user has answered the quiz, how many times
the user has reviewed other users' answers and how many times the
user has rated other users' reviews.
</pre>

#Serializer and deserializer
<pre>
UserJsonSerializer and UserJsonDeserializer are used by the domain User
to convert username into JSON from string and to string from JSON.
</pre>
