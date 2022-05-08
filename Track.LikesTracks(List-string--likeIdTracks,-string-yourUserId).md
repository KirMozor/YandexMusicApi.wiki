Allows you to like the track list. Required token

Example:

```
using System;
using System.Collections.Generic;
using YandexMusicApi;

namespace ConsoleApp1
{
    class Program
    {
        static void Main(string[] args)
        {
            Token.token = "YOURTOKEN";
            List<string> likeIdTracks = new List<string>();
            
            likeIdTracks.Add("37865998");
            likeIdTracks.Add("89586227");
            likeIdTracks.Add("17926293");

            Console.WriteLine(Track.LikesTracks(likeIdTracks, "yourUserId"));
        }
    }
}
```