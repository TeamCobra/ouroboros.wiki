# Steps For Installation
## Pulling down the repository & dependencies
1. `git clone --recursive https://github.com/TeamCobra/ouroboros.git`
2. `cd ouroboros`
3. (optional, only to get the newest code) `git checkout development`
4. `gem install nokogiri`
5. `gem install rgen`

Some of the sample plugins require the embedded python libraries, bundled in some distributions as python-dev.
 
## Build the project to run with an xml file:
1. `cd src/`
2. `./ourobros_generator serverconfig.xml #XML file example is named 'serverconfig.xml'`
3. `cd ../`
4. `autoreconf -fi`
5. `./configure #details of cross-compiler can be specified here`
6. `make`
7. `cd src/ouroboros`
8. `./ouroboros_server`

## Execute testing suite:
1. `autoreconf -fi` from project top directory
2. `./configure #CFLAGS and other variables can be configured here`
3. `make check`

Output will be found in `src/test/*.log files.

## Playing with a few example plugin:
As a reminder, some of the sample plugins require the embedded python libraries, bundled in some distributions as python-dev.

1. `cd src/ouroboros/plugin`
2. `make clean`
3. `make`
4. `cd ../`
5. `./ouroboros_server`


### Notes/Issues
- If you are using Linux(known to be a problem on Ubuntu), there may be a problem installing the nokogiri gem on your system. A good fix can be found [here](http://www.nokogiri.org/tutorials/installing_nokogiri.html).
- For now, you'll want to make sure you have autoreconf installed for setting up the make file. On OS X you should be set to go, for Ubuntu/Linux you can go [here](http://askubuntu.com/questions/265471/autoreconf-not-found-error-during-making-qemu-1-4-0). Once installed, run `autoreconf` before `make` in the first section. This is a bug and we are working to resolve it soon.