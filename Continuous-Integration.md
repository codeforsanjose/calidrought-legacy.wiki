### Overview

An overview of the continuous integration flow used for calidrought development.

### Travis CI

[Calidrought uses Travis CI to automatically run its tests](https://travis-ci.org/codeforsanjose/calidrought). Each pull request against the repository will automatically trigger a job that will:

* Install node 4
* Install RethinkDB
* Specify Redis as a service
* Install dependencies
* Run [Mocha](https://github.com/mochajs/mocha) unit/integration tests
* Run [JSHint](http://jshint.com/)
* Run [istanbul](https://github.com/gotwarlost/istanbul)
* Push istanbul test coverage to [Code Climate](https://codeclimate.com/github/codeforsanjose/calidrought/coverage)

### Hound CI

Another service takes over on each pull request. Hound CI will automatically lint a pull request and mark it as failed if it does not pass if code quality is not up to 'snuff. Hound will also automatically comment on the pull requests code to indicate to the author which violations had occurred.

### Code Climate

Code Climate will perform [static analysis](https://en.wikipedia.org/wiki/Static_program_analysis) and display code coverage metrics that are shipped to it from Travis CI.