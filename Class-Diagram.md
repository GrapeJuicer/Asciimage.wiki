
```mermaid
classDiagram
namespace Brush {
class IFontBrush {
<<interface>>
+FontInfo : SKFontInfo*
+GetStringMap(SKBitmap bitmap, int stringWidth, int stringHeight, SegmentCount seg) string[,]*
}

class BaseGridSegmentedFontBrush {
<<abstract>>
+BaseGridSegmentedFontBrush(SKFont font, Dictionary&lt;SegmentCount, CharacterAreaMap&gt; characterAreas, SKSize? characterRatio = null)
+BaseGridSegmentedFontBrush(string fontFamily, Dictionary&lt;SegmentCount, CharacterAreaMap&gt; characterAreas, SKSize? characterRatio = null)
+BaseGridSegmentedFontBrush(SKTypeface fontFace, Dictionary&lt;SegmentCount, CharacterAreaMap&gt; characterAreas, SKSize? characterRatio = null)
+FontInfo : SKFontInfo
+GetStringMap(SKBitmap bitmap, int stringWidth, int stringHeight, SegmentCount seg) string[,]
+CharacterAreas : Dictionary&lt;SegmentCount, CharacterAreaMap&gt;
+CharacterRatio : SKSize
# GetSegmentCharacter(SKBitmap bitmap, SKRectI rect, SegmentCount seg) string
# ConvertToGridSegmentedSize(SKBitmap bitmap, int width, int height, out int gridSegmentWidth, out int gridSegmentHeight) void
}

class SegmentCount {
<<struct>>
+Vertical : int
+Horizontal : int
+ToString() string
+OneByOne : SegmentCount$
+TwoByOne : SegmentCount$
+TwoByTwo : SegmentCount$
+FourByTwo : SegmentCount$
+FourByFour : SegmentCount$
}

class CharacterAreaMap {
+SegmentSize : SegmentCount
+AbsoluteAreaMap : Dictionary&lt;string, double[,]&gt;
+RelativeAreaMap : Dictionary&lt;string, double[,]&gt;
+CharacterAreaMap(SegmentCount segmentSize, Dictionary&lt;string, double[,]&gt; absoluteAreaMap)
+CharacterAreaMap(SegmentCount segmentSize, Dictionary&lt;string, double[,]&gt; absoluteAreaMap, double[,]&gt; relativeAreaMap)
+CalculateRelativeAreaMap(Dictionary&lt;string, double[,]&gt; abnsoluteAreaMap) Dictionary&lt;string, double[,]&gt;$
}

class GridSegmentedFontBrush {
+GridSegmentedFontBrush(string fontFamily, IEnumerable&lt;char&gt; characters, IEnumerable&lt;SegmentCount&gt;? segmentSizes = null)
+GridSegmentedFontBrush(string fontFamily, IEnumerable&lt;string&gt; characters, IEnumerable&lt;SegmentCount&gt;? segmentSizes = null)
+GridSegmentedFontBrush(SKTypeface fontFace, IEnumerable&lt;string&gt; characters, IEnumerable&lt;SegmentCount&gt;? segmentSizes = null)
+GridSegmentedFontBrush(SKFont font, IEnumerable&lt;string&gt; characters, IEnumerable&lt;SegmentCount&gt;? segmentSizes = null)
-CalculateSegmentArea(SKBitmap bitmap, SegmentCount segmentSize) double[,]$
-GetSegmentMeanColorDepth(SKBitmap bitmap, int xMin, int xMax, int yMin, int yMax) double$
#GetSegmentCharacter(SKBitmap bitmap, SKRectI rect, SegmentCount seg) string
}

class SixelFontBrush {
<<TBD>>
+SixelFontBrush(...)
+FontInfo : SKFontInfo
+GetStringMap(SKBitmap bitmap, int stringWidth, int stringHeight, SegmentCount seg) string[,]
}

}

namespace Core {
  class Asciimage {
    <<static>>
    +Generate(SKBitmap bitmap, IFontBrush brush, SegmentCount count, AsciimageConfig config) AsciiMat$
    -BinarizeImage(SKBitmap image, byte threshold) void$
    -GrayscaleImage(SKBitmap image) void$
  }
  class AsciiMat {
    +Width : int
    +Height : int
    +Ascii : string[,]
    +AsciiMat(string[,] mat, ConsoleColor[,]? foregroundColorMap = null, ConsoleColor[,]? backgroundColorMap = null)
    +ToString() string
  }
}

direction BT
IFontBrush <|.. BaseGridSegmentedFontBrush
SegmentCount "*" <-- "1" BaseGridSegmentedFontBrush
CharacterAreaMap "*" <-- "1" BaseGridSegmentedFontBrush
SegmentCount "1" <-- "1" CharacterAreaMap
BaseGridSegmentedFontBrush <|-- GridSegmentedFontBrush
IFontBrush <|.. SixelFontBrush
IFontBrush <.. Asciimage

```