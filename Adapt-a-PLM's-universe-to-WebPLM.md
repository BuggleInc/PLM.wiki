# The adapting workflow

To fully adapt a PLM's universe to the new web UI, we need to follow several steps:

## The world's representation

The first one is to implement the new world's representation.
In order to represent a world, we implemented the following workflow:

- The server convert and send the world's data to the client
- The client initialized its local model according to the received data
- The client draw the world representation from its local model

### Convert the world's model into a unified format

The first step is to add conversion methods to transmit the world's data to the client.
The unified format we have chosen is [JSON](http://www.json.org/).
**Remember that the client only need to draw the world, so don't put everything into the JSON result but only what is needed**

- In https://github.com/BuggleInc/webPLM/tree/master/app/json/world, add _\<universe\>WorldToJson_
  - This object will implement methods to 
  - You may want to look at [Playframework's documentation about JSON](https://www.playframework.com/documentation/2.4.x/ScalaJson) to learn how to generate **JsonObject**.

### Implement the simplified model

### Implement the drawing method

## The world's evolution

The second step is to implement 

### Generate operations server-side

### Handle operations client-side