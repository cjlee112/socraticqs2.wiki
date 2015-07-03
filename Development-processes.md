Welcome to the socraticqs2 wiki!

###  Git workflow we use:

* Every PR correspond to one feature
* History is preserved, when possible, i.e. no squashing
* Commit messages are clean and concise, for example, [AngularJS Git Commit Message Conventions](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit) 

Sometimes, every next PR is based on previous, due to refactoring nature of work we do have right now.
In this case put in PR description:
* PR it relies on 
* Branch name it relies on

Q&A

If we see code improvements, while working on another feature, how should we proceed with fixing them in terms of commits?
* Yes, do it, but put in the different commits
* Before push to the remote, rebase these new commits to another branch! That will make possible to do code review even before PR open

