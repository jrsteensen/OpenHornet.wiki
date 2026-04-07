# Contributing to the OpenHornet Repository

1. **Fork the OH repo**
    1. Click on the `Fork` button in the top right corner of the project's GitHub page.
        - This creates a fork of the repository under your github account you can modify at will.
2. **Clone the OH repo**
    - The first time, you will need to install the github desktop app, open it and login with your GitHub account info. (If you know how to use CLI GIT, this guide is probably too basic for you.) 
    1. Open the GitHub Desktop App. Click `File` > `Clone Repository`.
    1. Click on the OpenHornet fork under your account, and pick an empty folder for it to clone into. (Caution: its a several gigs of data.)
    1. Click `Clone`. 
        - Now you have a copy of the OpenHornet Project Dev Files on your PC.
3. **Select the base branch**
    1. Click on `Current branch` at the top, select the `develop` branch.
4. **Create a branch**
    1. Click on `Current branch` at the top, click `New Branch`, and create a branch. 
        - Make sure it's descriptive and follows the guidelines below.
5. **Make the change**
    - Navigate to the folder you cloned OH to, then make the change(s) you want to contribute back to OpenHornet.
6. **Commit the change**
    1. After completing your desired change, go back to GitHub desktop app and complete the commit title and descriptions fields. 
        - Title should be brief, description should be verbose. Commit frequently, so you have lots of points to roll back to if something doesn't work out.
7. **Push the change**
    1. Click the button that displays ```Publish branch``` to sync changes to GitHub. 
        - Now you have the same copy of this branch on your computer as well as on GitHub.
8. **Submit a Pull Request**
    - This is where you really document the nitty gritty of what you did and why you did it. A Pull Request notifies the project maintainers that you have some work that they should review and eventually add to the project.
    1. Go to the main page of your fork on GitHub and click on the highlighted PR message with a green button displaying ```Compare & pull request```.
    2. Write a title and in the comments section summarize the work you did. 
        - Use our template that shows when you create a PR. 
        - Be verbose. 
        - Be detailed. 
        - Add pictures describing your change. 
        - Tell us why it changed. 
        - Reference an issue. 
        - Use the checklist in the PR.
    3. Click ```Create pull request``` and leave the box checked that says ```Allow edits from maintainers```.

## Aw crap, I need to fix my PR (Or a reviewer requested changes.)
* That's easy! Just make another commit against the same branch the PR is against and it will apply it to the PR. (Try not to open a new PR unless explicitly instructed to by repository maintainers.)

# Repository Structure
    master
    └── develop
        ├── feature-Ejection-Seat-9.0
        ├── bugfix-obsolete-potentiometer
        ├── docs-system-interconnect
        └── maint-hardware-optimization

## Branches
### Master branch 
The Master branch is the current stable release. The only time things will be committed to this branch is upon a release by project administrators. (As a contributor, do not commit to Master. Ever.)

### Develop branch
The develop branch is a permanent branch that holds changes made by developers before they're ready to go to production. It parallels the trunk and is never removed. This branch is merged to master immediately prior to release.

#### Feature branch
Feature branches are descriptively named branches which are stand-alone new features and will not/can not affect dependencies. They shall PR into the develop branch.

#### Bugfix branch
Bugfix branches resolve identified issues with an OH component. They may affect dependencies. They shall PR into the develop branch.

#### Docs branch
Documentation branches create or update project documentation, and should not affect any hardware component. Doc updates should be included directly with a feature or bugfix update, and a docs branch should only be created if that situation does not apply. They shall PR into the develop branch.

#### Maint branch
Maintenance branches are for cleanup, quality-of-life updates, and other issues not rising to the level of a bug. They shall PR into the develop branch.

## Commits

### Commit Frequencies
Commits shall be pushed to remote (the OH GitHub Repo) at least daily on any day work has taken place, but preferably pushed as each commit is made, real-time. This policy will help eliminate overlap and conflicting dependencies.

### Commit Messages
* The commit subject should be capitalized.
* The commit subject should be no more than 50 characters in length (with wiggle room up to 72 characters in length as a hard max.) 
* The commit subject should not contain punctuation at the end of it.
* The commit subject should use the imperative mood (i.e. "Clean your room", "Close the door", etc.)
* A properly formed Git commit subject line should always be able to complete the following sentence:
  * If applied, this commit will **your subject line here**
  * For example:
    * If applied, this commit will *Refactor subsystem X for readability*
    * If applied, this commit will *Update getting started documentation*
    * If applied, this commit will *Remove deprecated methods*
    * If applied, this commit will *Release version 1.0.0*
    * If applied, this commit will *Merge pull request #123 from user/branch*
* The commit message body should use proper capitalization and punctuation.
* The commit message body should be detailed enough that the reader can understand the changes made.
* The commit message body should reference other issues and pull requests at the end.
    Closes: #123
    See also: #456, #789

## Flow Charts & Processes
### MCAD Revision Process
#### MCAD Revision Prerequisites 
* Completed OH Contributor Application on file: https://openhornet.com/contributor-application/
* Granted write access to OH F360 Repo by project maintainers. (Request from Noctum on Discord)

#### MCAD Revision Flowchart
<details>
 <summary> Click me to view flow chart </summary>

![MCAD Revision Workflow](https://github.com/user-attachments/assets/98a4a54f-1ed8-46b6-b03a-2ed9a5bd5370)

</details>

### ECAD Revision Process
#### ECAD Revision Prerequisites 
* Completed OH Contributor Application on file: https://openhornet.com/contributor-application/
* Use and update existing KiCAD libraries as required.

#### ECAD Revision Flowchart
<details>
 <summary> Click me to view flow chart </summary>

![ECAD Revision Workflow](https://github.com/user-attachments/assets/d74f63d8-6eee-4328-be7b-78db1f2bfeac)

</details>

## Important Links
* [Build Package Requirements](https://github.com/jrsteensen/OpenHornet/wiki/Build-Package-Requirements)
* [Generating F360 Manufacturing Files](https://github.com/jrsteensen/OpenHornet/wiki/HOWTO:-Generating-Fusion360-Manufacturing-Files)
* [Generating JLCPCB Release Package](https://github.com/jrsteensen/OpenHornet/tree/master/ECAD#step-three--add-kicad-jlcpcb-tools-plugin-optional)