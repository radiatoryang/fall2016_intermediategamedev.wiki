### RESOURCES:
- this [Unity Cheat Sheet](http://radiatoryang.github.io/unity-cheat-sheet/) talks about the 3 most common things you'll be doing in Unity C# code
- [Unity's free tutorials are actually not bad](https://unity3d.com/learn/tutorials) if you have no dev experience
- [Catlike Coding](http://catlikecoding.com/unity/tutorials/) is probably the best free Unity tutorial site ever, and especially recommended for people with prior dev experience

### HOW TO EXPORT WEBGL, UPLOAD YOUR GAME TO ITCH.IO, AND TURN IN PROJECTS
0. install Unity, MAKE SURE YOU CHECKBOXED "WebGL Build Support" IN THE INSTALLER! [it looks like this image](https://static1.squarespace.com/static/54a80d12e4b03ccd2a07ba13/t/56ae9001be7b96d398624585/1454280730161/?format=750w)
1. in Unity, switch to WebGL build target, and click "Build" (if WebGL is not enabled, re-install Unity and make sure to also install the WebGL module during installation)
2. in Windows Explorer or OSX Finder, ZIP the entire folder that Unity produces..... on Windows, right-click on folder and select "Send To >> Compressed Folder"... on Mac OSX, right-click on folder and select "Compress Items"
3. on itch.io, create a new game; select "HTML" format; upload the ZIP file; change dimensions to 1000 x 800; click "Save" at bottom;
4. on itch.io, click "view page" or browse to your game's actual page; verify it works
5. ... then copy the "Secret Link" URL at the top and paste it into the wiki for homework (or, set your game to "Public")