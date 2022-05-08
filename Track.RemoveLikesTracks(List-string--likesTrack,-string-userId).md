Allows you to remove the tracks from your favorite. Token is required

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
            Token.token = "YourToken";
            
            List<string> likesTrack = new List<string>();
            
            likesTrack.Add("7019818");
            likesTrack.Add("29238706");
            
            Console.WriteLine(Track.RemoveLikesTracks(likesTrack, "56455343454")); // Your user id
        }
    }
}
```