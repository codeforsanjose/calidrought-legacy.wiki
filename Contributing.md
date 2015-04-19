# Development environment

## Application requirements:

* nodejs ~> 0.12.0
* RethinkDB ~> 3.0
* Redis ~> 2.0

## Personal recommendations

*I DO NOT RECOMMEND WINDOWS. SEE CLOUD 9 ENTRY*

While you are free to install these pieces of software in any way you so choose, I can detail the way I'm handling these dependencies. I use ```nodenv``` to manage different versions of nodejs. It sits [here](https://github.com/ekalinin/nodeenv) and is installable via Homebrew (for OS X) and is available via some package managers. There is also the ```nvm``` application which is its equivalent.


```brew install rethinkdb && brew install redis``` will install the database dependencies on OS X. The databases should be in various Linux package managers as well. As far as Windows? There is a Redis 2.8 [port](https://github.com/MSOpenTech/redis/releases) done by an Open Tech group. RethinkDB straight up doesn't support Windows and their plans to are pretty far off. However, you can use something like Vagrant or Docker to have it run in an isolated environment and just expose and endpoint. See here: https://github.com/rethinkdb/rethinkdb/issues/1100

Follow this to setup Redis to run as a daemon: https://gist.github.com/kenzie/2881769

## Alternatives to Windows


### Virtualization

If you are running Windows as a platform then I suggest you install VirtualBox and just use Ubuntu or Antergos (I use Antergos on my personal laptop). I am also working on a Docker based instantly bootstrapped development environment.

It works really well on Linux and OS X but I'm not sure how well Boot2Docker works on Windows - especially in regards to volume management (which is used to load your ~/.ssh directory into the container). However, if the Docker team sets up ssh agent forwarding for Docker containers then that will be a moot point. Try it out and report back to me!

### Cloud9

[cloud9](www.cloud9.com) is a perfect solution for a platform agnostic development environment. They combine an IDE, Linux VM, and terminal emulator in a smooth and decently put together web interface. However, you will need to touch the Linux VM they provide you with in order to get the prerequisites needed to run the application. Cloud9 will give a VM with nodejs and redis already installed but RethinkDB needs to be setup.

You can sign up with Cloud9 using your GitHub credentials and even pull down specific repositories and have Cloud9 automatically set it up!

1. [Install RethinkDB](http://www.rethinkdb.com/docs/install/ubuntu/)
2. [Redis comes preinstalled](https://docs.c9.io/v1.0/docs/setting-up-redis)
3. Write code!


## Starting and running the application

1. Prepare dependencies first with ```npm install```. This will only need to be ran when dependencies change or on a freshly set up development environment.
2. Make sure that the Redis server and RethinkDB is running.
3. ```npm start```

## Running tests

```npm test```

I suggest taking a look at the [package.json](https://github.com/howdoicomputer/calidrought/blob/feature/reservoir-crawler/package.json) file on the feature/reservoir-crawler branch. NPM defines the test commands used under the hood so you'll see what happens when you run the aforementioned command.

## Git Workflow
I personally use [git flow](http://danielkummer.github.io/git-flow-cheatsheet/) to control how developed features are merged into branches and setting a good foundation for later continuous integration practices. While you do not to use the same tool, I will try my best to enforce the idea that developed features need to be merged into a staging or development branches for functional testing.

## On the Importance of Testing

If you're code isn't tested, then it will not be merged. That is pretty much final. However, you are free to determine what kind of tests and the overall test coverage as a developer. Keep in mind though, that if your tests are just using ```console.log``` to check changes then it may not get merged. Test quality is as important as code quality.