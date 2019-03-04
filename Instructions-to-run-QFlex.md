This will walk you through to run QFlex:

# Getting QFlex

1. Clone QFlex dev branch  
`git clone https://github.com/parsa-epfl/qflex.git -b dev`
2. Fetch submodules  
`cd qflex && git submodule update --init --recursive`
3. Checkout submodules to correct branches  
`cd ./qemu && git checkout timing`  
`cd ../flexus && git checkout validation`  
`cd ../libqflex && git checkout timing`  
4. (optional) Get ARM Ubuntu server image    
`cd ../images && git checkout arm && git ifs fetch && git ifs pull`)

## Running QEMU with Qt Creator

_In Progress_

