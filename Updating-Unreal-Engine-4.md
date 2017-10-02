To update unreal engine 4 to the latest release version:  

```
cd  <your dronesimlab path>/dockers/unreal_engine_4  
./stop.sh
rm ure4.tgz
cd  UnrealEngine
git checkout -- .
git pull
git checkout release
cd <your dronesimlab path>
docker rmi unreal_engine_4
./build.py
```

if the build fails run it again with 

```
cd dockers/unreal_engine_4 && ../build --nocache
```

to update the git version of the DroneSimlab Reop:

```
git add dockers/unreal_engine_4/UnrealEngine
git commit -m"updating unreal engine 4 submodule"
```