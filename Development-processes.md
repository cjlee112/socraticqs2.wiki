Welcome to the socraticqs2 wiki!

###  Git workflow we use:

* Right now we use pull requests to add new features 
* We use Github workflow to do code review of PR
* Every PR correspond to one feature
* History in branch is preserved, when possible, i.e. no squashing
* Commit messages are clean and concise, for example, [AngularJS Git Commit Message Conventions](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit) 

### Pull requests

When open new PR:

* PR can only be opened against the ticket in Trello
** feature branch should have clear name based on ticket in Trello
** If we see code improvements, while working on another feature
*** New ticket is added to Trello
*** Fixes should go into separate commits
*** Before push to the remote, rebase these new commits to another branch! That will make possible to do code review even before PR open
* Add clear description
* Assign reviewers
* Add documentation related to the PR to our docs.

Sometimes, next PR is based on previous, may be due to refactoring nature of work.
In this case put in PR description:
* PR it relies on 
* Branch name it relies on


### Code quality

We use [Open edX](https://github.com/edx/edx-platform) [Python](https://github.com/edx/edx-platform/wiki/Python-Guidelines) and [Javascript](https://github.com/edx/edx-platform/wiki/Javascript-Guidelines) code style guidelines to unify the code.

###Q&A


### Tracking

* Scrum board for sprints
* Kanban board for Product Owner requests.

### Tasks workflow

* Our Trello board has the following columns: Ideas | Ready for Development | In progress | Ready for Review | Ready for PR | Week <N> Done
* Every task should be created in Ideas column 
* Task can be moved to Ready for Development if:
  - AC is created and confirmed with customer and developer. AC should include:
    - for UI tickets there need to be some schema of the layout of UI
    - clear and concise description of business task
    - description of negative and edge cases
    - steps for demo (given when then)


* Task can be moved to In-Progress only if:
    - Agree on base branch
    - Feature branch created with clear feature name

* Task can be moved to On-Review only if:
    - Feature branch are updated with the latest base branch
    - Tests for task are created
    - All tests are passed on task branch
    - code is documented with regards to Django standard
    - if something goes against django best practices then rationale is added for this
    - New code passed `pep8` and `pylint` tests
    - Branch must be pushed to origin developer github repo via `git push origin feature_name:feature_name`
    - PR is created to origin:base_branch

* Task can be moved to PR only if:
    - Internal reviewer code review comments are resolved
    - Internal PR is closed as review passed
    - PR to upstream:base_branch is created


* DOD should be approved by product owner (PO) and team should understand it correct
* DOD can include: writing code, coding comments, unit testing, integration testing, release notes, design documents, documentation, deploy to stage, deploy to production, opening a pull request, etc.
* Example:
    - Unit tests written and green (in CI)
    - Source code committed on server
    - Jenkins built version and all tests green
    - Code review completed (or pair-programmed)
    - How-to-Demo verified before presentation to Product Owner
    - Ok from Product Owner
    - Deployed to system test environment and passed system tests 
    - Any build/deployment/configuration changes implemented/documented/communicated 
    - Relevant documentation/diagrams produced and/or updated 