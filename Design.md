**_WIP_**


# Process flow
```mermaid
graph TB

Begin((start))
End((end))
GetImage[Get image from input]
GetSize["Get width or height from input option (default: height=10)"]
Split[Split image to match width/height]
ForEachArea{Loop each area}
ToChar[Get similar character]
CacheChar[Cache character]
Return[Return characters and size info]
Begin-->GetImage-->GetSize-->Split-->ForEachArea
ForEachArea-->|Loop|ToChar-->CacheChar-->ForEachArea-->|End loop|Return-->End
```

# Data Structures

## Overview
* `AsciiMat` class: Class to store ASCII art data generated from image.
* `Asciimage` class: Class to store source image and convert image to ASCII art data.

## `AsciiMat` Data Structure
### Members
|Name|Type|Description|
|:---|:---|:--|
|`Width`|`int`|ASCII art character width. (>=1)|
|`Height`|`int`|ASCII art character height. (>=1)|
|`Characters`|`string`|Character used to generate ASCII art.<br>`null` means all characters are used.|
|`Ascii`|`List<string>`|Generated ASCII art.|

### Methods
|Name|Return Type|Description|
|:---|:---|:--|
|AsciiMat(List<string>)|Constructor|`AsciiMat` constructor. List must have same length strings.|
|`ToString()`|`string`|Return ASCII art as `string`.<br>Same as `Ascii` member joined with `'\n'`.|
|`ToString(string s)`<br>`ToString(char c)`|`string`|Return ASCII art as `string`.<br>Same as `Ascii` member joined with `s`/`c` argument.|
|`AsciiMat[int row, int column]`|`char`|Retrurn specified position character.|

## `Asciimage` Data Structure
### Members
|Name|Type|Description|
|:---|:---|:--|
|`Mat`|`OpenCvSharp.Mat`|image data.|

### Methods
|Name|Return Type|Description|
|:---|:---|:--|
|AsciiMat(OpenCvSharp.Mat)|Constructor|`AsciiMat` constructor. List must have same length strings.|
|Generate(int width, int height, string characters, ColorMode colorMode)|AsciiMat|Generate ASCII art from image given in constructor.|

## `ColorMode` Data Structure
```cs
public enum ColorMode
{
    Monochrome,
    Grayscale,
    Color,
}
```
