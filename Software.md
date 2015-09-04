**[Git](https://git-scm.com/)** - You need this. Any OS is supported (pretty much)

**[Gist](https://gist.github.com/)** - Github's own pastebin, turns snippets into mini-repos

#### IDEs
* [Eclipse](https://eclipse.org/) (Roberto's choice, perfectly good, on the lab computers)
* [IDEA](https://www.jetbrains.com/idea/) (My personal choice)
* [Netbeans](https://netbeans.org/) (On other lab computers on campus, also perfectly good)

These IDEs either come with git integration out of the box or have a plugin (that's preinstalled in the case of Eclipse on the lab computers) to add it. This integration is usually pretty good, just be sure to read all the popups carefully instead of clicking "Yes!" on all of them immediately.

#### Text Editors
(My favorites) (If you're a masochist who doesn't want to use an IDE)
* [Sublime Text](http://www.sublimetext.com/) (My choice)
* [Notepad++](https://notepad-plus-plus.org/)

### Utilities
* **Profiler** [VisualVM Eclipse Plugin](https://visualvm.java.net/eclipse-launcher.html) / [VisualVM IDEA Plugin](https://plugins.jetbrains.com/plugin/7115?pr=idea) / [Netbeans Feature](https://profiler.netbeans.org/)  
Measures and displays memory, CPU, and disk usage among functions, plus more. Essential for tracking down memory leaks and out-of-control loops.
* **Decompiler** [JD-GUI](http://jd.benow.ca/)  
The java compiler turns human-readable code into java bytecode readable by any appropriately-versioned java virtual machine which converts that bytecode into a machine-specific form on the fly. This means that it's fairly easy to reverse-engineer the human-readable code from java bytecode. Just drag a jar file or class files onto the executable. Do note that the decompiled classes are a close approximation, not the exact code that was compiled.