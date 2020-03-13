Your save files are located at `Steam/userdata/<your id>/1110070/remote`

# File Format

The save files are stored in `.sav` files. These are basically zip files that have been renamed. You can simply open them with 7zip or winrar and extract them.

Your save file will extract to 4 files:
- analytics.json
- gcstats.sqlite
- metadata.json
- worldstate.bin

## analytics.json

This file holds all kinds of information about what you did in your save. Currently it stores this information:
- `BuildablePlaced` -- information about which items you built
- `EmployeeHired` -- these seem to be timestamps for when you hired new employees
- `ModulesSold` -- which modules you sold
- `ProductsSold` -- which products you sold
- `ResearchFinished` -- which research items you finished

sample:
```json
{
    "BuildablePlaced":[
        {
            "Amount":1,
            "AtTime":95.190944,
            "ID":23
        }
    ],
    "EmployeeHired":[
        245.661522,
        261.048422,
    ],
    "ModulesSold":[
        {
            "Amount": 2,
            "AtTime": 105.012959,
            "ID": 181
        }
    ],
    "ProductsSold":[
        {
            "Amount":3,
            "AtTime":420.01797899999997,
            "ID":149
        }
    ],
    "ResearchFinished":[
        {
            "Amount":1,
            "AtTime":1003.618348,
            "ID":65
        }
    ]
}
```

## gcstats.sqlite

This file is a SQLite database file. What this file precisely stores is currently unclear.

A useful tool that you can use to see what the file contains is "DB Browser for SQLite" which you can download here: https://sqlitebrowser.org/dl/

## metadata.json

This file holds some general metadata about the savegame. Namely:
- `activeMods` -- a list of all the (lua) mods that you had active during this save.
- `daysPlayed` -- the number of in-game days that you have played in total
- `saveTimePoint` -- from the looks of it, this seems to be a UTC timestamp of when the game was saved.
- `savegameVersion` -- in all my testing so far this number has always been 1, so I'm unsure as to what purpose this serves. Maybe it's the version of the game in which the save was created.
- `secondsSinceStart` -- the amount of seconds that you have played this save.

> a note on `activeMods`: the gamemode that you are playing in is considered a mod. That's why there will always be at least one entry in the list. Usually it will be something along the lines of "base/freeplay" or "base/campaign/lvlx"

sample:
```json
{
    "activeMods": [
        "base/freeplay"
    ],
    "daysPlayed": 98.3398666381836,
    "saveTimePoint": 1583929959,
    "savegameVersion": 1,
    "secondsSinceStart": 1475.098043
}
```

## worldstate.bin

The file format of this binary file is currently unknown.

My assumption so far is that it stores all the data about your company, like which objects are where, how much of each item are in the shelves and so forth.

***

###### This file will get updated if/when more information is available.
