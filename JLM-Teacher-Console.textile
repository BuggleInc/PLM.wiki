## Objectives
The goal of this project is to give teachers the tools:
* to spot students having difficulties completing the JLM exercises, 
* to prepare a batch of exercises to be done during a class,
* to review the class results, allowing to visualize which exercises were the most difficult for students, and analyze other relevant statistics.

At best, the teacher would be able to monitor a map of his classroom, pointing out the students blocked with the JLM.

## Roadmap

0. Get a grip on Google App Engine, which will be used as the server side of our application, and look into the current JLM features to report students progress.
1. Our first step will be to store a log of the progress locally, on the student machine. We have to explore how we are going to handle the student-classroom (session?) link.
2. Then, we'll send the data to Google App Engine, store them and see how we can present this data to the teacher.
* Implement a way for the student to request help from the teacher (help button).
* Look and save indicators to identify a student being blocked.