## Preparations
* Download [Tiled Map Editor](https://www.mapeditor.org/)
* Download the [tileset](https://github.com/TrutzX/9Nations/blob/master/other/maps/palette.tsx) and the [graphic](https://github.com/TrutzX/9Nations/blob/master/other/maps/palette.png)

## Do
* Open in Tiled the tileset and create a new empty map with the datatyp csv.
Create with Tiled your map. Normally you need 2 layers: 
* one for the base, like water, plains, ...
* and the second for forest, mountains, ...
* Name your bottom layer `0`, your next layer `1` and so on.

## Creating the mod
* Think of a short unique name of your map, without a space, like svenmountain . Everytime when you read <ShortName> please replace it to your unique name, e.g. svenmountain
### 1. Create a empty folder
### 2. Create in the folder a file called files.txt
* Write in the file:
`map=<ShortName>.ini`
### 3. Create the file <ShortName>.ini
* Write in the file:
```[<ShortName>]
name=<Your Map Name> 
author=<YourName>
width=<140>
height=<140>
file=<ShortName>map.ini
```
Explanations:
* **name** = Name of the map. You can use spaces and numbers in you want.
* **author** = Your Name. You can use spaces and numbers in you want. In 0.2e it will not be displayed.
* **width** = How width is your map? In Tiles. If you do not know it: Map>Map Properties>Width. Only Numbers.
* **height** = How height is your map? In Tiles. If you do not know it: Map>Map Properties>Height. Only Numbers.
* **file** = Informations about the details of the map.

### 4. Create the file <ShortName>map.ini
```[Ground]   
layer=2   
format=ground_
```
Explanations:
* **layer** = How many layer, do you use?. Normally its 2. Only Numbers.
* **format** = What is the start of your file

### 5. Add your map
* Select in Tiled > File > Export as > 
* Name it `ground` and format is `CSV`
* Save it in your mod folder

### 6. Add a preview
* Set your zoom level to 25%
* Select in Tiled > File > Export as Image with current level
* Save your image in the folder. Name it `<ShortName>.png`

### 7. Create the mod
* Open your folder. Select every file and create a zip archiv it. Name it `<ShortName>.zip`. Only select the files and not the folder. 

### 8. Uploade your map
* Open https://9nations.mod.io/add and upload your map :)

## additional information
You can find in the repository the [5 example maps](https://github.com/TrutzX/9Nations/tree/master/other/maps).

## Log
This guide was written for the version 0.2e 