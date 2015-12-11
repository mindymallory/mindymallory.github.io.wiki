### Git Workflow Commands 
These are common and documented all over the web, but I'm writing my own shorthand here. 

You just edited something on a local machine and want to push it to the repository. In the git shell type:

`$ cd "your file directory"`

`$ git add --all` 

`$ git commit -m "comment"`  

`$ git push origin gh-pages`  

You edited something in the browser or on a different local machine and want to update local copy. In the git shell type:

`$ cd "your file directory"`

`$ git pull origin master`   For mindymallory.github.io

`$ git pull origin gh-pages` For project pages

### Jekyll Commands
You Want to Preview your Site on your Local Machine. In the Windows Command Prompt type:

`$ cd 'your file directory'`

`jekyll serve`

Point your browser to http://127.0.0.1:4000/