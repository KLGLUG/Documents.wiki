
**Git global setup**

git config --global user.name "Sahithi Yarlagadda"
git config --global user.email "sahithiyarlagadda79@gmail.com"

**Create a new repository**

git clone https://code.swecha.org/balaswecha/Mapping-app.git
cd Mapping-app
touch README.md
git add README.md
git commit -m "add README"
git push -u origin master

**Existing folder**

cd existing_folder
git init
git remote add origin https://code.swecha.org/balaswecha/Mapping-app.git
git add .
git commit -m "Initial commit"
git push -u origin master

**Existing Git repository**

cd existing_repo
git remote add origin https://code.swecha.org/balaswecha/Mapping-app.git
git push -u origin --all
git push -u origin --tags

