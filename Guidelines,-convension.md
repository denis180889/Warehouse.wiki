### Git
* Each new task should be implemented in separate branch. 
* Branch should be created from "develop" and then merged back

1. To create branch execute
`git checkout -b ticket/n origin/develop` where n is the number of issue in github, e.g. `git checkout -b ticket/1 origin/develop` 
2. After coding is done commit changes using 
`git commit -m "some comment here"`
3. Push branch to remote using command `git push origin ticket/n`
4. Go to github and create pull request of ticket/n to develop branch. Provide this pull request to reviewer.
5. After reviewer accepts pull request, merge ticket/n to develop (this could be done from github or from console using 3 commands one after another `git checkout develop`, `git merge --no-ff ticket/n`, `git push origin develop`)