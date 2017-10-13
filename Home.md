# Intertia 2D Wiki Home
## todo list for ria
* ~~set up testing~~
* ~~set up eslint~~
* ~~implement something to test out environment and workflow~~
* setup a html file to test in console - save for later, set up different html/js with rendering that uses the physics engine for visual testing - this should eventually be expanded into implmenting the demos that box2d comes with
* figure out if webpack is needed
* figure out if build scripts are needed

## Tentative Todo List
* write documentation for setting up environment (npm, mocha, expect), npm init etc
* write style guide and documentation guide
* plan for what to implement first
* notes on box2d library - something for each file - what each file does, maybe some explanation for each the functions too
* code contributing procedure

## Dev Environment Setup
* Have NPM https://www.npmjs.com/ installed. Up to date version preferred.
* Have an editor with eslint plugin installed. I like VS Code but Atom/Sublime/whatever should also have a plugin. Just use whatever you are familiar with.
* Clone the project into local machine.
* Navigate to the base directory of the project and run `npm install`.
* You can make sure that tests are running correctly by running `npm test`.

## Coding Style
https://github.com/airbnb/javascript The style checker (eslint) has been set up to use this configuration. It also has some examples of useful ES6 syntax and the proper style for them.

## Testing
Mocha with [expect.js](https://github.com/mjackson/expect) is set up for this project. 

### Run All Test
Run this from time to time to make sure you didn't break anything with your changes.

`npm test`

### Run Single Test File
This is good for working on a specific feature. You can run the test for it while adding changes.

`npm test the/path/to/your/test/file.js` Ex. `npm test test/index.js`

## Code Submission Procedure
### Workflow ###
A good work flow might be (don't have to follow all of it especially middle but working on a local branch is probably a good idea since we're using pull requests):
1. Pull latest from mainline into your local mainline.
2. Create and switch to a local branch.
3. Work on local branch for complete feature (cycle of write test -> write code -> write test)
4. Run all test one last time to make sure everything is still working.
5. Push code to remote branch (This is NOT the remote mainline, but a remote of your current branch).
6. Make a pull request from the branch (head is mainline, compare is your branch) and have people review it.
7. After review and revision merge the branch into mainline and delete the extra branch.

### Git Startup Guide ###
https://www.atlassian.com/git/tutorials/comparing-workflows
This covers all the stuff we should need unless something goes wrong. Read the part about pull requests in particular. Actually just read the whole thing it's a very useful document.

### Commits ###
Some may say commit early commit often, it's probably better to commit in logical chunks (per class, with working and passing tests) so that the git history is easier to read down the line and merging/reverting is easier. If you have reach some milestone in writing some code you can stage the changes to be commited, or commit now, and then amend to the commit later on with the completed feature so that all changes are in the same commit. Ideally it would be one commit each time some code is merged into mainline.

### Pull Request ###
https://yangsu.github.io/pull-request-tutorial/

https://help.github.com/articles/about-pull-requests/

## Resources ##
https://github.com/vic317yeh/One-Click-to-Be-Pro