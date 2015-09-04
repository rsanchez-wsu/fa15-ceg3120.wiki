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

#### .gitignore
VERY IMPORTANT! The file in the root of a repository that tells git "Please do not commit 12 gigs of extraneous data I made while testing" and other similar things. [Example](https://github.com/Shukaro/Artifice/blob/master/.gitignore), [Docs](http://git-scm.com/docs/gitignore)

#### build.xml
Ant's instruction file, Jenkins (or another build service) looks here to figure out what it needs to do when building with ant. You probably won't need to edit this (for this class.) [Example](https://github.com/Shukaro/Artifice/blob/556d7997767d238ac9c94162870ef6bdb1f420b8/build.xml)

**Writing Things On Github That Look Fancy** [Read Me 1](https://help.github.com/articles/markdown-basics/), [Read Me 2](https://help.github.com/articles/writing-on-github/)

**Important Git Commands** [Docs](https://git-scm.com/documentation), [Picture Guide](http://rogerdudler.github.io/git-guide/)
* `git clone https://github.com/rsanchez-wsu/fa15-ceg3120.git` Clone a repo onto your machine.
* `git add MyFile.txt` Tells git to begin tracking a file. If a file is not tracked it WILL NOT be committed.
* `git branch MyBranch` Creates a new branch for the repo, branched from whichever commit your local repo is on.
* `git checkout MyBranch` Changes your local repo to another branch. The default branch is master.
* `git push origin MyBranch` Pushes any commits you have made locally to MyBranch to origin (the default target repo for pushes)
* `git config` Sets certain variables. I suggest running `git config --global user.name "My Name"` and `git config --global user.email johndoe@example.com`

Put these commands into git bash (comes with git) instead of the normal command line, if you want to ensure that they work.

## Merging - READ ME I AM VERY IMPORTANT

When you are developing on a seperate branch from master you will eventually need to merge your work back into master. The easiest way to do this is:
* `git checkout master`
* `git pull origin master`
* `git merge MyBranch`
* `git push origin master`

If you have made changes to files that conflict with changes made by others between when you split off the branch and when you're trying to merge, git will prompt you for decisions regarding how to resolve those conflicts. Think very carefully and talk to other people about how you proceed. If you are developing ON master and are simply behind such that you need to merge, the easiest way to accomplish this is:
* `git merge origin/master`
* `git push origin master`

Bad merges and other commands can and do cause huge headaches for everyone involved. So be careful, 'kay? [A Cautionary Tale](http://www.infoq.com/news/2013/11/use-the-force)