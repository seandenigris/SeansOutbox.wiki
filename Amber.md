Here are some of the pain points I discovered while creating a simple app which exercised some of Amber's core features, like interfacing with a JS library...

## Coding
* [Create JS Object in Smalltalk](http://forum.world.st/Create-JS-Object-in-Smalltalk-tt4769429.html) - interesting discussion of edge cases communicating between St and JS
* [Accessing `this`](https://github.com/amber-smalltalk/amber/wiki/Accessing-this-recipe)
* [Storing St objects in JS](http://forum.world.st/Storing-Smalltalk-References-in-JS-tt4768186.html) - hint... use jQuery's data()!

### Infrastructure
* [Depend on External Projects](http://stackoverflow.com/questions/27374889/how-to-add-a-non-amber-library-with-bower-for-example-processing-js) - create libname.amd.json in top project folder; use existing (e.g. Helios has one for jQuery)

### Possibly Obsolete
* http://forum.world.st/jsTree-jQuery-Plugin-tt4766937.html
* http://forum.world.st/Deployment-tt4769977.html