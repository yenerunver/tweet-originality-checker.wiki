To create a repository and merge it into this project in Git, you should run this code in terminal:<br>
`cd existing_repo`<br>
`git remote rename origin old-origin`<br>
`git remote add origin https://github.com/yenerunver/swe573.git`<br>
`git push -u origin --all`<br>
`git push -u origin --tags`<br>