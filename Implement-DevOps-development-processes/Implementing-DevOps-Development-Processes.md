# Design a version control strategy

**Best Practices for Version Control Users**

* Make small changes. In other words, commit early and commit often. Of course, be careful not to commit any unfinished work that could break the build.
* Don’t commit personal files. These could include application settings or SSH keys. Often these are committed accidently but cause problems later down the line when other team members are working on the same code.
* Update often and right before pushing to avoid merge conflicts.
* Verify your code change before pushing it to a repository; ensure it compiles and tests are passing.
* Pay close attention to commit messages as these will tell you why a change was made. Consider commit messages as a mini form of documentation for the change.
* Link code changes to work items. This will concretely link what was created to to why it was created or changed by providing traceability across requirements and code changes.
* No matter your background or preferences, be a team player and follow agreed conventions and workflows. Consistency is important and helps ensure quality making it easier for team members to pick up where you left off, to review your code, to debug, etc.

## Recommend branching models
### Feature Branche Workflow
The Feature Branch Workflow assumes a central repository, and master represents the official project history. Instead of committing directly on their local master branch, developers create a new branch every time they start work on a new feature. Feature branches should have descriptive names, like new-banner-images or bug-91. The idea is to give a clear, highly-focused purpose to each branch. Git makes no technical distinction between the master branch and feature branches, so developers can edit, stage, and commit changes to a feature branch.

### GitFlow Branch Workflow

The overall flow of Gitflow is:

* A develop branch is created from master
* A release branch is created from develop
* Feature branches are created from develop
* When a feature is complete it is merged into the develop branch
* When the release branch is done it is merged into develop and master
* If an issue in master is detected a hotfix branch is created from master
* Once the hotfix is complete it is merged to both develop and master

### Forking Branch Workflow
The main advantage of the Forking Workflow is that contributions can be integrated without the need for everybody to push to a single central repository. Developers push to their own server-side repositories, and only the project maintainer can push to the official repository. This allows the maintainer to accept commits from any developer without giving them write access to the official codebase.

[Forking Branch Workflow](https://openedx.microsoft.com/courses/course-v1:Microsoft+AZ-400.1+2019_T1/courseware/39a2ab81-4dd1-84a4-8f83-86a0bf3ee1ff/cee9ab20-780b-bc61-0e1c-2cdef1c00874/2?activate_block_id=block-v1%3AMicrosoft%2BAZ-400.1%2B2019_T1%2Btype%40vertical%2Bblock%40599b135d-9389-311e-1d2b-2df97113a054)

[Implementing the Fork Workflow](https://openedx.microsoft.com/courses/course-v1:Microsoft+AZ-400.1+2019_T1/courseware/39a2ab81-4dd1-84a4-8f83-86a0bf3ee1ff/34fab84a-11c7-c8d0-ff62-14d9581024e9/2?activate_block_id=block-v1%3AMicrosoft%2BAZ-400.1%2B2019_T1%2Btype%40vertical%2Bblock%401422ef8a-9839-f1db-661c-cb33f5bb5e30)

## Recommend version control systems
1. Centralized Version Control

![Centralized Version Control](../assets/centralized-vcs.png)

Some of the most common centralized version control systems you may have heard of or used are TFVC, CVS, Subversion (or SVN) and Perforce.

2. Distributed Version Control

![Distributed Version Control](../assets/distributed-vcs.png)

**Advantages Over Centralized Version Control**

The act of cloning an entire repository gives distributed version control tools several advantages over centralized systems:

* Performing actions other than pushing and pulling changesets is extremely fast because the tool only needs to access the hard drive, not a remote server.
* Committing new changesets can be done locally without anyone else seeing them. Once you have a group of changesets ready, you can push all of them at once.
* Everything but pushing and pulling can be done without an internet connection. So you can work on a plane, and you won’t be forced to commit several bugfixes as one big changeset.
* Since each programmer has a full copy of the project repository, they can share changes with one or two other people at a time if they want to get some feedback before showing the changes to everyone.

**Disadvantages Compared to Centralized Version Control**

There are almost no disadvantages to using a distributed version control system over a centralized one. Distributed systems do not prevent you from having a single “central” repository, they just provide more options on top of that.

There are only two major inherent disadvantages to using a distributed system:

* If your project contains many large, binary files that cannot be easily compressed, the space needed to store all versions of these files can accumulate quickly.
* If your project has a very long history (50,000 changesets or more), downloading the entire history can take an impractical amount of time and disk space.

## Recommend code flow strategy

### Mono vs Multi Repos
![Mono cs multi](../assets/mono-vs-muli-repo.png)
