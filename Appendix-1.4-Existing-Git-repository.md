To create a repository and merge it into this project in Git, you should run this code in terminal:<br>

```
cd existing_repo
git remote rename origin old-origin
git remote add origin https://github.com/yenerunver/swe573.git
git push -u origin --all
git push -u origin --tags
```