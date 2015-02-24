# Steps For Installation
## Build the project to run with an xml file:
1. `cd src/`
2. `ruby generator.rb #XML file is named 'serverconfig.xml'`
3. `cd ../`
4. `cp target/device_tree.cpp src/server`
5. `./configure #details of cross-compiler can be specified here`
6. `make`
7. `cd src/server`
8. `./ouroboros_server`


## Plugin
1. `cd src/server/plugin`
2. `rm -f libtest.so`
3. `make`