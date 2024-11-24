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