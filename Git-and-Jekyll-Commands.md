Because finding these references on my own page is easier than finding them scattered around the web. 

### Creating a New Repository

It seems like RStudio and Git have a rocky relationship. That or I don't understand how to properly initialize repositories on my local machine and then push to GitHub. My stable workaround is to always initialize the repository on GitHub.com. Then the repository url can be supplied to RStudio when you start a new project and indicate you will use git with the project. 

Steps:

1. Initialize new repository on GitHub
2. Copy repository url. 
3. In RStudio, Create New Project
    + Click Version Control
    + Choose Git
    + Paste the repository's GitHub.com url. 
    + Click Create Project

This will pull the contents of the repository from GitHub.com and committing, pushing, and pulling should work like normal. 

**Note: This only works if you are creating a project - not a package. RStudio cannot initialize a new package from a git repository. See [Hadley's](https://github.com/hadley) explaination of initializing a git repository in the shell and then pushing to a GitHub remote repository.  

[Initialize in the Git Shell](http://r-pkgs.had.co.nz/git.html)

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