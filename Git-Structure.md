Here is the git structure I was talking about.. Well sortof.. 

Kind of pulled it from this article
http://nvie.com/posts/a-successful-git-branching-model/

Let us discuss further on this..


![Git Proposed Structure](http://i.imgur.com/F7dnsxF.jpg)

Procedure we followed:

Tags

A Tag is saved by the build server automatically whenever a nightly (internal release candidate) build succeeds. These tags appears as follows:
for TAC - TAC-Nightly-11.2.0.xxx where xxx is the build number
for TL - TL-Nightly-11.2.0.xxx where xxx is the build number
[edit]Branches

The following branches are used in each repo
master contains only field releases
development contains a mostly stable superset of delivered features
qa contains the stable set of delivered features
[edit]Developer Task Threads

[edit]How to synchronize branches
Pull from the branch to synchronize with into the branch to synchronize from
Resolve all conflicts
Perform compile and test
Test on deployment platform
Switch to the branch to synchronize with
Merge the branch to synchronize from into the branch to synchronize with
Push to repository
Never use rebase
[edit]How to implement a story
[edit]Spawn a local branch
If qa has been spawned:
Locally branch from qa
If qa has not been spawned:
Locally branch from development
Do not commit this local branch
[edit]First steps / common changes
If the task requires common code changes / interfaces to other developers
Define all interfaces and common changes, performing minimal necessary implementation to stabilize them
Test the stabilized common code
If qa has been spawned:
Synchronize local branch with qa
If qa has not been spawned:
Synchronize local branch with development
[edit]Coordinate partial features with other developers
If there is a need to coordinate a feature with other developers
Stabilize your local branch as much as possible
Test the stabilized code
Synchronize local branch with development
When done, revert the merge with development commit to prevent corruption from non-deliverable changes
[edit]Updating local branch
This should be done regularly at all reasonable break points
If qa has been spawned:
Merge from qa to local branch
If qa has not been spawned:
Merge from development to local branch
Do not merge this back to the originating branch
Never use rebase
[edit]Completing a story
When implementation of the new feature is complete
Stabilize your local branch
Update local branch
Resolve all conflicts
Perform compile and test
Test on deployment platform
If qa has been spawned:
Synchronize local branch with qa
If qa has not been spawned:
Synchronize local branch with development
If any further commits are merged during synchronization, go to step 3
[edit]How to fix a bug
If qa has been spawned:
Update qa to local branch
If qa has not been spawned:
Update development to local branch
Implement fix
Synchronize with the originating branch
[edit]How to commit a non-deliverable change
If qa has been spawned:
Locally branch from development
Implement changes
Synchronize with development
Do not do anything with qa
If qa has not been spawned:
Stop, why are you doing this? Go work on something deliverable
[edit]Build Master Task Threads

[edit]How to perform a release
If qa has been spawned:
Confirm all commits are in qa
If qa has not been spawned:
Confirm all commits are in development
Create / Overwrite qa with development:HEAD locally
Confirm compile and unit test of qa locally
Push qa to server
Run TAC Nightly / TL Nightly on Jenkins
If a problem occurs, assign devs to fix, go to step 3
Upon success, perform smoke test
If a problem occurs, assign devs to fix, go to step 3
Upon success, send a release note to Tycoons
If qa was spawned for this release:
Note this in the release note
All future releases this sprint will go to qa, not development