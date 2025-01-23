# Data Structures

```
  j@@@@ j@@@@y j@@@@                   @@@@          @@@@r               .@@@@@ggg,                                                                      
  j@@@@ j@@@@} Q@@@}   ____,   ____, _ @@@@ ____     @@@@} ____.__,,     .@@@@W@@@@.____, _   ___,_     __, ____, ____ _,   ____.     ___,_     ____,    
   @@@@ Q@@@@@ @@@@} g@@@@@@@, Q@@@g@@ @@@@ @@@}     @@@@} @@@@@@@@@y    .@@@@|j@@@}Q@@@@@@ j@@@@@@@g  @@@@@@@@@}.@@@@g@} g@@@@@@@, g@@@@@@@y g@@@@@@@y  
   Q@@@!@@@@@@j@@@@`j@@@}.@@@@ Q@@@@@@ @@@@g@@@`     @@@@} @@@@|j@@@@    .@@@@|j@@@}Q@@@@@@ @@@@`Q@@@}j@@@@ @@@@}.@@@@@@}j@@@}j@@@@ @@@@ Q@@@ @@@@ @@@@  
   j@@@g@@@@@@j@@@@ j@@@}.@@@@ Q@@@@[` @@@@@@@}      @@@@} @@@@ j@@@@    .@@@@@@@@@`Q@@@@[`.@@@@ Q@@@}j@@@@ Q@@@}.@@@@[]`Q@@@@@@@@@ Q@@@@g,`` Q@@@@g,``  
   j@@@@@@@j@@g@@@@ j@@@}.@@@@ Q@@@}   @@@@@@@@      @@@@} @@@@ j@@@@    .@@@@[]]]  Q@@@}  .@@@@ Q@@@}j@@@@ Q@@@}.@@@@`  Q@@@[]]]]]  ]M@@@@@g  ]M@@@@@g  
    @@@@@@}j@@@@@@} j@@@}.@@@@ Q@@@}   @@@@j@@@y     @@@@} @@@@ j@@@@    .@@@@|     Q@@@}  .@@@@ Q@@@}j@@@@_@@@@}.@@@@   d@@@} @@@@ gggg]Q@@@ gggg]@@@@. 
    @@@@@@l @@@@@@| j@@@@g@@@@ Q@@@}   @@@@ @@@@     @@@@} @@@@ j@@@@    .@@@@|     Q@@@}   @@@@g@@@@l ]@@@W@@@@}.@@@@   j@@@@g@@@@ Q@@@gg@@@ Q@@@g@@@@  
    dWWWWW  dWWWWW   ]M@@@@Wf  dWWWl   WWWW )WWWl    WWWWl WWWW jWWW$     WWWW|     dWWWl   /]W@@@Wf` j@@@g_@@@@| WWWW    ]MW@@@Wf   ]W@@@@M\  ]W@@@WM\  
                                                                                                       ]W@@@@@W[                                         
```

## Class/Struct Overview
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

### Methods
|Name|Return Type|Description|
|:---|:---|:--|
|Generate(SKBitmap image, IFontBrush brush, SegmentCount seg, AsciimageConfig config)|AsciiMat|Generate ASCII art from image.|

## `ColorMode` Data Structure
```cs
public enum ColorMode
{
    Binary,
    Grayscale,
    Color,
}
```
