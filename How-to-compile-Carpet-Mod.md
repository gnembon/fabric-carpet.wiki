# How to make a Fabric Carpet .jar file from the source

The reason you might want to do this is so that you can get the .jar file with the most recent additions/updates.

1) Clone the branch you want to make a .jar file of onto your pc. If you are on 1.15.2, that is the master branch, for the latest 1.16 version go to the 1.16 branch and clone it as a .zip file.
2) Open the zip file and extract its contents
3) Run the task `gradlew remapJar` in the directory with all the extracted files
4) The generated .jar file should be in `fabric-carpet\build\libs`. In it you will see two files:
![image](https://i.imgur.com/lFne1mI.png)
5) Copy the file without the -dev suffix into your mods folder, it will work!