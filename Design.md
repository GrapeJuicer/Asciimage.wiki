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
* `Asciimage` class: Class to store ASCII art data generated from image.
* `AsciiConverter` class: Class to convert image to ASCII art data.

## `Asciimage` Data Structure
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
|`ToList()`|`List<string>`|Return ASCII art as `List<string>`.<br>Same as getting `Ascii` member.|
|`ToString()`|`string`|Return ASCII art as `string`.<br>Same as `Ascii` member joined with `'\n'`.|
|`ToString(string separator)`<br>`ToString(char separator)`|`string`|Return ASCII art as `string`.<br>Same as `Ascii` member joined with `separator` argument.|

## `AsciiConverter` Data Structure

### Members

### Methods
