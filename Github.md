
The main flow I was using yesterday:

1. From develop, `git checkout -b <new branch name>`
2. Work on branch, make code changes.
3. `git push origin <new branch name>` - When done, push up to GitHub
4. When ready to open the pull req, `git pull origin develop` to get your feature branch up to date, resolve merge issues
5. `git push` - pushes your work to github
6. In github, Open pull req, & accept pull request. It should merge because you will have resolved any conflicts in step 4

note: The push to GH in step 3 is not strictly necessary, but I've put it in just in case the next steps go wrong so you at least have a backup of your work!