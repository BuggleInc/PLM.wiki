You can create a brand new lesson in a few steps:

1. Create a new package in _lessons_. The following uses _mylesson_ as
   lesson name, but you should be more original if possible. Then, add
   a _Main_ class in the package _mylesson_:

```
public class Main extends Lesson {

	@Override
	protected void loadExercises() {
	   /* the list of exercises will come here when defined */
	}

}
```

2. Describe your lesson in the file _lessons/mylesson/Main.html_. This should
   be done in english if you want to get it merged back into the JLM
   project, but there is no obligation to merge it. You are perfectly
   free to develop lessons for your own usage if you don't feel like
   contributing back to the project, in which cas you are naturally
   free to use the language of your choice.
   
3. List your Main.html file in the _po4a.conf_ configuration file so
   that it becomes translatable, and use po4a to translate it to other
   languages (see also [[PLM-Hacker-documentation]]).

4. You now have an empty lesson. You probably want to populate your
   lesson by [[Adding a new exercise]].

5. Afterward, you may want to [ship your lesson](Shipping a modified
   lesson) to the pupils.