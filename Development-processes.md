Welcome to the socraticqs2 wiki!

# Tracking

* Kanban board https://trello.com/b/GcblxRxn/courselets-and-lti

# Tasks workflow

* Our Trello board has the following columns: Ideas | Ready for Development | In progress | Ready for Review | Ready for PR | Week <N> Done
* Every task should be created in **Ideas** column 
 - each task should link to issues on GitHub https://github.com/cjlee112/socraticqs2/issues
* Task can be moved to **Ready for Development** if:
 - Acceptance Criteria is created and confirmed with customer and developer. 
    + AC are specified in GitHub issue
 - AC should include:
    + for UI tickets there need to be some schema of the layout of UI
    + clear and concise description of business task
    + description of negative and edge cases
    + steps for demo (given when then)
    + what type of documentation should be updated
* Task can be moved to **In Progress** only if:
 - Base branch is agreed between reviewer and developer
 - Feature branch created with clear feature name
* Task can be moved to **Ready for Review** only if:
 - Feature branch is updated with the latest base branch
 - Tests for new code are created
 - All tests are passed on feature branch
 - Code is documented with regards to Django standard
 - Documentation is created/updated as per AC
 - If something goes against django best practices then rationale is added for this
 - New code passed `pep8` and `pylint` tests
 - Branch is pushed to origin developer github repo via `git push origin feature_name:feature_name`
 - PR is created to origin:base_branch
* Task can be moved to **Ready for PR** only if:
 - Internal reviewer code review comments are resolved
 - Internal PR is closed as review passed
 - Documentation is reviewed and considered а) clear, b) full and c) usefull
 - PR to upstream:base_branch is created
* Task can be moved to **Week <N> Done** only if:
 - Reviewer code review comments are resolved
 - PR is merged to master

# Git workflow we use:

* Right now we use pull requests to add new features 
* We use Github workflow to do code review of PR
* Every PR corresponds to one feature
* History in branch is preserved, when possible, i.e. no squashing
* Commit messages are clean and concise, for example, [AngularJS Git Commit Message Conventions](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit) 

# Pull requests

* PR can only be opened against the ticket in Trello
 - feature branch should have clear name based on ticket in Trello
 - If we see code improvements, while working on another feature
    + New ticket is added to Trello
    + Fixes should go into separate commits
    + Before push to the remote, rebase these new commits to another branch! That will make possible to do code review even before PR open
* Add clear description
* Assign reviewers
* Add documentation related to the PR to our docs.

Sometimes, next PR is based on previous, may be due to refactoring nature of work.
In this case put in PR description:
* PR it relies on 
* Branch name it relies on


# Code quality

We use [Open edX](https://github.com/edx/edx-platform) [Python](https://github.com/edx/edx-platform/wiki/Python-Guidelines) and [Javascript](https://github.com/edx/edx-platform/wiki/Javascript-Guidelines) code style guidelines to unify the code.

#Q&A

