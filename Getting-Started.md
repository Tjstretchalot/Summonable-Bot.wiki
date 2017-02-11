## Setting up the project

This tutorial assumes you are using eclipse, but is intended to be fairly simply to apply to other IDEs. 

1. Create a new project
2. Create a folder called "deps" (for dependencies. The actual name of this folder is not important).
3. Download the latest [jReddit.jar](https://github.com/Tjstretchalot/jReddit/releases) file and place it in the deps/ folder.
4. Download the latest [Summonable-Bot.jar](https://github.com/Tjstretchalot/Summonable-Bot/releases) file and place it in the deps/ folder.
5. Download the latest [apache-log4j-2.x-bin.zip](https://logging.apache.org/log4j/2.x/download.html) file and extract it directly into the deps/ folder. This should mean it's files are in the deps/apache-log4j-2.x-bin/ folder (since the zip file, at the time of writing, contains a folder inside).
6. Download the latest json-simple [json-simple-1.x.x.jar](https://code.google.com/archive/p/json-simple/downloads) file and place it in the deps/ folder
7. Refresh the project (in eclipse, press the project name in the package explorer and press F5 to refresh).
8. Add deps/jReddit.jar, deps/json-simple-1.x.x.jar, deps/Summonable-Bot.jar, deps/apache-log4j-2.x-bin/log4j-api-2.x.jar, and deps/apache-log4j-2.x-bin/log4j-core-2.x.jar to the build path. (In eclipse, follow [this](http://stackoverflow.com/questions/3280353/how-to-import-a-jar-in-eclipse))

