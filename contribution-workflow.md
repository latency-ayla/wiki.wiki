# GitLab workflow
Latency project's activity follows the workflow presented by GitLab and based on the principles of feature branches and issue tracking. The flow is documented in [GitLab WorkFlow](https://docs.gitlab.com/ce/workflow/README.html).

## Labels
All project activities should be modelled as issues. The issues are labelled with tags that add extra semantics to the issue description. Those labels provide information about the nature, scope, priority and completion state of a particular issue.
The following groups of labels have been defined for the Latency project:

1. Issue Nature:
   * Feature: Generate code to add new functionality or enhance existing one. Write unit test cases.
   * Bug: Coding bug fixes triggered as a result of a test fail or a missing test case
   * Enhancement: Redesign or code factorization aimed at improving code quality
   * Design: Design of application functionality or project proceduresç
   * Documentation: Document code, process, technology or any other aspect of the project
   * Research: Study and gain understanding of applied technology concepts
   * Training Prep: Prepare training material and perform training sessions to share knowledge with the team
   * Testing: Write code related to unit and E2E testing activity or run those tests

2. Issue priority:
   * Critical: Urgent action required on the issue at hand
   * High: High priority action is required
   * Medium: Medium priority action is required
   * Low: Low priority action is required

3. Issue completion state:
   * To Do: Issue planned to be carried out in the future
   * Doing: Issue that is being looked after.
   * Done: Issue that has been resolved.

All issues are managed through the **Issue Tracker**. Team members have access to the whole set of issues of the group (Ayla-project), alternatively they can focus on the issues belonging to each project separately.
GitLab offers another tool **Issue Board** that allows team members to review the state of the issues at any moment in time. The project defines 4 boards, namely, critical, to do, doing and closed.

## Code contribution workflow

There are several types of issues that will contribute to enlarge our code base stored in the master branch, ie **feature**, **bug**, etc.
The workflow associated with these types of issues is as follows:
* Issue Definition:

     Any team member can identify an area that he/she would like to work on. Such chunk of functionality should take a **maximum time of two weeks** to be developed.
* Issue Creation:

    The **Issue Tracker** should be used to create the new issue. An issue has the following attributes:
      - Title: Name of the issue
      - Description: Long description of the issue
      - Assignee: Developer in charge of the coding task
      - Labels: Semantic labels associated with the issue. It is important to use the labels (to do, doing and/or critical) since the project's issue boards include issues with those labels attached.
    The issue creation process also gives the developer the chance to create a new branch off master in the repository to commit the code associated to the issue. The branch is automatically named with an issue number and the issue's title.

* Development on a local branch:
    Once the issue and the branch have been created in the remote repository, the developer needs to start coding in its local repository. Therefore it is necessary to create a remote tracking branch in the local repository by executing the following git commands:

    ```
        git pull origin <remote_branch>
        git checkout -t origin/<remote_branch>
    ```

    Now the developer can work on the local branch adding new code to the application and committing those changes locally.
    
    The commit process is supported by the packages commitizen and commitlint:
    * [Commitizen](https://github.com/commitizen/cz-cli) is a command line tool that helps format commit messages with a series of prompts that are used to generate a commit message. The package requires an adapter that specify which prompts should guide the acquisition of information from the developer. Our application uses the adapter cz-conventional-changelog
    * [Commitlint](https://marionebl.github.io/commitlint/#/) is a tool that enforces consitency and correctness in commit messages. Using this tool it is possible to set rules about the commit message.
    * [husky](https://github.com/typicode/husky/blob/dev/docs.md) is a tool used to take advantage of the standard Git hooks. The application is configured to use the hooks pre-commit, commit-msg and pre-push. The actions defined for each hook are:
           * "precommit": "ionic-app-scripts lint -i tslint.json",
           * "prepush": "npm test",
           * "commitmsg": "commitlint -E GIT_PARAMS"
         
    There are precise rules over how to format git commit messages. Each commit message consists of a header, a body and a footer:
        
    ```
        <type>(<scope>): <subject>
        <BLANK LINE>
        <body>
        <BLANK LINE>
        <footer>
    ```

   - Header
    The Header is made of a type, scope and a subject. 
    * Type: The type of change can be chosen from the following options (navigate cursor up and down)
         * feat: A new feature
         * fix: A bug fix
         * docs: documentation only changes
         * style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
         * refactor: A code change that neither fixes a bug nor adds a feature
         * perf: A code change that improves performance
         * test: Adding missing tests or correcting existing tests
         * build: Changes that affect the build system or external dependencies (example scopes: gulp. broccoli, npm)
         * ci: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)
         * chore: Other changes that don't modify src or test files
         * revert: Reverts a previous commit
   * Scope: Component or file affected by the commit. (lower case letters)

   * Subject: Imperative tense description of the change (lower case letters)

  - Body
     Longer description of the change

  - Footer
    The Footer should contain information such as breaking changes, mentions to other team members and closing reference to an issue if any.

    The commit process is started by running the command 

    ```
      npm run cz
    ```

* Merge Request:

    Following the continuous integration principles, it is strongly adviced that developers publish their code frequently. That is to say, developers are encouraged to "push" their local branch to the tracked remote branch as often as possible. The concept behind a Merge Request is closely related with the activity of code sharing and code reviewing. The next command can be used to upload the code written to the local branch onto its  upstream remote branch (unless both names are different). Make sure that you are placed in the development branch.
        
    ```
    git push
    ```

    After pushing the code to the remote branch it is possible to create a Merge Request from GitLab by clicking the Merge Request button associated to the branch in the project's branches list.
    A Merge Request has the following attributes:
   - Title: If the feature is not finished and the developer wishes to share his/her code with a particular purpose the MR title will start with WIP: (Work in Progress). This convention will inform other team members that the developer does not intend to merge this code into the master branch. 
   - Description: Long Description of the MR purpose
   - Assignee: Person that carries out the merge request
     At this point, the developer receives messages of feedback from the rest of the project's team to agree on the final condition of the code before being part of the official base code.

    Once the code gets the required approval quorum, it is possible to accept the merge request. This process can also trigger a process that automatically deletes the feature branch and squashes all commits into one. The same process can be done manually following this procedure:
      Run the following command to find the first commit

    ```
    git merge-base <local_branch> master
    ```

     Use the hash code returned by the command and to launch the interactive rebase process
        
    ```
    git rebase -i <hash>
    ```

    Change the word "pick" to "squash" or "reword" to squash or change the commit message respectively. It is useful to pay attention to the final commit message associated with the merge commit created in the master branch. Such message needs to follow the commit message rules covered above and should include all the information generated by the individual commits that might have been created until the merge operation.

     In case that the remote master branch has moved forward with contributions from other team members before the merge request takes place it is necessary to rebase the feature branch on top of the new master. This process can be done with the following procedure:

    ```
    git fetch origin master
    git rebase origin/master
    ```

    At this point, Git replays your commits onto the latest version of master. Resolve any conflict that might appear and continue the operation:

    ```
    git rebase --continue
    ```

 * Clean Up:

    As mentioned in the previous section, a merge request acceptance also implies the remote feature branch deletion. Besides it is recommended to delete the feature branch in the local repository as well as the remote tracking one. The deletion commands are the following:

    ```
    git checkout master
    git branch -D <local_branch>
    git branch -dr origin/<upstream branch>
    ```
