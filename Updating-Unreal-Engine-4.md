To update unreal engine 4:  

```
cd  <your dronesimlab path>/dockers/unreal_engine_4  
rm ure4.tgzgit strash
cd  UnrealEngine
git checkout -- .
git pull
cd ..
../build
```