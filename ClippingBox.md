![Status = Released](https://img.shields.io/badge/Status-Released-green?style=for-the-badge&logoColor=white&logo=Statuspal)
![Bugs = Not Found](https://img.shields.io/badge/Bugs-Not%20found-green?style=for-the-badge&logoColor=white&logo=OpenBugBounty)
![Version = 1.0.0](https://img.shields.io/badge/Version-1.0.0-informational?style=for-the-badge&logoColor=white&logo=Verizon)
![Author = cgburgos](https://img.shields.io/badge/Author-cgburgos-informational?style=for-the-badge&logoColor=white&logo=Anchor)

## Description

> The `ClippingBox` commands creates a box composed by clippingPlanes grouped. It can create a bounding box of the objects selected or it can be manually added with specific size.

## Inputs

1. **Origin Point** _(Internal/Optional)_: A point as the origin (centroid of the box) for the ClippingBox in Manual mode
2. **Boundary Objects** _(Internal/Optional)_: A collection of objects that the will be inside the ClippingBox

## Options

- **Method** `(Manual/ObjectBounding)`: `Manual` mode will allow the user to pick an origin point and a set of measures (height, width, depth) that will create a ClippingBox out of that origin and measures. The `ObjectBounding` method will create a box aligned to the WorldPlane that contains all the selected elements.

## Step by step

1. Run the command `ClippingBox`.
2. Select the ClippingBox method.
3. If `Manual` is selected:
   1. An origin point will be requested. The origin will be used as centroid of the bounding box.
   2. A PropertyBox will show where it will ask for the Height, Width and Depth of the bounding Box.
   3. The output will be a group of planes on the active layer with the size that the user input.
4. If `ObjectBounding` is selected:
   1. A collection of objects must be selected to serve as the bounding objects.
   2. The output will be a group of planes on the active layer with bounding all the objects selected by the user.

## Video

<!-- VIDEO PENDIENTE -->

<a href="https://www.youtube.com/watch?feature=player_embedded&v=B3U8UYqORvY
" target="_blank"><img src="./res/timg/ClippingBox.png"
alt="IMAGE ALT TEXT HERE"  height="500" /></a>

## Observations

-A more specific data validation input is being considered

<!-- CHECK IF ITS POSSIBLE TO INTEGRATE GITHUB BUGS INTO THIS FORM -->

## Rhino Compatibility

![Rhino = 5](https://img.shields.io/badge/-5-inactive?style=for-the-badge&logoColor=white&logo=Rhinoceros)
![Rhino = 6](https://img.shields.io/badge/-6-green?style=for-the-badge&logoColor=white&logo=Rhinoceros)
![Rhino = 7](https://img.shields.io/badge/-7-green?style=for-the-badge&logoColor=white&logo=Rhinoceros)
![Rhino = 8](https://img.shields.io/badge/-8-yellow?style=for-the-badge&logoColor=white&logo=Rhinoceros)

---
