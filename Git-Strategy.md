## Review all the changes (diffs) before a commit
Every single change before you stage or commit something. 

If you’ve already added a bunch of changes to staging and want to confirm them before you commit, you can run

`git diff --staged`  
or alternatively, run

`git commit -v`  
to bring up a vim editor to edit your commit message, while also viewing the diff you’re about to commit.

## Commits Should be Small and Frequent
You should be committing code whenever you have made a single logical change. This allows you to write concise but descriptive commit messages, which offers great context for others who might be reading through your code.

Committing small things, frequently make it much easier to handle bugs and other bad situations.

Here are some code smells or signs that usually mean you’re not committing frequently enough:
* A 100+ line file is being committed for the first time
* You’re changing more than 20 lines of a file in one commit
* You’re only committing when you take breaks (i.e. lunch, end of day, etc)
* You have trouble succinctly describing what has changed (see below section)

You can actually commit logical changes by staging only those files which are involved in the change. (VS Code provides facility to stage individual changed files and commit from the IDE itself)

## Commit Messages Should be Semantic
Every commit message should describe why the code _was_ changed – or what a change _accomplished_ – at an appropriate level of detail.

You shouldn’t just use words to describe what parts of the code have changed – anyone can see that from reading the diff.

If someone wonders why a line of code was created or edited, the commit message should make it clear.

Commit message should be as follows:  
[FEATURE: LOGICAL CHANGE SHORT DESCRIPTION]  
Example:  
`WORKFLOW: Added Employee Deactivate Dialog`

**Pro tip:**  
Did you just make a commit with a bad message like “refactor” or “business logic”?
It happens to the best of us. Just use:
`git commit —amend`  
which gives you a vim editor to change the last commit’s message.

## Use Feature Branches
If you’ll be making multiple commits that are related to each other, they belong on a separate branch. One of the nicest things about using branches is that both Github and Bitbucket support Pull Requests which allow for a discussion about a collection of commits, before they’re merged back into master.

Using branches makes the merge into master feel very concrete and important. It gives you a chance to see all of your final changes while ignoring work-in-progress commits. It also means that the master branch is always ready to deploy, with no half-ready changes mixed into the code.

Signs you should be using a branch:

You will be committing “work in progress” changes to save progress that leave your application in a broken state and shouldn’t go to production
There will take multiple logical changes to the codebase that are part of a larger project
There will be several commits in a row that all depend on each other and should be in order
Signs you don’t need a feature branch – that is, it’s okay to commit to master:

You’re making a small change that fits nicely inside one commit
Bug fixes/hot fixes for fixing typos, etc
Previous/future commits won’t affect this commit
When you’re working on a branch, make sure you run git pull origin master frequently, (at least once a day) so that your branch doesn’t get left behind, and to decrease the likelihood of merge conflicts.

Once we switched to using branches, we found that we spent a lot more time reading each others’ code. This helped us learn from each other and gave us all a chance to recognize new or potentially troubling idioms and have a discussion around them, “in the code”.

It also allowed us to catch mistakes sooner and keep problematic code from being merged into master and shipped to production.

Pro tip:
If that seems like typing a lot of commands to remember, make some aliases in your shell’s profile.

## References
[Hartley Brody's Blog](https://blog.hartleybrody.com/git-small-teams/)