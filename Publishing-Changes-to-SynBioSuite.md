# Publishing Changes to SynBioSuite
## Submit a Pull Request
Compare your branch (or fork) with the `master` branch and provide a clear title and description for your Pull Request. The creation of your Pull Request should trigger a GitHub Action to create a staging site. There is a limited number of staging sites available at a time, if the staging site does not reflect the changes posed by the pull request or the link is broken:
1. Make sure the website was able to build and did not error out
2. Leave a note on your pull request noting that a build for the staging site did not occur and that the pull request has not adequately been tested
If you are certain that the issue with the staging site not building is from the lack of available staging sites and is not being caused by improper code, follow step 3:
3. If you have affiliation with Genetic Logic Lab, ping Gonza10V or Cjmeyers using their accounts on Slack to let them know there is an issue with the number of staging sites available
Once the staging site is built properly, you can request a review from one of the maintainers for SynBioSuite. For Genetic Logic Lab members, utilize a Group Hackathon session for a code review and extra testing, for community members utilize the standard way of requesting a Pull Request Review.
### If Pull Request is Accepted
If your Pull Request is accepted, a maintainer will merge it for you. Continue to section "Once Merged".
### If Pull Request is Denied
If your Pull Request is denied, a maintainer will either leave notes for you in the pull request for what needs changing (community members only). For Genetic Logic Lab members, please check the project board and connect during Group Hackathon to find out what needs changing. Modify the code as needed to fulfill the desired changes set forth by the maintainers. Once modified, create a new Pull Request and repeat this guide.
## Once Merged
Add relevant documentation for SynBioSuite to the Wiki (if necessary) and close any open issues regarding the bug fix / feature implementation. (Genetic Logic Lab members should also update the project board if necessary)