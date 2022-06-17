# Set Playback State

Sets the playback state of the player.
### Parameters

|Box Name       |Type    |required?|Description          |
|---------------|--------|---------|---------------------|
| Playstate | _Dropdown_| ✔ | The playstate you wish to set.<br><br>**Playstates:**<br>Play, Next, Previous, Stop, Pause, and Random|

# Set Playback Mode

Sets the playback mode of the player.
### Parameters

|Box Name       |Type    |required?|Description          |
|---------------|--------|---------|---------------------|
| Playback Mode| _Dropdown_| ✔ | The playback mode you wish to set.<br><br>**Playback Modes:**<br>Default, Repeat (Playlist), Repeat (Track), Random, Shuffle (Tracks), Shuffle (Albums), and Shuffle (Folders)|

# Set Song

Sets the song for the player.
### Parameters

|Box Name       |Type    |required?|Description          |
|---------------|--------|---------|---------------------|
|playlistID/index|_string_|✔| The Playlist ID or index of the playlist you wish to play a song from.|
|Song Index|_string_|✔| The index of the song you wish to play |

# Get Current Song Info

Gets the current set/playing song info from the player.
### Parameters

|Box Name       |Type    |required?|Description          |
|---------------|--------|---------|---------------------|
|Save Object Variable|_string_|✔| The Object Variable you wish to save to.|
| Columns | _string (special syntax)_ | ✔ | A comma delimited list of column data to return (e.g. "%artist%,%title%")<br /><br />you may also not use colons, however, everything returns in one line which is not ideal.|

WIP

|Value|Type|Description|
|-|-|-|
|`.playlists[]`|_Array_|Array containing objects of each playlist|
|`.playlists[0-?]`|_Object_|Object containing arrays of each playlist|
|`.playlists[0-?].id`|_string_|Playlist's ID|
|`.playlists[0-?].index`|_int_|Playlist's index (position) in list |
|`.playlists[0-?].isCurrent`|_boolean_|Returns true if playlist is currently selected|
|`.playlists[0-?].itemCount`|_int_|Number of songs inside playlist|
|`.playlists[0-?].title`|_string_|Title of playlist|

### Example 📝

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
