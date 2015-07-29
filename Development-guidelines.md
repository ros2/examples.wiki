# Development guidelines

The information on this page summarized guidelines for developing ROS 2 related code.


## Issues

When filling an issue please make sure to:

* Include enough information for another person to understand the issue.
* In case of a bug consider to provide a [short, self contained, correct (compilable), example](http://sscce.org/).


## Pull requests

* A pull request should only focus on one change.
  Separate changes should go into separate pull requests.
* A patch should be minimal in size and avoid any kind of unnecessary changes.
* Always run CI jobs for all platforms for every pull request and include links to jobs the pull request.
  (If you don't have access to the Jenkins job someone will trigger the jobs for you.)
* Before merging a pull request all changes should be squashed into a small number semantic commits to keep the history clear.


## Process

* The default branches (in most cases the master branches) must always build, pass all tests and compile without warnings.
  Currently the Windows build has some warnings which we aim to get down to zero over time.
  If at any time that is not the case it is the top priority to restore a working condition.

* Always build with tests enabled.
* Always run tests locally after changes and before proposing them in a pull request.
* Always run trigger CI jobs for all platforms for every pull request and include links to jobs the pull request.


## Programming conventions

* Defensive programming: ensure that assumptions are hold as early as possible.
  E.g. check every return code and make sure to least throw an exception until the case is handled more gracefully.
* All error messages must be directed to `stderr`.
* Avoid using direct streaming (`<<`) to `stdout` / `stderr` to prevent interleaving between multiple threads.


## Code Style

The following bullets only mentioned what is not already checked for by the linters.

* C / C++ includes should be grouped as well as order alphabetically in each group similar to Python imports.
* Declare variables in the narrowest scope possible.
