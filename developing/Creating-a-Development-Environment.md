#### Creating a Development Environment 
All development work is performed in your own Github repository, commits, merges and PR's are all in that repo. No branches should every be created in the revel repository, unless it is a release branch.

### Setting up to work on Revel main or modules
- First [fork](https://help.github.com/articles/fork-a-repo/) the Revel component you are working on into your own repository, then clone your forked repository. 

``` git clone git@github.com:<YOURACCOUNT>/revel.git ```

- Now setup a remote that points to the main repository, and fetch into your repository

```git remote add main git@github.com:revel/revel.git && git fetch main```

- Create a working branch based on the remote, all new development will start on the **develop** branch and be merged back into the **develop** branch. 

```git checkout -b update_documentation main/develop```

Now your current repository has a branch called **update_documentation** and the upstream is tracking **main/develop**

Commands like `git pull` will merge changes from **main/develop** into your branch. 

When you push you must specify the **origin** without it the push will attempt to push your changes back into the **main/develop**

```git push origin```

Once your changes are completed and pushed to your remote github repository you can create a pull request and target the **develop** branch. Reference the issue your PR is for (by adding the hash number like #45)

#### Credits
This methodology is not new, it is based on the Vincent Driessen well written page [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/) the only things I have modified is making use of GitHub's pull requests features as a means to order what gets placed inside the **[develop branch](Branches-Developing#Develop)**.
