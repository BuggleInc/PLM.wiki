# The adapting workflow

To fully adapt a PLM's universe to the new web UI, we need to follow several steps:

## The world's representation

The first one is to implement the new world's representation.
In order to represent a world, we implemented the following workflow:

- The server convert and send the world's data to the client
- The client initializes its local model according to the received data
- The client draws the world representation from its local model

### Convert the world's model into a unified format

The first step is to add conversion methods to transmit the world's data to the client.
The unified format we have chosen is [JSON](http://www.json.org/).
**Remember that the client only need to draw the world, so don't put everything into the JSON result but only what is needed**

- In https://github.com/BuggleInc/webPLM/tree/master/app/json/world, add _\<universe\>WorldToJson_
  - This object will implement methods to generate a **JsonObject** representing the world's state
  - You may want to look at [Playframework's documentation about JSON](https://www.playframework.com/documentation/2.4.x/ScalaJson) to learn how to generate a **JsonObject**
- According to the universe, the entity may also contains needed data.
  - In this case, we also need to add in https://github.com/BuggleInc/webPLM/tree/master/app/json/entity the _\<universeEntity\>ToJson_ object
  - As before, this object will implement methods to generate a **JsonObject** representing the entity
- In https://github.com/BuggleInc/webPLM/blob/master/app/json/world/WorldToJson.scala#L32-L59, add the case corresponding to the new supported universe

### Implement the simplified model

We now need to implement the simplified client's model of the world:

- In https://github.com/BuggleInc/webPLM/tree/master/public/app/models/universe, create the _\<universe\>_ directory
- Add _\<universe\>world.factory.js_ into this directory
  - This file will contain the world's simplified model
  - The model's constructor will use the received json as parameter
  - The methods _getEntity()_, _clone()_ and _setState()_ are needed for now
  - You can copy [TurtleWorld.setState()](https://github.com/BuggleInc/webPLM/blob/master/public/app/models/universe/turtle/turtleworld.factory.js#L65-L85) to implement the later

### Implement the drawing method

- In the universe's directory, add _\<universe\>worldview.factory.js_
  - This service has to provide the method _draw()_
  - To implement _draw()_, you can use:
    - [Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
    - The DOM using HTML elements and CSS

### Add the new universe to supported universes

#### Regenerate the PLM's jar file

We may need to add the lesson which use this new universe.
In this case, we need to: 

* Add the lesson to the list of enabled lessons
    * Just put its name into the [list](https://github.com/BuggleInc/PLM/blob/master/src/plm/core/model/Game.java#L112-L117)
* Update the PLM's jar used by webPLM
    * How to do is described in [[Setting up developer environment#modifying-the-webplm]]

#### Add new script files to the HTML

We need to reference in the HTML to make the new data models available.
Just add the scripts to [index.scala.html](https://github.com/BuggleInc/webPLM/blob/master/app/views/index.scala.html#L193).

#### Handle the new type of world in ExerciseController

First, inject the new models in the controller by adding them to the directive `$inject` [(exercise.controller.js#L8-L24)](https://github.com/BuggleInc/webPLM/blob/master/public/app/exercise/exercise.controller.js#L8-L24) and to the constructor [(exercise.controller.js#L26-L39)](https://github.com/BuggleInc/webPLM/blob/master/public/app/exercise/exercise.controller.js#L26-L39). Be sure to respect **the same order in both** otherwise some nasty bugs are bound to appear!

All we need to do now is to edit https://github.com/BuggleInc/webPLM/blob/master/public/app/exercise/exercise.controller.js#L239-L259 to add the new universe's case.
You need to set:
- _exercise.tabs_, the tabs which will allow the user to switch from the working world to the objective one
  - _name_ is the label of the tab
  - _worldKind_ is the kind of world which will be displayed. Two values are available:
    - _current_, the user's working copy
    - _answer_, the objective world
  - _tabNumber_, the tab's index
  - __, the function _draw()_ used to represent this world
- _exercise.drawFnct_, the initial function _draw()_ to use
- _exercise.animationPlayerNeeded_, if the component allowing to switch between state should be shown or not
- _world_, thedrawFnct world's model

And finally we need to initialize the drawing service used with _draw()_:
- _initCanvas(drawFnct);_
- _initDrawWithDOM(drawFnct);_

## The world's evolution

Before going into full details, here is the workflow of the world's evolution:

- When the user submits its code, a new entity is created and run
- Each time the world or the entity are modified by the user's code, a corresponding operation is created
  - For example, [MoveBuggleOperation](https://github.com/BuggleInc/PLM/blob/master/src/plm/universe/bugglequest/MoveBuggleOperation.java) when a buggle moves, [ChangeCellColor](https://github.com/BuggleInc/PLM/blob/master/src/plm/universe/bugglequest/ChangeCellColor.java) when a buggle paints a cell.
- These new operations are send to the browser after each _stepUI()_.
- The client identifies the operations according to their type and generates corresponding objects.
- These objects own 2 main methods:
  - _apply()_, which updates the world or the entity model according to the action
  - _reverse()_, which allows to reset the world or the entity to their previous state

### Generate operations server-side

As stated previously, the operations are generated by PLM's entities:

- Start by creating a new abstract class *\<entity's name\>Operation* extending [Operation](https://github.com/BuggleInc/PLM/blob/master/src/plm/universe/Operation.java)
- Browse the entity's file to identify which methods update the world or the entity and have to be displayed to the user
- For each case, create a new operation class corresponding to the action
  - Set carefully the operation's name since it will be used to identify the operation's type client-side!
  - Don't forget to pass enough data to the operation's constructor to be able to _apply_ the operation, but also to _reverse_ it.
- Use [addOperation(Operation operation)](https://github.com/BuggleInc/PLM/blob/master/src/plm/universe/Entity.java#L162-L164) to record using your operations the world's evolution.
  - Make sure _stepUI()_ is called afterward otherwise the operations won't be sent.

Now, we need to send the new operations to the client.

### Send operations to the client

To send the new operations, we need to update webPLM:

- In the folder _/app/json/operation_, add a new file *\<entity's name\>OperationToJson*. This file, like [BuggleOperationToJson](https://github.com/BuggleInc/webPLM/blob/master/app/json/operation/BuggleOperationToJson.scala), will provide methods to format the new operations into JSON.
- In [OperationToJson](https://github.com/BuggleInc/webPLM/blob/master/app/json/operation/OperationToJson.scala), add to the pattern matching a new case to handle this new kind of operations.

### Handle operations client-side

- In the folder _/public/app/models/universe/\<your universe>_, add a new directory _operations_
- In this folder, add Javascript models corresponding to operations
  - The constructor's parameter will be an object resulting of the received JSON.
  - Both methods _apply()_ and _reverse()_ take as parameter the world's model.
  - Make sure that the methods _apply()_ and _reverse()_ cancel each other out!
- In the world's model, update _generateOperation(operation)_ to generate the correct operation according to the received one's type.