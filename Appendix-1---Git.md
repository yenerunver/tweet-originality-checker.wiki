### Git global setup
<code>
<p>git config --global user.name "YOUR NAME"</p>
<p>git config --global user.email "youremail@example.com"</p>
</code>

### Create a new repository
git clone https://github.com/yenerunver/swe573.git<br>
cd swe573<br>
touch README.md<br>
git add README.md<br>
git commit -m "add README"<br>
git push -u origin master<br>

### Existing folder
cd existing_folder<br>
git init<br>
git remote add origin https://github.com/yenerunver/swe573.git<br>
git add .<br>
git commit -m "Initial commit"<br>
git push -u origin master<br>

### Existing Git repository
cd existing_repo<br>
git remote rename origin old-origin<br>
git remote add origin https://github.com/yenerunver/swe573.git<br>
git push -u origin --all<br>
git push -u origin --tags<br>