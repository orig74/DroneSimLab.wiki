### compiling the project
I was unable to add c++ classes to the editor and the only thing that worked was 
to download (inside the unreal docker) vscode use it for the compilation

download from  [https://code.visualstudio.com/download](https://code.visualstudio.com/download)
```
copy to container using the shared library project_files
sudo dpkg -i vscode.deb
sudo apt install ./vscode.deb
sudo apt --fix-broken install
```
### compiling the project -update (found the right command line tool).
```
Engine/Build/BatchFiles/Linux/Build.sh Ocean3 Linux Development /project_files/Ocean3/Ocean3.uproject -waitmutex
```

set default game mode to rendertotexture_game

names of actors are referenced by ID, you can find the id by hovering on the actor and see the tooltip
then:

1. run vscode (by typing `code --no-sandbox` not vscode)
2. open the vscode workspace from the Ocean2 unreal project.
3. hit ctrl-shift-b
4. choose Ocean2Editor Linux Development Build Ocean2

if you get errors regarding setting version open the files and comment out:
DefaultBuildSettings = BuildSettingsVersion.V2;


### build pack game
In order to get symbols in the game file I had to do the following:
1. in UE4Editor project settings mark "Include Debug files"
2. pack the game for Linux
3. add symbols to the binary file (using eu-unstrip from elfutils)
```
Ocean2/Binaries/Linux$ eu-unstrip -o Ocean2.un Ocean2 Ocean2.debug
Ocean2/Binaries/Linux$ mv Ocean2.un Ocean2
```

```