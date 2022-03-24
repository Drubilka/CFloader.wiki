
# **CFLoader map creation step by step guide**

## **Table of Contents**  
1. [Requirements](https://github.com/Drubilka/CFloader/wiki/Home/_edit#1-requirements) 
2. [Making a map mod](https://github.com/Drubilka/CFloader/wiki/Home/_edit#2-making-a-map-mod)  
    2.1. [Installing all necessary Unity software](https://github.com/Drubilka/CFloader/wiki/Home/_edit#21-installing-all-necessary-unity-software)   
       2.1.1. [Installing Unity Hub](https://github.com/Drubilka/CFloader/wiki/Home/_edit#211-installing-unity-hub)  
       2.1.2. [Installing Unity v2020.3.2f](https://github.com/Drubilka/CFloader/wiki/Home/_edit#212-installing-unity-v202032f)  
    2.2. [Preparing Unity for map creation](https://github.com/Drubilka/CFloader/wiki/Home/_edit#22-preparing-unity-for-map-creation)<br>
    2.3. [Setting up Unity scene](https://github.com/Drubilka/CFloader/wiki/Home/_edit#23-setting-up-unity-scene)<br>
    2.4. [Importing your map into Unity](https://github.com/Drubilka/CFloader/wiki/Home/_edit#24-importing-your-map-into-unity) <br>
    2.5. [Saving the map prefab](https://github.com/Drubilka/CFloader/wiki/Home/_edit#25-building-the-asset-bundle)<br>
    2.6. [Building the asset bundle](https://github.com/Drubilka/CFloader/wiki/Home/_edit#26-building-the-asset-bundle)<br>
  
## 1. Requirements

For building maps you will need:

- Unity 2020.3.2f
- Any 3d modeling software (blender is used in this guide)

## 2. Making a map mod
### 2.1. Installing all necessary Unity software
### 2.1.1. Installing Unity Hub

Visit the Unity official site: https://unity3d.com/get-unity/download
Select “Download Unity Hub” and start the installer once it finishes download.

![](https://github.com/Drubilka/CFloader/blob/main/images/1.png)

Unity Hub: Setup

Review the license terms and choose install location

![](https://github.com/Drubilka/CFloader/blob/main/images/2.png)  
![](https://github.com/Drubilka/CFloader/blob/main/images/3.png)  
![](https://github.com/Drubilka/CFloader/blob/main/images/4.png)  
![](https://github.com/Drubilka/CFloader/blob/main/images/5.png)  

## 2.1.2. Installing Unity v2020.3.2f

Visit the Unity version archive: https://unity3d.com/get-unity/download/archive

Select “Unity Hub” download icon.

This will download 2020.3.2f

![](https://github.com/Drubilka/CFloader/blob/main/images/6.png)  
![](https://github.com/Drubilka/CFloader/blob/main/images/7.png)  


## 2.2. Preparing Unity for map creation

 Select Projects tab and create new Unity project

![](https://github.com/Drubilka/CFloader/blob/main/images/8.png)  
![](https://github.com/Drubilka/CFloader/blob/main/images/9.png)  

Unity software should launch after selecting Create

Once Unity finishes launch, go to Window>Package Manager

![](https://github.com/Drubilka/CFloader/blob/main/images/10.png)  

Select High Definition RP and press Install

![](https://github.com/Drubilka/CFloader/blob/main/images/11.png)  
![](https://github.com/Drubilka/CFloader/blob/main/images/12.png)  
![](https://github.com/Drubilka/CFloader/blob/main/images/13.png)  

## 2.3. Setting up Unity scene

Delete default camera and directional light in your scene. Create an empty GameObject and name it
ModMapRoot.

![](https://github.com/Drubilka/CFloader/blob/main/images/14.png)

To use your own sky type, fog setting or any other supported graphics/post-processing overrides you need to create sky and fog volume. To create sun light add DirectionalLight. Then drag those on the ModMapRoot object if you want to them it in game (this makes some kino and JGM options unusable). If you want to use Kino or JGM setting but still need some lighting as a reference you can leave DirectionalLight + sky and fog volume outside of the ModMapRoot.

![](https://github.com/Drubilka/CFloader/blob/main/images/15.png)  
![](https://github.com/Drubilka/CFloader/blob/main/images/16.png)  
![](https://github.com/Drubilka/CFloader/blob/main/images/17.png)  

## 2.4. Importing your map into Unity

Drag and Drop the .fbx file and textures file into the Assets path.

Drag and Drop .fbx file into the Unity viewport. Then move it to ModMapRoot.

![](https://github.com/Drubilka/CFloader/blob/main/images/18.png)  

Select the .fbx file and press Extract Materials in the Inspector window

Create new folder for the extracted materials

![](https://github.com/Drubilka/CFloader/blob/main/images/19.png)  
![](https://github.com/Drubilka/CFloader/blob/main/images/20.png)  

Now you can adjust materials of your map.

![](https://github.com/Drubilka/CFloader/blob/main/images/21.png)  

Rename your map object to “road” and make it static

![](https://github.com/Drubilka/CFloader/blob/main/images/22.png)  
![](https://github.com/Drubilka/CFloader/blob/main/images/23.png)  

For every map object with collisions, you need to add mesh collider component

![](https://github.com/Drubilka/CFloader/blob/main/images/24.png)

Create an empty object called spawnpoint and move it to ModMapRoot

![](https://github.com/Drubilka/CFloader/blob/main/images/25.png)

## 2.5. Building the asset bundle

Visit https://github.com/Unity-Technologies/AssetBundles-Browser/releases/

Select the Source code (tar.gz) Download

![](https://github.com/Drubilka/CFloader/blob/main/images/26.png)

Move AssetBundles-Browser-1.7.0.tar.gz into your Unity Assets Folder

![](https://github.com/Drubilka/CFloader/blob/main/images/27.png)

Select Window tab in Unity

Select Package Manager

![](https://github.com/Drubilka/CFloader/blob/main/images/28.png)  
![](https://github.com/Drubilka/CFloader/blob/main/images/29.png)  

After assetbundle browser is installed, you need to create a prefab of your map. Simply drag
ModMapRoot object to assets folder.

![](https://github.com/Drubilka/CFloader/blob/main/images/30.png)

With ModMapRoot prefab selected create a new asset bundle. The name that you choose here will be
used as a map name (You can rename map file later).

![](https://github.com/Drubilka/CFloader/blob/main/images/31.png)  
![](https://github.com/Drubilka/CFloader/blob/main/images/32.png)  

## 2.6. Building the asset bundle

Select the Window Tab

Select AssetBundle Browser

![](https://github.com/Drubilka/CFloader/blob/main/images/33.png)

Build. Open output path by clicking browse. You can change where your map file will be saved if needed.
Press build (on the bottom) to create asset bundle.

![](https://github.com/Drubilka/CFloader/blob/main/images/34.png)


After Unity finished building asset bundle you need to copy map file to zml\mods\CFmaps. Map file
would be named the same as asset bundle created earlier.

![](https://github.com/Drubilka/CFloader/blob/main/images/35.png)

After adding new map file reopen CFmenu. Map lits will be updated

![](https://github.com/Drubilka/CFloader/blob/main/images/36.png)













