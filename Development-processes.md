Welcome to the socraticqs2 wiki!

###  Git workflow we use:

* Right now we use pull requests to add new features 
* We use Github workflow to do code review of PR
* Every PR correspond to one feature
* History in branch is preserved, when possible, i.e. no squashing
* Commit messages are clean and concise, for example, [AngularJS Git Commit Message Conventions](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit) 

### Pull requests

When open new PR:

* Add clear description
* Assign reviewers
* Add documentation about the PR: description, purpose, how it works. In future we will add docs to docs branch.

Sometimes, next PR is based on previous, may be due to refactoring nature of work.
In this case put in PR description:
* PR it relies on 
* Branch name it relies on


### Code quality

We use [Open edX](https://github.com/edx/edx-platform) [Python](https://github.com/edx/edx-platform/wiki/Python-Guidelines) and [Javascript](https://github.com/edx/edx-platform/wiki/Javascript-Guidelines) code style guidelines to unify the code.

###Q&A

If we see code improvements, while working on another feature, how should we proceed with fixing them in terms of commits?
* Yes, do it, but put in the different commits
* Before push to the remote, rebase these new commits to another branch! That will make possible to do code review even before PR open

### Tracking

* Scrum board for sprints
* Kanban board for Product Owner requests.