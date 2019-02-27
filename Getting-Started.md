# Getting Started
* To get started, you want to make a new instance of a SoundPullSession with the parameters being the client id of your application.

```c#
SoundPullSession s = new SoundPullSession("[your_client_id]");
Console.WriteLine(s.GetTrack("tracks user permalink", "tracks permalink").title); //this prints out the tracks title.
``` 