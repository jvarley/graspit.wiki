In order to use Bullet with GraspIt! please run the following:

1) Install bullet
```
git clone git@github.com:bulletphysics/bullet3.git
cd bullet3 
mkdir build
cd build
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
set the bash env variable:
```
export BULLET_PHYSICS_SOURCE_DIR=~/bullet3/
```

In graspit.pro change the line
```
CONFIG += graspit_dynamics
```
to 
```
CONFIG += bullet_dynamics
```

4) Build GraspIt!
```
qmake graspit.pro or qmake-qt4 graspit.pro
make -j5
```

5) Run GraspIt!
```
export GRASPIT=~/graspit
./bin/graspit
```
