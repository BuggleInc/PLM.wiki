Definition of the JLM Server different requests, sent in JSON

# StudentServlet (/student)

## The user executed an exercise:

### Request
* action = executed
* username = username
* course = course id
* exoname = exo name
* exolang = exo language
* passedtests = number of passed tests
* source = source code of the exercise
* totaltests = total number of tests

### Answer
* Boolean (false on unexplained error on server side only)

## The user launched JLM:

### Request
* action = join
* username = username

### Answer
* Boolean (false on unexplained error on server side only)

## The user is still working in JLM (every 60 seconds):

### Request
* action = heartbeat
* username = username

### Answer
* Boolean (false on unexplained error on server side only)

## The user exited JLM:

### Request
* action = leave
* username = username

### Answer
* Boolean (false on unexplained error on server side only)

## The user changed of exercise:

### Request
* action = switch
* username = username
* course = course id
* exoname = exo name
* exolang = exo language

### Answer
* Boolean (false on unexplained error on server side only)

# CourseServlet (/course)

## Get the list of all existing courses:

### Request
* action = allids

### Answer
* Array String = ids

# AlertServlet (/alert)

Issued when the student clics on the "request help from the teacher" button. Not sure of how to deal with this one. This can either be pushed onto the teacher console from the server, or the teacher can pull the list of students requesting for help every X seconds. The second solution is certainly easier to implement, and it may be that the first one is impossible to implement using only free instances of google app engine.

### Request / Answer : TODO

# TeacherServlet (/teacher)

## Create a new course:

### Request
* action = new
* course = course id
* password = course password (for the students)
* teacher_password = course teacher password (to administrate courses)

### Answer
* true/false

## Download updated courses data:

This is how the teacher requests for information to the server to detect the students needing some attention. This selection involves some intelligence on the filtering that can be done either on the server ("tell me who I should see now"), or on the teacher's console ("gime all the data and let me determine who needs me"). The second one induces some extra communication load, while the first one is more binded to Google App Engine since we need to execute some code on the server.

A good compromise would be an intermediate solution where redundant or less relevant information is removed (such as the source code given by the students). But trying to replace the teacher expertise with a prototypical expert system seems dangerous.

### Request
* action = refresh

### Answer
* Array 1 String = 
* Array 2 String = 
* Array 3 String = 
* Array 4 String = 

## Delete a course:

### Request
* action = remove
* course = course id
* password = teacher password

### Answer
* Boolean (false on unexplained error on server side only)
