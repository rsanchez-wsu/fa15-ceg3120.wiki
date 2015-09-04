**[Git](https://git-scm.com/)** - Any OS is supported (pretty much)

**IDEs**
* [Eclipse](https://eclipse.org/) (Roberto's choice, perfectly good, on the lab computers)
* [IDEA](https://www.jetbrains.com/idea/) (My personal choice)
* [Netbeans](https://netbeans.org/) (On other lab computers on campus, also perfectly good)

**Text Editors** (My favorites) (If you're a masochist who doesn't want to use an IDE)
* [Sublime Text](http://www.sublimetext.com/) (My choice)
* [Notepad++](https://notepad-plus-plus.org/)

**.gitignore**
VERY IMPORTANT! The file in the root of a repository that tells git "Please do not commit 12 gigs of extraneous data I made while testing" and other similar things. [Example](https://github.com/Shukaro/Artifice/blob/master/.gitignore), [Docs](http://git-scm.com/docs/gitignore)

**build.xml**
Ant's instruction file, Jenkins (or another build service) looks here to figure out what it needs to do when building with ant. You probably won't need to edit this (for this class.) [Example](https://github.com/Shukaro/Artifice/blob/556d7997767d238ac9c94162870ef6bdb1f420b8/build.xml)

**Writing Things On Github That Look Fancy** [Read Me 1](https://help.github.com/articles/markdown-basics/), [Read Me 2](https://help.github.com/articles/writing-on-github/)

**Important Git Commands** [Docs](https://git-scm.com/documentation)
* `git clone https://github.com/rsanchez-wsu/fa15-ceg3120.git` Clone a repo onto your machine.
* `git add MyFile.txt` Tells git to begin tracking a file. If a file is not tracked it WILL NOT be committed.
* `git branch MyBranch` Creates a new branch for the repo, branched from whichever commit your local repo is on.
* `git checkout MyBranch` Changes your local repo to another branch. The default branch is master.
* `git push origin MyBranch` Pushes any commits you have made locally to MyBranch to origin (the default target repo for pushes)