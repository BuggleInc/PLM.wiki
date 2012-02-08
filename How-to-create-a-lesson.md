1. Create a new package in _lessons_  
2. Create a Main class extending _Lesson_ and a MyExercise class extending ExerciseTemplated. 

```
public class MyExercise extends ExerciseTemplated {

	public MyExercise(Lesson lesson) {  
		super(lesson);
	}  
}
```
```
public class Main extends Lesson {

	@Override
	protected void loadExercises() {
		addExercise(new MyExercise(this));
	}

}
```

3. Edit a HTML description for your lesson : myLesson.html

4. Edit the lessons.chooser.LessonChooser.html to add your lesson and a link to it.  
```
<li> <a href="lesson://lessons.myPackage"> Name your lesson </a> Description of whatever your lesson is supposed to teach </li> 
```
