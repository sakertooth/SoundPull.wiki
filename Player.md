# Basics
* The SoundCloudPlayer class houses all the functions you need to start streaming songs from SoundCloud. It uses NAudio and has layed out methods for you to you at your disposal.

* Some of which are ```Play()```, ```Pause()```, ```SetVolume()```, ```GetVolume()```, ```Next()```, ```Previous()```. 

* There is also ```SetTrack(track)``` and ```SetPlaylist(playlist)``` which overwrites the current track or playlist and replaces it with the new one, as well as others.

# The Player
* To begin using the player, you need to tell it if it's playing a single track or a playlist. It also needs your Client ID so you can just retrieve that from your SoundPullSession.

```c#
SoundCloud track = s.GetTrack("swaylonights", "desertflower");
SoundCloudPlayer player = new SoundCloudPlayer(track, s.client_ID);

player.Play() //begins to play the track
```

