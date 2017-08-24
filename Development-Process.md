1. Breakdown Trello card into 8 hour tasks
2. Pull Trello card from "Backlog" to "In Progress" to work on
3. Update design documentation of tasks or feature
4. Create git branch for the tasks or feature
5. Code & Unit test
6. Commit to local branch
7. Push code and issue a PR
8. Team will [code review](https://github.com/RevaComm/Documents/wiki/Code-Review-Tips)
9. Merge PR into master - this must be done by someone other than the requester
10. Jenkins will build the code, run any tests and notify the team of the build status
11. If the build compiles, Jenkins will run unit tests and automated acceptance tests
12. If all tests pass, Jenkins will kick off the deploy job and deploy the code to the development server

# Repository
GitHub is the repository we use here at RevaComm. GitHub is always the source of truth on any project and master should always be deployable. No code should be deployed unless it is in GitHub.

If you are unfamiliar with GitHub or Git please visit the following links:
* [https://www.learnenough.com/git-tutorial](https://www.learnenough.com/git-tutorial)
* [https://try.github.io/levels/1/challenges/1](https://try.github.io/levels/1/challenges/1)
* [http://learngitbranching.js.org/](http://learngitbranching.js.org/)
* [http://git-school.github.io/visualizing-git/](http://git-school.github.io/visualizing-git/)

If you get stuck ask, don't try to fix it yourself because unrolling a branch can get complicated.

# Testing
Comprehensive test plans are required for all features: [FDB-DOE_Test_Cases.xlsx](https://github.com/RevaComm/FDB-Consultant-Portal/blob/master/techdoc_images/FDB-DOE_Test_Cases.xlsx). This ensures that the team and the PM are communicating on the same page and that quality is built into the product.

Unit testing and automated tests are required for large or complicated bodies of work. The team will select a set of tests that will be automated through [Nightwatch](http://nightwatchjs.org/) and the remaining tests will be run manually. [Nightwatch Recorder](https://github.com/vvscode/js--nightwatch-recorder) can be used to generate the basis of the tests, but we're still testing the feasibility of this.

# DevOps
Integration and deployment is done through a Jenkins job. At the beginning of each project a Jenkins job must be created to handle integration and deployment. The job consists of building, linting, testing and deployment of the code.

* [Jenkins Machine Setup](https://revacomm.sharepoint.com/RevaWiki/Shared%20Documents/RC%20Training/Jenkins/Jenkins_CI_NET.docx?d=w3f53921d8ca2490eb264376a82d16c8d)
* [About RC Jenkins](https://revacomm.sharepoint.com/RevaWiki/Shared%20Documents/RC%20Training/Jenkins/RC%20Jenkins.pptm?d=w6e82dba68375491a81d390da999c302d)
* [What is DevOps?](https://aws.amazon.com/devops/what-is-devops/)

# Culture
At RevaComm the developers own the infrastructure and are responsible for the reliability of their code. If the build fails or there is a customer issue it's all hands on deck to fix the issue.

If we don't know, we figure it out. New frameworks and concepts are there to be explored and tried. We're never going to know everything...but we can try.


