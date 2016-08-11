# Source Control Practices for Billing project.

***

### Developers working on the billing project should strictly follow the following procedure while adding new features or making code changes.

***
Before you start adding any new file or edit existing file. Do create your own branch called feature branch as explained below.

`git checkout -b your-feature-name develop`

> your-feature-name is the name of your branch (name after what you are doing)

then start adding, committing files as usual.

### When you finish the work. Do the following to merge with develop branch.

`git pull origin develop`

`git checkout develop`

`git merge your-feature-name`

`git push`
> Merges your code with main development branch so others can see your changes.

`git branch -d your-feature-name`
> Removes your branch (it is no longer needed after you finish the work on a specific task)