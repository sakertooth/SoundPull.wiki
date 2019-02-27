# Playlists
* In SoundPull, you can also retrieve playlists and get all the tracks in them. 

```c#
SoundCloudPlaylist playlist = s.GetPlaylist("", "");
Console.WriteLine(playlist.tracks[0].title); //gets the first track in the playlist and prints out its title.
```
## Notice
* Please note that when dealing with playlists (usually >100), it can cause issues, most commonly a 500 server error.