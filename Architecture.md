#Overview
<pre>
The architecture for this application consists os three major parts:
-The back end, which has been implemented in Java Spring.
-The front end for creating and editing quizes, implemented
in AngularJS.
-Quiz-lib, the front end for viewing and answering quizes, also implemented
in AngularJS.
</pre>

##Back end
<pre>
The back end contains the database tables and the functionality that
is required to use them. The tables are implemented with Spring's
JpaRepository.

Each repository is connected to a domain which describes the object
stored into the repository. There are also models that can contain
information from different domains to be used by some methods that
require specific information that is not located in a single
repository or domain. Model objects are created by collecting the
required information from the relevant repositories and saving it into
the model object.

Controllers perform GET/POST operations. Simpe operations are done
directly to the relevant repository, but for more complex operations
a relevant service is called which handles the reading or writing
to the repository.
</pre>

##Front end for creating and editing quizes
<pre>
Architecture is made up from controllers, services and views, and
is quite similar to MVC.

The controllers contain all business logic for the front. Each
controller is responsible for one view. Services are responsible
for helping controllers communicate with the back end where all
data is located. They convert the relayed data to a proper format
and perform HTTP GET and POST calls. Basically the services are
a interface between back and front ends.

For more detailed explanation check front end documentation-page
in the wiki.
</pre>

##Quiz-lib
<pre>
The architecture for quiz-lib is identical to the other front end.
</pre>