Request for Lot Data Returns:
```
{
    "lastUpdated": string, // timestamp when database was refreshed
    "lots": [
        {
            "name": string,
            "location": string,
            "capacity": int,
            "percentFull": double, // interval [0,1]
            "permits": string[], // myClemson codes (ex. "C", "RE", etc)
            "attributes": string[], // myClemson codes (ex. "A", "EVC", "LEV")
            "imageFilename": string,
            "isStatusLive": boolean,
            "status": string,
            "mapUrl": string,
            "forecast": double[24], // doubles on interval [0,1]
            "livePoint": {
                "hourIndex": int, // corresponds to index of forecast [0,23]
                "percent": double // interval [0,1]
            }
        }
    ]
}
```