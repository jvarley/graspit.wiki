In order to use Bullet 2.83.7 with GraspIt! please run the following:

1) Install bullet
```
git clone git@github.com:bulletphysics/bullet3.git
cd bullet3 
git checkout 2.83.7
mkdir build
cd build
```
```
ccmake ..
```
Set BUILD_SHARED_LIBS to ON

```
cmake ..
make -j5
sudo make install
```

2) Download GraspIt!
```
git clone https://github.com/graspit-simulator/graspit.git
cd graspit
```

3) Configure GraspIt!
```
cd graspit/build
ccmake ..
```
set DYNAMICS_ENGINE to be BULLET_DYNAMICS

4) Build GraspIt!
```
cd graspit/build
cmake ..
make -j5
```

5) Run GraspIt!
```
export GRASPIT=~/graspit
./bin/graspit
```
