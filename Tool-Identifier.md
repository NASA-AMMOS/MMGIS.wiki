## /config JSON
```javascript
{
    "<Layer Name>": {
        "url": "Layers/Slope/D_LRGBG0004_ILT010060ORRAS_T2MMORT5M1_geo.tif",
        "bands": 3,
        "sigfigs": 0,
        "unit": "&deg;"
    },
    "<Another Layer Name": {
        "url": "Layers/Elevation/D_L000G0004_DEM010060ORRAS_T2MMORT5M1_geo.tif",
        "bands": 3,
        "sigfigs": 3,
        "unit": "m",
        "units": [
            "m",
            "cm",
            "km"
        ]
    },
    {...}
}
```
**Mandatory**  
* `url`: Path to a data tif to read values from relative to the mission's folder `Missions/<mission>/`.   

*Optional*  
* `bands`:   
* `sigfigs`:   
* `unit`:  
* `units`: Matches bands in order.  