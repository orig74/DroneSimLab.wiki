## preparation for running:
Since Vulkan doesn't work in UE4 on Linux yet I followed:

[link](https://forums.unrealengine.com/development-discussion/engine-source-github/1617597-ue4editor-constantly-crashes-and-freezes-using-linux/page3)

in short need to:

In this configuration file

[UE4_InstallPath]/Engine/Config/BaseEngine.ini


Comment out

+TargetedRHIs=SF_VULKAN_SM5

add a semicolon ";" at the beginning of the line.

and then

Remove the semicolon ";" from the beginning of the line

; +TargetedRHIs=GLSL_430

and uncomment it.



### compiling the project
I was unable to add c++ classes to the editor and the only thing that worked was 
to download (inside the unreal docker) vscode use it for the compilation

copy the right link from  [https://code.visualstudio.com/download](https://code.visualstudio.com/download)
```
wget -O out.deb https://go.microsoft.com/fwlink/?LinkID=760868
sudo dpkg -i out.deb
sudo apt install ./out.deb
sudo apt --fix-broken install
```

then:

1. run vscode (by typing code not vscode)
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