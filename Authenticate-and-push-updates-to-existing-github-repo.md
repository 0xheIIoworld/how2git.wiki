To authenticate and push git commits to an existing GitHub repo at test.corp.github.com/repo1/, follow these steps:

Ensure you have the necessary permissions.
* Clone the repository: `git clone https://test.corp.github.com/repo1.git`
* Navigate to the repository directory: `cd repo1`
* Make changes to files in the repository.
* Stage changes: `git add .`
* Commit changes: `git commit -m "commit message"`
* Push changes to remote repository: `git push origin master`
Note: If you have enabled two-factor authentication, you may need to generate a personal access token and use it as your password to authenticate.