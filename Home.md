Welcome to the React wiki!
Step1: Create a Repositery
Step2: Generate ssh key: create .ssh folder through command promt->create id_rsa.txt file inside it. After this follow below URL: https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/
Step 3: add generated ssh key to ssh agent:
go to the source folder right click & open git bash.
Execute this command-> ssh-add ~/.ssh/id_rsa
Add generated key to git hub account
https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/
Then commit your project by following steps.
1> create a project as your wish. 2> open the git base how to: right click the project->click git base here 3>git init 4> git add README.md 5> git add . 6> git commit -m " firstcommit" 7>git remote add origin https://github.com/PrakharJain11/React.git
final step git push -u origin master