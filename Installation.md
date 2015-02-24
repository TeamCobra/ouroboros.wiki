# Steps For Installation
## How to build the project to run with the default xml file:
1. `cd src/`
2. `ruby generator.rb`
3. `cd ../`
4. `cp target/device_tree.cpp src/server`
5. `./configure`
6. `make`
7. `cd src/server`
8. `./ouroboros_server`


## Plugin
1. `cd src/server/plugin`
2. `rm -f libtest.so`
3. `make`