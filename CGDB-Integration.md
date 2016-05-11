We are hosting a version of the CGDB at Columbia, feel free to connect to it in order to browse the database.  Unfortunately mainline GraspIt! does not currently work with the version of cgdb we are running.  In order for it to run, please do the following.

**Download:**
```
git clone git@github.com:jaredweiss/graspit.git
cd graspit
git checkout cgdb_fix
```
Also download psb following the instructions here:

http://www.cs.columbia.edu/~cmatei/graspit/html-manual/graspit-manual_16.html#id3


**Build:**

go into graspit.pro and uncomment the cgdb line.

```
qmake-qt4 graspit.pro
make -j5

export GRASPIT=$PWD
export CGDB_MODEL_ROOT = Wherever you downloaded psb.

cd $GRASPIT
```

**Run:**
```
./bin/graspit -r Barrett
```
This will startup GraspIt! with a Barrett hand in it.

Now do the following:

1) on the top menu go to Database -> Connect and Browse 

2) click connect

3) load model

4) load grasps
