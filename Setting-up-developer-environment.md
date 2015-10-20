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
