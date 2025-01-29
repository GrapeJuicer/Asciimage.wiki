
```mermaid
classDiagram
namespace Brush {
class IFB {
<<interface>>
+FontInfo : SKFontInfo*
+Height : int*
+GetLineString() string*
}
class GSFBTemplate {
<<abstract>>
+GSFBTemplate(SKFont font, Dictionary&lt;SegmentCount, CharacterAreaMap&gt; characterAreas, SKSize? characterRatio = null)
+FontInfo : SKFontInfo
+GetLineString() string
+CharacterAreas : Dictionary<SegmentCount, CharacterAreaMap>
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
class GSFB {
+GSFB(SKFont font, IEnumerable&lt;string&gt; characters, IEnumerable&lt;SegmentCount&gt;? segmentSizes = null)
-CalculateSegmentArea(SKBitmap bitmap, SegmentCount segmentSize) double[,]
}
class SixelFB {
+SixelFB()
+FontInfo : SKFontInfo
+GetLineString() string
}
}

namespace Core {
  class Asci {
    <<static>>
    +Generate(SKBitmap bitmap, IFB brush, SegmentCount count, AsciCfg config) AsciMat$
    +Generate(SKBitmap bitmap, IFB brush, AsciCfg config) AsciMat$
  }
  class AsciMat {
    +Width : int
    +Height : int
    +ToString() string
  }
}

direction BT
IFB <|.. GSFBTemplate
SegmentCount "*" <-- "1" GSFBTemplate
CharacterAreaMap "*" <-- "1" GSFBTemplate
SegmentCount "1" <-- "1" CharacterAreaMap
GSFBTemplate <|-- GSFB
IFB <|.. SixelFB
IFB <.. Asci

```