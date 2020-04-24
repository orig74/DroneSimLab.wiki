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
