To update unreal engine 4 to the latest release version used by DroneSimLab:  

```
cd  <your dronesimlab path>/dockers/unreal_engine_4  
./stop.sh
rm ure4.tgz
cd <your dronesimlab path>
docker rmi unreal_engine_4
./build.py
```

if the build fails run it again with 

```
cd dockers/unreal_engine_4 && ../build --nocache
```

Running the new image:

```
cd <your dronesimlab path>/dockers/unreal_engine_4
PROJECT_FILES_DIR=<your host project file dir (absolute path)> ./run_image.sh
exit
```

Updating your project from the previous version:

```
cd <your dronesimlab path>/dockers/unreal_engine_4
./attach.sh
cd /project_files/<your project name>
./build.sh
```


to update the git version of the DroneSimlab with a different branch of the unreal engine 4:

```
cd  <your dronesimlab path>/dockers/unreal_engine_4  
cd  UnrealEngine
git checkout -- .
git pull
git checkout release #or any other branch you want
git add dockers/unreal_engine_4/UnrealEngine
git commit -m"updating unreal engine 4 submodule"
```