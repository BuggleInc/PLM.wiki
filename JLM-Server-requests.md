Definition of the JLM Server different requests, sent in JSON

### StudentServlet (/student)

The user executed an exercise:

* action = executed
* username = username
* course = course id
* exoname = exo name
* exolang = exo language
* passedtests = number of passed tests
* totaltests = total number of tests
=> Response : true/false

The user launched JLM:

* action = join
* username = username
=> Response : true/false

The user is still working in JLM (every 60 seconds):

* action = heartbeat
* username = username
=> Response : true/false

The user exited JLM:

* action = leave
* username = username
=> Response : true/false

The user changed of exercise:

* action = switch
* username = username
* course = course id
* exoname = exo name
* exolang = exo language
=> Response : true/false

### CourseServlet (/course)

Get all courses ids:

* action = allids
=> Response : Array String = ids

### AlertServlet (/alert)

//TODO

### TeacherServlet (/teacher)

Create a new course:

* action = new
* course = course id
* password = course password (for the students)
* teacher_password = course teacher password (to administrate courses)
=> Response : true/false

Download updated courses data:

* action = refresh
=> Response :
* Array 1 String = 
* Array 2 String = 
* Array 3 String = 
* Array 4 String = 

Delete a course:

* action = remove
* course = course id
* password = teacher password
=> Response : true/false
