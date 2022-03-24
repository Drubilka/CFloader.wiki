
# **CFLoader map creation step by step guide**

## **Table of Contents**

```
1. Requirements
2. Making a map mod
    2.1. Installing all necessary Unity software
       2.1.1. Installing Unity Hub
       2.1.2. Installing Unity v2020.3.2f
    2.2. Preparing Unity for map creation
    2.3. Setting up Unity scene
    2.4. Importing your map into Unity
    2.5. Saving the map prefab
    2.6. Building the asset bundle
```
## 1. Requirements

For building maps you will need:

- Unity 2020.3.2f
- Any 3d modeling software (blender is used in this guide)

## 2. Making a map mod
## 2.1. Installing all necessary Unity software
## 2.1.1. Installing Unity Hub

Visit the Unity official site: https://unity3d.com/get-unity/download
Select “Download Unity Hub” and start the installer once it finishes download.

![](https://drive.google.com/file/d/162FC1vnwtHq_-4vGnQPNXHO3_qy4dcrM/view?usp=sharing)

Unity Hub: Setup

Review the license terms and choose install location



## 2.1.2. Installing Unity v2020.3.2f

Visit the Unity version archive: https://unity3d.com/get-unity/download/archive

Select “Unity Hub” download icon.

This will download 2020.3.2f


## 2.2. Preparing Unity for map creation

 Select Projects tab and create new Unity project


Unity software should launch after selecting Create

Once Unity finishes launch, go to Window>Package Manager


Select High Definition RP and press Install

## 2.3. Setting up Unity scene

Delete default camera and directional light in your scene. Create an empty GameObject and name it
ModMapRoot.

To use your own sky type, fog setting or any other supported graphics/post-processing overrides you need
to create sky and fog volume. To create sun light add DirectionalLight. Then drag those on the
ModMapRoot object if you want to them it in game (this makes some kino and JGM options unusable). If


you want to use Kino or JGM setting but still need some lighting as a reference you can leave
DirectionalLight + sky and fog volume outside of the ModMapRoot.


## 2.4. Importing your map into Unity

Drag and Drop the .fbx file and textures file into the Assets path.

Drag and Drop .fbx file into the Unity viewport. Then move it to ModMapRoot.

Select the .fbx file and press Extract Materials in the Inspector window

Create new folder for the extracted materials

Now you can adjust materials of your map.

Rename your map object to “road” and make it static

For every map object with collisions, you need to add mesh collider component

Create an empty object called spawnpoint and move it to ModMapRoot

## 2.5. Building the asset bundle

Visit https://github.com/Unity-Technologies/AssetBundles-Browser/releases/

Select the Source code (tar.gz) Download

Move AssetBundles-Browser-1.7.0.tar.gz into your Unity Assets Folder

Select Window tab in Unity

Select Package Manager

After assetbundle browser is installed, you need to create a prefab of your map. Simply drag
ModMapRoot object to assets folder.

With ModMapRoot prefab selected create a new asset bundle. The name that you choose here will be
used as a map name (You can rename map file later).

## 2.6. Building the asset bundle

Select the Window Tab

Select AssetBundle Browser

Build. Open output path by clicking browse. You can change where your map file will be saved if needed.
Press build (on the bottom) to create asset bundle.


After Unity finished building asset bundle you need to copy map file to zml\mods\CFmaps. Map file
would be named the same as asset bundle created earlier.

After adding new map file reopen CFmenu. Map lits will be updated













