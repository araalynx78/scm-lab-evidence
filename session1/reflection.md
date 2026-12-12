Q1. Why is a commit history useful when maintaining software? Give one concrete maintenance situation (for example finding when a bug appeared) and refer to your own commits. 

Commit history is useful because it records the changes made to a software project. Developers can check previous versions and identify when a problem was introduced. For example, if an error occurs in the README file, I can check the commits named "Add README for SCM evidence repository" and "Add student name to README". This makes it easier to understand and track changes.

Q2. Explain the difference between Git and GitHub using your two repositories.Explain the difference between Git and GitHub, using your two repositories (the exercise repository and scm-lab-evidence) as examples.

Git is a version control tool that manages changes to files on my computer. GitHub is an online platform that hosts Git repositories and allows developers to collaborate. I used Git to manage my local scm-lab-evidence repository, while GitHub stores its online version. I also used a separate GitHub Skills exercise repository to practise branching, committing and merging.

Q3.  In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce? 

Using a branch and pull request reduces the risk of introducing errors directly into the main branch. It allows developers to work separately without affecting the main version. Other team members can review the proposed changes before merging. This helps maintain software quality and prevents untested changes from affecting the project.

Q4. State which of your commands changed only your computer and which changed GitHub.

Commands such as git init, git add, git commit, git branch, git switch and git restore changed my local repository or working files. The git push command uploaded my commits to GitHub. The git pull command downloaded and integrated changes from GitHub into my local repository. The git clone command created a local copy of the online repository.


Part 1
Term - Your definition in one sentence 
Repository - A folder where Git tracks and stores project history
Working tree (working directory) - The files and folders currently working on.
Staging area (index) - The place where selected changes before committing.
Commit - Make and save a change.
Branch - Create a new branch.
Merge - Combining changes from different branches.  
Remote - A repository stored somewhere else, such as GitHub.
Push / Pull / Clone - Upload local commits to remote repository/remote changes into local repository/Copy a remote repository