### Workflow
* You pick a new task and assign it to yourself
* Move it to "In Progress" when you start working on it
* When you finish it, prepare the pull request, write on the team chat to ask for review + ask someone to do a quick test with you (anyone can do it)
* Move it to "In Review"
* When you do the quick test: WRITE A COMMENT IN THE TICKET WITH THE TESTED SCENARIOS! Test with both valid and invalid data
* After you get the code review and everything went fine during the test, we merge the code
* Move it in "Done"

### Branching strategy
* Main branch - production branch; do not touch, do not push on the main branch
* Develop branch - working branch; once per month we will merge it into main for a new release
* Feature branch - we will create a new feature branch from develop each time we work on a new ticket; naming convention: \<initials>/#\<ticket-number>/\<ticket-summary>

### Commit rules
* Commit message starts with #\<ticket-number> - \<ticket-title> (that means "first-commit" messages aren't necessarily good)
* Commit message includes a short description of what exactly you changed inside your commit

### Pull request rules
* When you create a pull request, make sure that the base is develop and compare is your feature branch
* Assign Oana and another team mate as reviewer (either someone of your choice, either the alphabetical rule we set during the meeting)
* If someone leaves comments, resolve them in your code, PUSH the new code, then mark as resolved and ping the reviewer to take another look again and approve
* Keep calm if you have merge conflicts, they are unavoidable and part of life
* Suggestion: when you are close to finishing the feature and you want an early feedback, push your code, make a pull request and mark it as [DRAFT] in the title so that no one accidentally merges too early

### Code review rules
* Check for clean code conventions
* Make sure you understand the functionality
* Ensure consistency in terms of design/architecture (e.g.: we all respect the same layered structure and place the files accordingly)