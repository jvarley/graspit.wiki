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
set the bash env variable:
```
export BULLET_PHYSICS_SOURCE_DIR=~/bullet3/
```
This environment variable tells GraspIt! where the bullet headers are at.

In graspit.pro change the line
```
CONFIG += graspit_dynamics
```
to 
```
CONFIG += bullet_dynamics
```
GraspIt!'s default dynamics engine does not require outside dependencies but is much slower, and less stable.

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
