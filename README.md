# Using-GIT

## Steps taken to push a folder of code to github

1) Initialize Git:
Open the terminal and run:

``
git init
``

2) Add Files:
Stage all files for commit:

``
git add .
``

3) Commit Changes:
Save your changes with a commit message:

``
git commit -m "Initial commit"
``

4) Create GitHub Repository:
Go to GitHub, create a new repository, and copy its URL.
 
5) Link Repository:
Connect your local repository to GitHub:

``
git remote add origin <repository-url>
``

6) Push Code:
Push your code to GitHub:

``
git branch -M main
``

``
git push -u origin main
``

