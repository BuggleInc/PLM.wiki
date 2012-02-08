1. Create a new package in _lessons_  
2. Create a Main class extending _Lesson_ and a MyExercise class extending ExerciseTemplated. 


package lessons.oop;

import jlm.core.model.lesson.ExerciseTemplated;
import jlm.core.model.lesson.Lesson;
```
public class MiniBuggle extends ExerciseTemplated {

	public MiniBuggle(Lesson lesson) {  
		super(lesson);
	}  
}
```
