# Version Control

"Version control is a system that records changes to a file or set of files over time so that you can recall specific versions later." (Git - About Version Control, n.d.)

## Rules

To make sure we don't mess anything up while working as a team we made some rules about coding and where to push and merge our changes. This is a very important part of working as a team in git so we made sure to set some rules.

### 1. Where to code
All fixes should be done in your code editor, never in directly in the online repository. Except for wiki changes, because that has his own file structure that doesn't mess up the main code. We also decided to work with github projects. Because we thought it would be smart to work as much in the same digital space. This way, most of our administration is organized in the same place. 

### 2. Branches
* Main - When all code in the dev and bugfix branch has been checked and fixed. Then the team may decide together to merge those branches into the main. This will primarly be done at the last stages of development.
* Dev - Contains all the completed works of the developers after completing their feature of the app as a whole.
* Feature - create a branche for every feature needed, where all developers can switch to and work on. If multiple developers are working on the same feature, then create multiple branches from the chosen feature branche. Finally merge the branche back in the feature branche.
* Bugfix branch - After checking the code in the dev branch, if there are any bugs. Create a branche from develop and give it a clear name. For example: "bugfix/color_blue".

**The flow of branch usage:**
1. Feature branches, Done? -> step 2
2. Dev branch, Bugs?, Yes? -> step 3, if not -> step 4
3. Bugfix branch, Fixed? -> Step 4
4. Main branch, Team checked and approved code? -> Merge

### 3. Commit messages

In our workflow, as a team, we typically make several commits throughout the day. We make a commit after writing functions, code, or fixing bugs. It's our practice to commit frequently to ensure a granular and organized version control history.

If the newly made code to be committed by the developers is complex, then the commit message should be thorough enough for it to be understood by third party's. All other small fixes can be summarized in short messages. But in all instance commit messages are adviced.

### 4. GitHub Projects

The team must plan together with the help of GitHub Projects. That way we keep organized with what must be finished and who does what. We also label the tasks to easily differentiate them between all types. And tasks can have team members assigned to them. We divide and organize these tasks in the following categories: 
* Todo, tasks we still have planned to do when we have time.
* Bugs / Issues, tasks of code we need to fix.
* In progress, Tasks the team is currently busy with.
* Review, Completed code the rest of the team must check before merging to main
* Done, Tasks that are completed.

You can find and view our projects page [here](https://github.com/users/bahaasala/projects/1/views/1)

![Scherm­afbeelding 2023-06-06 om 12 13 49](https://github.com/bahaasala/blok-tech-team-b/assets/118165939/6c214316-5e84-4048-8384-f646bb83e211)

### 5. Github usage

Regarding all push, pull, commit etc commands. The team is able to do that in their own preferred ways. May that be in GitHub Desktop, CLI, Git Source etc. As long as these commands are being used correctly, then any form of usage is fine.

As a team, we use the command line when cloning projects, pushing changes quickly, and troubleshooting. When we have our terminal open in the project, it's convenient for us to use the command line for these tasks. It helps us resolve any issues that may arise during development.

![](https://raw.githubusercontent.com/wiki/bahaasala/blok-tech/img/git.jpg)

> References:
>
> - Git - About Version Control. (z.d.). https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control
> - Source Control with Git in Visual Studio Code. (2021, 3 november). https://code.visualstudio.com/docs/sourcecontrol/overview#:~:text=The%20Source%20Control%20icon%20in,STAGED%20CHANGES%20and%20MERGE%20CHANGES.
> - Connecting to GitHub with SSH - GitHub Docs. (z.d.). GitHub Docs. https://docs.github.com/en/authentication/connecting-to-github-with-ssh
