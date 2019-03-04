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

## Getting QEMU dependencies
Follow instructions in the following guides:  
http://qemu-project.org/Hosts/Linux  
http://qemu-project.org/Hosts/Mac  
http://qemu-project.org/Hosts/W32  


## Running QEMU with Qt Creator

1. Create a Project
`Welcome -> New Project -> Non-Qt Project -> Plain C Application`  
`Name : QFlex-Qt`  
`Create in: <qflex-dir>/../`  
`Finish`  
2. Update project file (QFlex-Qt.pro) for sources
```
TEMPLATE = app
CONFIG += console
CONFIG -= app_bundle
CONFIG -= qt

SOURCES += $$files(../qflex/*c, true)
SOURCES += $$files(../qflex/*cc, true)
SOURCES += $$files(../qflex/*cpp, true)

HEADERS += $$files(../qflex/*h, true)
HEADERS += $$files(../qflex/*hpp, true)

DISTFILES += $$files(../qflex/*.hx, true)
DISTFILES += $$files(../qflex/*.json, true)
DISTFILES += $$files(../qflex/*.defs, true)

for(file, HEADERS):!contains(INCLUDEPATH, $$dirname(file)):message($$dirname(file)):INCLUDEPATH+=$$dirname(file)

DEFINES += FLEXUS_TARGET_IS(ARM) CONFIG_EXTSNAP CONFIG_FLEXUS PRINT_MMU_STAGES
```
3. Configure Project -> Build & Run
* Build Settings
    * **General**  
        * Shadow build: [ ]  
        * Build Directory: /  
    * **Build Steps**  
        * Remove current items  
        * Add Build Step -> Custom Process Step  
            * Command: `<qflex-dir>/qemu/configure`  
            * Arguments: `--target-list=aarch64-softmmu --python=/usr/bin/python2`  
            * Working Diretory: `<qflex-dir>/qemu/`  
        * Add Build Step -> Custom Process Step  
            * Command: `/usr/bin/make`  
            * Arguments: `-j7`  
            * Working Diretory: `<qflex-dir>/qemu/`  
    * **Clean Steps**
        * Remove current item  
        * Add Build Step -> Custom Process 
            * Command: `/usr/bin/make`  
            * Arguments: `clean`  
            * Working Diretory: `<qflex-dir>/qemu/`
4. Tools -> Options -> Build & Run
Uncheck following  
* [ ] Always build project before deploying it
* [ ] always deploy project before running it
5. Help -> About Plugins
* [ ] ClangCodeModel
* [ ] ClangTools
* [x] Cppcheck (experimental)