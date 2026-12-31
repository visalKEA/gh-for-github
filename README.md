# gh-for-github
## Using gh for. work with github

```bash

(type -p wget >/dev/null || (sudo apt update && sudo apt install wget -y)) \
  && sudo mkdir -p -m 755 /etc/apt/keyrings \
  && out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
  && cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
  && sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
  && sudo mkdir -p -m 755 /etc/apt/sources.list.d \
  && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
  && sudo apt update \
  && sudo apt install gh -y

```

```bash
gh --version
gh auth status
gh auth login

````
## start create repository
```bash

gh repo create jenkins-shared-library --public
https://github.com/visalKEA/jenkins-shared-library.git


git init 
git remote add origin https://github.com/visalKEA/jenkins-shared-library.git


git add .
git commit -m "hello world"
  git config --global user.email "visal.kea1601@gmail.com"
  git config --global user.name "visalKEA"
git push -u origin master                                      
```

