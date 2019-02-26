* SoundPull is meant to be very straight forward, in that it doesn't need much to get data from SoundCloud. To get started, you want to make a new instance of a SoundPullSession with the parameters being the client id of your application. SoundPullSession may change as SoundCloud is supposedly going through reworks due to the multiple request it receives from its registered applications.

```c#
SoundPullSession s = new SoundPullSession("[your_client_id]");
Console.WriteLine(s.GetTrack("tracks user permalink", "tracks permalink).title); //this prints out the tracks title.
``` 