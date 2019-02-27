# Basics
* To retrieve users cannot get any simpler.

```c#
SoundCloudUser user = s.GetUser("swaylonights");
Console.WriteLine(user.followers_count); //gets the number of followers the user has
```