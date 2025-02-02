
```mermaid
classDiagram
namespace Brush {
class IFontBrush {
<<interface>>
+FontInfo : SKFontInfo*
+GetLineString(SKBitmap bitmap, SKRect area) string*
}

class BaseGridSegmentedFontBrush {
<<abstract>>
+BaseGridSegmentedFontBrush(SKFont font, Dictionary&lt;SegmentCount, CharacterAreaMap&gt; characterAreas, SKSize? characterRatio = null)
+FontInfo : SKFontInfo
+GetLineString() string
+CharacterAreas : Dictionary&lt;SegmentCount, CharacterAreaMap&gt;
+CharacterRatio : SKSize
+GetSegmentCharacter() string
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
+CalculateRelativeAreaMap(Dictionary&lt;string, double[,]&gt; abnsoluteAreaMap) Dictionary&lt;string, double[,]&gt;$
}
class GridSegmentedFontBrush {
+GridSegmentedFontBrush(SKFont font, IEnumerable&lt;string&gt; characters, IEnumerable&lt;SegmentCount&gt;? segmentSizes = null)
-CalculateSegmentArea(SKBitmap bitmap, SegmentCount segmentSize) double[,]
}
class SixelFontBrush {
+SixelFontBrush()
+FontInfo : SKFontInfo
+GetLineString() string
}
}

namespace Core {
  class Asciimage {
    <<static>>
    +Generate(SKBitmap bitmap, IFontBrush brush, SegmentCount count, AsciimageConfig config) AsciiMat$
    +Generate(SKBitmap bitmap, IFontBrush brush, AsciimageConfig config) AsciiMat$
  }
  class AsciiMat {
    +Width : int
    +Height : int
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