# Tracks
* SoundPull is able to pull tracks and get almost all the information from them, including its title, reposts count, if you can comment on it or not, etc.

* Assuming you made your SoundPullSession already, you can get a track if you have the user who made it and there name (not their display name!), and the tracks name (once again, not its display name!).

```c#
string title = s.GetTrack("swaylonights", "desertflower").title; //gets the tracks display title
``` 