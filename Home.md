# Application Examples Development #

Please read [Coding standard](./coding-standard.md), [Software licensing and quality ratings](./licensing.md), and this README before doing anything on this repo.

If any cases are not accounted for, please contact one of the Repo Admins before proceeding.

<a name=section1></a>

## Overview ##

There are private and public versions of the application-examples repo. This repo will consist of multiple sub-repos which the main repo will point to using submodules. The private repos are hosted on GitHub and are where all internal development occurs. The public repos are also hosted on GitHub and are copies of the master branch of the private repos. Contributions to the application-examples repository require a squash and rebase workflow. See the link below for a general description of this workflow and its advantages. This workflow allows us to separate internal and external commit messages as well as avoid merge conflicts on pull requests. A quick reference for using the squash-and-rebase process in this repo is listed below.

1. Select the correct sub-repo for this feature or bugfix.
2. Create a new branch for your feature or bugfix. Follow the naming convention specified below.
3. Copy folder template from the INTERNAL_DOCS branch and place necessary files in their appropriate locations.
4. Develop your feature or bugfix and commit with internally facing commit messages.
5. Ensure all source files contain the necessary licensing and software quality disclaimers. More information on this is here: [Software licensing and quality ratings](./licensing.md).
6. Squash all commits down to one commit per feature/bugfix.
7. Write a public-facing commit message for the newly squashed commits.
8. Rebase the feature branch on the latest master branch.
9. Create a pull request.
10. If the pull request becomes stale, rebase on the latest master branch again.

For more explanation on the terminology or how to perform these steps, read the full explanations in the following sections.

<a name=section2></a>

## Development ##

All development should adhere to the [32-bit coding standard](./coding-standard.md)

