## Get Playlists

Returns an array of objects containing data of playlist(s).
### Parameters

|Box Name       |Type    |required?|Description          |
|---------------|--------|---------|---------------------|
| Save Object Variable | _string_| ✔ | Variable name to save the returned object to. |

### Responses

|Value|Type|Description|
|-|-|-|
|`.playlists[]`|_Array_|Array containing objects of each playlist|
|`.playlists[0-?]`|_Object_|Object containing arrays of each playlist|
|`.playlists[0-?].id`|_string_|Playlist's ID|
|`.playlists[0-?].index`|_int_|Playlist's index (position) in list |
|`.playlists[0-?].isCurrent`|_boolean_|Returns true if playlist is currently selected|
|`.playlists[0-?].itemCount`|_int_|Number of songs inside playlist|
|`.playlists[0-?].title`|_string_|Title of playlist|

### Example Response

```JSON
{
  "playlists": [
    {
      "id": "p22",
      "index": 0,
      "isCurrent": true,
      "itemCount": 1871,
      "title": "Stream Playlist",
      "totalTime": 0.0
    },
    {
      "id": "p18",
      "index": 1,
      "isCurrent": false,
      "itemCount": 1,
      "title": "Personal Playlist",
      "totalTime": 0.0
    },
    {
      "id": "p4",
      "index": 2,
      "isCurrent": false,
      "itemCount": 0,
      "title": "Personal Playlist's Personal Playlist",
      "totalTime": 0.0
    }
  ]
}
```

![Example LB](https://i.imgur.com/WT2beFC.gif)

## Get Playlist Songs

Returns an object with an array of objects containing an array of each song's column data (wtf)

|Box Name       |Type    |required?|Description          |
|---------------|--------|---------|---------------------|
| Save Object Variable | _string_| ✔ | Variable name to save the returned object to. |
| Playlist ID | _string_| ✔ | ID of the playlist you wish to retrieve songs from. |
| Offset | _int_| ❌ | Starting index of songs to grab (if you don't want all songs) |
| Count | _int_| ✔ | Total number of songs to grab |
| Columns | _string (special syntax)_ | ✔ | A comma delimited list of column data to return (e.g. "%artist%,%title%")<br /><br />you may also not use colons, however, everything returns in one line which is not ideal.|

ℹ _If the amount of returned songs is huge, browsing it in the variable viewer can effectively *softlock* the application! please refer to the documentation to avoid using the variable viewer for massive amounts of returned songs!_

### Responses

|Value|Type|Description|
|-|-|-|
|`.offset`|_int_|Returns the provided offset|
|`.totalCount`|_int_|Returns the total amount of songs inside the playlist (not using offset)
|`.items[]`|Array| An Array of song objects using offset and count.|
|`.items[0-?]`|Object| Container to hold `columns[]` array.|
|`.items[0-?].columns[]`|Array| Array of column data requested|
|`.items[0-?].columns[0-?]`|Array| column data is in order of provided pattern. Depending on how many comma delimited entries, this array can have multiple entries. <br /><br /> e.g. %album%,%title%,%length% => columns[0],columns[1],columns[2]|

### Example Response

Input Parameters:

|Box Name       | Value |
|---------------|--------|
| Save Object Variable | ababaa|
| Playlist ID | p18 |
| Offset | 0 |
| Count | 4 |
|columns|%artist%,%title%|

Output:
```JSONC
{
  "ababaa": { //Object Variable Name
    "items": [
      {
        "columns": ["Vansire", "A Long Drive Back"] //%artist%,%title%
      },
      {
        "columns": ["Röyksopp", "Remind Me (someone else's radio remix)"]
      },
      {
        "columns": ["Clario", "4Ever"]
      },
      {
        "columns": ["Joji", "Gimme Love"]
      }
    ],
    "offset": 0,
    "totalCount": 4
  }
}


![Example LB](https://i.imgur.com/WT2beFC.gif)
```

