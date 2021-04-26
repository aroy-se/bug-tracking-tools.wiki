#GIT - Setup# 

# Create a new repo## 
> git init ### 
#OR
# Clone an existing one## 
> git clone https://github.com/aroy-se/bug-tracking-tools.git### 

# create a branch ## 
> git checkout -b <branch-name>### 

# Pull from specific branch## 
git pull REMOTE-NAME BRANCH-NAME### 

# Do some code changes and index all the changes into your local git## 
> git add .### 

# Commit your changes with comment## 
> git commit -m "Initial Setup"### 

# add to git origin## 
> git remote add origin git@github.com:aroy-se/bug-tracking-tools.git### 

# Push your changes to git## 
> git push -u origin <branch-name>### 

# If you face any problem to push your change into the remote, follow the below steps## 
--- >ssh-keygen // Hit Enter and don't give any passphrase### 
--- Go to the user .ssh directory and copy the id_rsa.pub content### 
--- Paste the content into your Github account: Account > settings > ssh key & GPG key > click on new ssh key### 
--- Paste the item into the Key section and give any title as your wish.### 
