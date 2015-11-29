## Overview

Deployment guide for Calidrought.

### AWS

Calidrought currently runs within EC2 classic on an AWS t1.micro instance. Redis and RethinkDB are running locally on the box alongside the application and the calidrought security group has ports `[ 80, 443 ]` open to the world with ports `[ 3000, 3001 (kue management interface), 8080, 22 ]` open to my home IP address.

### Ubuntu 14.04

I first installed the latest stable node using their [provided tarball](https://nodejs.org/en/download/).

I then provided node the ability to bind to port 80 (which is an alternative to running node as root, which is a massive security problem).

```bash
sudo apt-get install libcap2-bin
sudo setcap cap_net_bind_service=+ep (readlink -f `which node`)
```

Then I pulled the repository from github and set the branch to production and then installed the dependencies.

Wah-lah! I now have a fully functional calidrought server ready to be started up.

### pm2
I installed [pm2](https://github.com/Unitech/pm2) - a process manager and load balancer for node - to help manage process control and node clustering (not there is much of a point to that on a t1.micro).

`pm2 start bin/www`

And when I need to update the code:

`git pull && pm2 restart 0`

### Future Improvements
There are so many things wrong with this setup I can't even. However, this was the quickest path to a prototype. Here are some future improvements that may come:

* Multiple servers - 1 RethinkDB instance and 1 Redis instance
* Remote deployment using pm2 or capistrano
* Proper release cycle
* Automatic deployment based on continuous integration process