1. **Find the correct submodule repo to place your example** If you have not already, clone the repo you would like to add your example to.
2. **Create a new branch based on the master branch for the planned feature or bug fix.** The naming convention should begin with feature/ or bugfix/ with a description or applicable GitHub issue. This branch will be private and not visible on the GitHub repo. Do NOT reference Jira ticket numbers or any internal information. (example: feature/new_bluetooth_example or bugfix/github_issue_#15)
3. **Create the folder that will contain the example.** There is a template all examples should follow. An example template is located in this INTERNAL_DOCS branch. The naming convention should be snake_case: *underscores_for_word_separation_and_no_capital_letters*. The name should begin by listing the technologies used in the project followed by the example name (example: bluetooth_micrium_health_thermometer, zigbee_light_control, micrium_energy_mode3). Each submodule may have a slightly different structure, so abide by its README.md file when choosing where to create the example's folder.
4. **Only add source files that have been edited or created for the example. If your example has a .sls or .isc, add the file so the user will have a working project.** Each technology may have existing file standards that should be adhered to. It is not necessary to include every generated source file, only the ones that have been modified. The .sls file names should use snake_case. While there are no standards, the .sls file names should include the part number and the example's functionality. A .isc file may also be included for AppBuilder projects and should have the same name as the .sls file. (example: app_health_thermometer_bg12, bootloader_health_thermometer_mg13)
5. **Add licensing and quality level information to source files that will be pushed.** Most source files pushed to the repo require the zlib license and all source files require the software quality level disclaimer to be in the file. Most, if not all code, pushed to this repo will fall under the `Q2 - Experimental Quality` designation. There are two text files in the INTERNAL_DOCS (this) branch that contain the license and software quality disclaimer. Please remove the old licenses then add the appropriate text to the top of all source files to be pushed.
6. **Create README.md.** Copy the README.md template, fill it out, and place it in the example folder alongside the SDK versions. The README.md must explain in detail how to use the example and port the example to another part.

<a name=section3></a>

## Commits ##

When developing a feature branch, individual commit messages have no style requirement.

When development on a feature or bugfix is complete, all commits related to that feature/bugfix should be squashed. The procedure for squashing commits is:

1. **Squash the last N commits:**

```
git rebase -i HEAD~[NUMBER OF COMMITS]
```

Then in the resulting window, change all "pick" lines except the first to "squash", e.g. change:

```
pick 1fc6c95 do something
pick 6b2481b do something else
pick dd1475d changed some things
pick c619268 fixing typos
```

   to:

```
pick 1fc6c95 do something
squash 6b2481b do something else
squash dd1475d changed some things
squash c619268 fixing typos
```

   Alternatively, you can squash all commits between the current head and a specific commit hash:

```
git rebase -i [SHA]
```

   If you are using git extensions, you can perform this using the "Reset Current Branch To Here" option. Select a "mixed reset" when doing this. There is an example of how to do this shown [here](https://i.stack.imgur.com/LcSQu.gif).

   If you are using Sourcetree, instructions for squashing N commits can be found [here](https://community.atlassian.com/t5/Sourcetree-questions/In-SourceTree-how-do-I-squash-commits/qaq-p/345666).

2. **Add a public-facing commit message to the squashed commit (the commit message window will be displayed immediately after step 1).**

This commit message should be in the present tense (IE: adds not added) and should describe in detail the feature added or bug fixed. If the commit addresses a logged GitHub issue, that issue should be linked in the commit message. Commit messages should summarize all changes on the first line in less than 50 characters. Further details can be added on subsequent lines but will not appear in the commit blurb on GitHub. For a more detailed overview of commit message best practices see [this guide on how to write git commit messages](https://chris.beams.io/posts/git-commit/).

   Example commit messages:

* Adds bluetooth_health_thermometer example for EFR32MG12 for SDK v2.12.1
* Fixes GitHub Issue #15

   Squashed commits should cover exactly one feature or exactly one bug. If you are implementing multiple features or bugfixes on one branch, have a squashed commit for each. Larger projects should use an admin created dev/ branch to group features (see Admin section).

3. **Force push your changes to GitHub:**

```
git push origin +feature/feature_branch
```

   Note: the + denotes that the feature branch refspec will be forced

<a name=section4></a>

## Pull Requests ##

1. **Begin to rebase your feature branch on the latest master commit. To do this check out your feature branch and then rebase on master. Make sure you pull to get the latest changes before rebasing.**

example:

```
git checkout master
git pull
git checkout feature/feature_branch_name
git rebase origin/master
```

   If you are using git extensions, you can check out the feature branch, right-click on the latest master branch commit, and select the "rebase current branch on" option.

2. **Now the rebase process will apply each commit one at a time and notify you of any merge conflicts. You will need to solve these merge conflicts and then continue rebasing, or abort the rebase entirely.**

It is highly recommended that you use a merge tool such as [kdiff](http://kdiff3.sourceforge.net/). You can add kdiff to git using these [instructions](https://stackoverflow.com/questions/33308482/git-how-configure-kdiff3-as-merge-tool-and-diff-tool).
Once a merge tool is defined, you can invoke it using:

```
git mergetool
```

   Once the merge conflicts for that commit are resolved, you can continue the rebase using:

```
git rebase --continue
```

   If there is an issue or any other problem, you can abort the rebase using:

```
git rebase --abort
```

   Continue this process until all commits have been applied and the rebase is complete.

3. **Force push the rebased branch then create a pull request for that branch on GitHub. Make sure to add at least two reviewers. One of the reviewers must be a repository admin. Contact them to make sure they know to review the request.**

4. **If the master branch is updated while the Pull request is under review, the developer should perform a rebase on the pull request branch.**

5. **Once your Pull Request has been approved and merged to the master, delete your branch.** If a change needs to be made to an example, create a bugfix/ branch.

<a name=section5></a>

## Admin ##

- **Publishing to Github**

To publish the latest master branch to GitHub, you will need to first pull the latest master changes to your local repository, and make sure the GitHub repository is added as a remote:

```
git checkout master
git pull
git remote add github https://github.com/SiliconLabs/application-examples.git
```

Next, you should push to the GitHub remote:

```
git push GitHub master
```

## References ##

This document was based on  the [MCU Peripheral Examples Development Repo](https://stash.silabs.com/projects/PA_MCU_EXTERNAL_PROJECTS/repos/mcu_peripheral_examples/browse). Some aspects of the workflow have been edited to better suit this repo.
