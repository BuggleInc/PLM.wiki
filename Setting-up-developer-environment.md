# Working on the web version

This is the version that you should be using.

### Getting the dependencies

- 1. [Install the Play Framework](https://www.playframework.com/documentation/2.3.x/Installing).
  That's the application framework that we use. It bases the whole thing.
- 2. [Install MongoDB](http://docs.mongodb.org/manual/installation/)
  if you plan to use account features. 

To work on the server, you don't have to [install a separate Judge](https://github.com/BuggleInc/PLM-judge): 
the student code will run directly on the server. This is not something
that you want to do in a production settings as the student can stop
your server with a simple ```System.exit(0);``` but this is sufficient
for local developments.

### Getting the application code

    git clone git@github.com:BuggleInc/webPLM.git

### Starting the server

Once you cloned the webPLM repository, you can run the application in
production mode by running ```activator start ``` (from its root
directory).

If you prefer to run it in debug mode (where it reloads everything
automatically when files change), use ```activator ~run``` instead.
Remove the ~ so that it only reloads when you reload the page in the
browser.

To access to your application, browse to <http://localhost:9000> If
you want to start it on port 8080 instead, use ```activator "~run
8080"```

# Working on the heavy Java client

Please note that you should not work on that code base anymore, but
try to improve the web version instead. But unfortunately, there is
currently no documentation yet on how to setup an environment to work
on webPLM... Sorry.

### Retrieving the source code

If you have a Github account, consider forking the repo in case you want to send
us your work via pull requests. If not, simply clone our git repository, for
example by typing

    git clone git@github.com:BuggleInc/PLM.git

on the command line. But this is somehow cumbersome as you will have to deal
with the git interface by yourself. In particular, when you change something,
you have to extract the diff by yourself and send it per email.

While you are at it, please consider
[starring](https://help.github.com/articles/about-stars/) the PLM ;)

### Eclipse set up

The PLM is written in several programming language, so you need to install all
the java, python and scala nature in eclipse to get it working. The scala nature
(that you can get from the Scala plugin for eclipse) is very important as it is
used to compile most of the project. There is no need to install the C nature as
eclipse never gets to compile these files (the PLM does it itself on need).

One trick is that we insist on using the libraries that are located in lib/
instead of the ones on disk. This is because the lib/ ones are distributed in
the generated archives, so we want to check that the code actually works with
these versions. Eclipse sometimes tries to be clever here and use "better"
versions of the libraries, so please inspect any change that you commit to the
.classpath and .project files very carefully.

To test your code from eclipse, simply launch the classes containing a main as
Java application.

The distributed archives are generated from the ant file (build.xml). It used to
work from eclipse too, but not anymore. If you know how to fix it, we'd love to
hear from you.
