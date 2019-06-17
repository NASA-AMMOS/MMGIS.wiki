## /config JSON
```javascript
{
    "dem": "Data/dem.tif",
    "axes": "XYZ",
    "multiplyelev": -1
}
```
**Mandatory**  
* `dem`: Path to a digital elevation model relative to the mission's folder `Missions/<mission>/`.  

*Optional*  
* `axes`: If set to "XYZ", the measure tool will look at and expect the dem to have three bands where the first band is X, the second Y and the last Z.  
* `multiplyelev`: Number to multiply each elevation value by. For example: -1 would invert the generated profile which is useful when using a dem with a -z coordinate system.
