In this project, Git is used for version management and documentation. Below steps are the required parts of Git installation.

### Git global setup
To use Git for this project, you should run this code in terminal:<br>
`git config --global user.name "YOUR NAME"`<br>
`git config --global user.email "youremail@example.com"`

### Create a new repository
To create a repository as a clone of this project in Git, you should run this code in terminal:<br>
`git clone https://github.com/yenerunver/swe573.git`<br>
`cd swe573`<br>
`touch README.md`<br>
`git add README.md`<br>
`git commit -m "add README"`<br>
`git push -u origin master`

### Existing folder
To create a local repository and upload it into this project in Git, you should run this code in terminal:<br>
`cd existing_folder`<br>
`git init`<br>
`git remote add origin https://github.com/yenerunver/swe573.git`<br>
`git add .`<br>
`git commit -m "Initial commit"`<br>
`git push -u origin master`

### Existing Git repository
To create a repository and merge it into this project in Git, you should run this code in terminal:<br>
`cd existing_repo`<br>
`git remote rename origin old-origin`<br>
`git remote add origin https://github.com/yenerunver/swe573.git`<br>
`git push -u origin --all`<br>
`git push -u origin --tags`<br>