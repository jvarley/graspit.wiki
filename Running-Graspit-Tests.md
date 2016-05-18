In order to run tests:

1) please install googletest:


```
git clone git@github.com:google/googletest.git
cd googletest
mkdir build
cd build 
cmake ..
make -j5
sudo make install
```

2) Install GraspIt!

```
git clone git@github.com:graspit-simulator/graspit.git
cd graspit
mkdir build
cd build
ccmake ..
```

Set build tests to true

```
cmake ..
make -j5
```

3) Run the tests

```
cd graspit
export GRASPIT=$PWD
cd graspit/build
./graspit_simple_test
```