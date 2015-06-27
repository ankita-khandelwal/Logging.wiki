Here is the git structure I was talking about.. Well sortof.. 

Kind of pulled it from this article
http://nvie.com/posts/a-successful-git-branching-model/

Let us discuss further on this..


![Git Proposed Structure](http://i.imgur.com/F7dnsxF.jpg)

Procedure we followed:

# Tags

A Tag is saved by the build server automatically whenever a nightly (internal release candidate) build succeeds. These tags appears as follows:
* for TAC - TAC-Nightly-11.2.0.xxx where xxx is the build number
* for TL - TL-Nightly-11.2.0.xxx where xxx is the build number

# Branches

The following branches are used in each repo:  
1. master contains only field releases  
2. development contains a mostly stable superset of delivered features  
3. qa contains the stable set of delivered features  

# Developer Task Threads
## How to synchronize branches
1. Pull from the branch to synchronize with into the branch to synchronize from
2. Resolve all conflicts
3. Perform compile and test
4. Test on deployment platform
5. Switch to the branch to synchronize with
6. Merge the branch to synchronize from into the branch to synchronize with
7. Push to repository
8. Never use rebase

## How to implement a story
### Spawn a local branch
If qa has been spawned:
Locally branch from qa
If qa has not been spawned:
Locally branch from development
Do not commit this local branch
[edit]First steps / common changes
If the task requires common code changes / interfaces to other developers
Define all interfaces and common changes, performing minimal necessary implementation to stabilize them
Test the stabilized common code  
1. If qa has been spawned:
* Synchronize local branch with qa
2. If qa has not been spawned:
* Synchronize local branch with development

### Coordinate partial features with other developers
If there is a need to coordinate a feature with other developers  
1. Stabilize your local branch as much as possible  
2. Test the stabilized code  
3. Synchronize local branch with development  
4. When done, revert the merge with development commit to prevent corruption from non-deliverable changes  

### Updating local branch
This should be done regularly at all reasonable break points  
1. If qa has been spawned:
* Merge from qa to local branch
2. If qa has not been spawned:
* Merge from development to local branch
3. Do not merge this back to the originating branch
4. Never use rebase

### Completing a story  
When implementation of the new feature is complete  
1. Stabilize your local branch  
2. Update local branch  
3. Resolve all conflicts  
4. Perform compile and test  
5. Test on deployment platform  
6. If qa has been spawned:  
* Synchronize local branch with qa  
7. If qa has not been spawned:  
* Synchronize local branch with development  
8. If any further commits are merged during synchronization, go to step 3  

## How to fix a bug
1. If qa has been spawned:
* Update qa to local branch
2. If qa has not been spawned:
* Update development to local branch
3. Implement fix
4. Synchronize with the originating branch

## How to commit a non-deliverable change
1. If qa has been spawned:
* Locally branch from development
* Implement changes
* Synchronize with development
* Do not do anything with qa
2. If qa has not been spawned:
* Stop, why are you doing this? Go work on something deliverable

# Build Master Task Threads

## How to perform a release
1. If qa has been spawned:
* Confirm all commits are in qa
2. If qa has not been spawned:
* Confirm all commits are in development
* Create / Overwrite qa with development:HEAD locally
3. Confirm compile and unit test of qa locally
4. Push qa to server
5. Run TAC Nightly / TL Nightly on Jenkins
6. If a problem occurs, assign devs to fix, go to step 3
7. Upon success, perform smoke test
8. If a problem occurs, assign devs to fix, go to step 3
9. Upon success, send a release note to Tycoons
* If qa was spawned for this release:
** Note this in the release note
** All future releases this sprint will go to qa, not development