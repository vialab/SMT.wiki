This is a guide to getting started with SMT, it covers the concepts and use of the basic operations.

### TouchClient
The TouchClient is the core of SMT, and controls adding and removing of Zones, and runs the different back-ends for Multi-Touch support.

TouchClient.init(...) will start SMT, and should be placed in your sketch's setup(), you can also specify the input source to get Touch events from, in this case the mouse.

`void setup(){ TouchClient.init(this,TouchSource.MOUSE);}`

If you just want input, you can implement the methods touchUp(Touch), touchDown(Touch), and touchMoved(Touch) to get these events, or you can use the variety of methods in TouchClient to get the current state.

### Zone
The Zone is the main Object used in SMT, each one controlling having methods for drawing it and interacting with it. If you want to build something modular and/or with movable components, you should use SMT's Zones.

Zones are essentially an embedded sketch, where draw(), touchUp(), etc have localized equivalents that are based on the name you give a Zone.

Say we create a Zone with the following attributes: name = "TestName314", x=0, y=0 , w=100, h=100
`new Zone("TestName314", 0, 0, 100, 100);`

We can now implement a method in our sketch called drawTestName314(){} which will be called by SMT to draw the contents of the Zone, there are similar methods for touch, touchUp, touchMoved, touchDown prefixes.

Another Feature of Zones is that they can be constructed into trees, TouchClient.add(Zone) will create a top-level tree node, and Zone.add(Zone) will put one Zone as a child of the other. {TouchClient,Zone}.remove(Zone) does the unlinking of these trees.