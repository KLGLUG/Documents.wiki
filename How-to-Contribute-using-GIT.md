
**Git global setup**

* git config --global user.name "User name"
* git config --global user.email "name@example.com"

**Create a new repository**

* git clone repoURL (Ex: git remote add origin https://code.swecha.org/balaswecha/Mapping-app.git)
* cd folderName (Ex: cd Mapping-app)
* touch README.md
* git add README.md
* git commit -m "add README"
* git push -u origin master

**Existing folder**

* cd existing_folder
* git init
* git remote add origin URL (Ex: git remote add origin https://code.swecha.org/balaswecha/Mapping-app.git)
* git add .
* git commit -m "Initial commit"
* git push -u origin master

**Existing Git repository**

* cd existing_repo
* git remote add origin repoURL (Ex: git remote add origin https://code.swecha.org/balaswecha/Mapping-app.git)
* git push -u origin --all
* git push -u origin --tags

