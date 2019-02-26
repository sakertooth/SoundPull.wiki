* SoundPull is meant to be very straight forward, in that it doesn't need much to get data from SoundCloud. SoundPull may change drastically as SoundCloud is supposedly going through reworking its API due to the multiple requests it receives from its registered applications.

* To get started, you want to make a new instance of a SoundPullSession with the parameters being the client id of your application.

```c#
SoundPullSession s = new SoundPullSession("[your_client_id]");
Console.WriteLine(s.GetTrack("tracks user permalink", "tracks permalink").title); //this prints out the tracks title.
``` 