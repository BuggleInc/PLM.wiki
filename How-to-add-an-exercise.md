An exercise is part of a lesson. In this case, we're assuming the lesson already exists and we only want to add an exercise (a tab) to it.  
If you want to create a whole new lesson, see [[How to create a lesson]]

1. Find the package you want to add to. It will be something like _lesson.nameOfTheLesson_. For the sake of explaining, let's take _lesson.maze_.  

2. Check out the Main class from the package you chose. 
* You'll find it extends the abstract class Lesson. (more on that in [[How to create a lesson]])
* Notice how to add an exercise :  
```
      protected void loadExercises() {  
          addExercise(new MyFirstExercise(this));  
          addExercise(new MySecondExercise(this)); 
          addExercise(new MyThirdExercise(this));  
      }
```
3. Now all you need is to create your _Exercise_ class. It needs to extend _ExerciseTemplated_
The lesson you'll have to add in its constructor will be t