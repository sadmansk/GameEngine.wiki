###Introduction
Welcome to the GameEngine wiki! I plan to document the engine architecture and discuss the implementation decisions here. I aim to learn and understand more about the game engine architecture through this project. Initially, I wanted to write my own game from scratch, but I ended up scratching my head when trying to design the game itself. So I realized why not make a game engine first that I will have complete control on the development road-map as well as provide me with a modular interface for future games. As a result, this small project was born.

###Design Decisions
Designing comes first and foremost, and in my opinion one of the most important things during development. A badly thought out design will be harder to debug, perform slower, and hard to work on. It also limits future development in case of expansion of the program. I will post a UML diagram very soon addressing the general road-map of the engine. But for starters, we have the main program, which starts an instance of the core engine class. The core engine acts as the main hub between all the features and classes in the project. It contains a window object, to show things on the screen, and a game object to handle input, execute logic, run the game loop, etc. As the project goes, I hope to add handles for the 3d graphics rendering pipeline as well as physics libraries.

###Class Contents

####Core Components
* [CoreEngine](https://github.com/sadmansk/GameEngine/wiki/Core-Engine-Class)
* [Window](https://github.com/sadmansk/GameEngine/wiki/Window-Class)
* [Game](https://github.com/sadmansk/GameEngine/wiki/Game-Class)
* [Input](https://github.com/sadmansk/GameEngine/wiki/Input-Class)
* [Time](https://github.com/sadmansk/GameEngine/wiki/Time-Class)

####Rendering
* [Mesh](https://github.com/sadmansk/GameEngine/wiki/Mesh-Class)
* [Shader](https://github.com/sadmansk/GameEngine/wiki/Shader-Class)
* [Transform](https://github.com/sadmansk/GameEngine/wiki/Transform-Class)
* [Camera](https://github.com/sadmansk/GameEngine/wiki/Camera-Class)
* [Texture](https://github.com/sadmansk/GameEngine/wiki/Texture-Class)

####~~Lighting~~

####~~Physics~~

####~~Scripting~~

*(strike-through means that the feature is planned, but not implemented)*

###Contributing
Currently, I'm not accepting any contributions to the code base, since it's still in very early development phase. However, if you still want to help out and assuming you have a good understanding of the code base, you can help me add documentation to this wiki. Here are some [guidelines](https://github.com/sadmansk/GameEngine/wiki/Contributing-to-the-Wiki) to keep in mind for contributing.

###Library and References
I will provide links to the different tools that I used or plan to use here in case anyone wants start their own game engine project:  
<strong>IDE: </strong>[Visual Studio 2013](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)  
<strong>Libraries: </strong>[GL Mathematics](http://sourceforge.net/projects/ogl-math/), [GLEW](http://glew.sourceforge.net/), [Simple Directmedia Library](https://www.libsdl.org/download-2.0.php).  
<strong>Languages: </strong>C, C++, GLSL.