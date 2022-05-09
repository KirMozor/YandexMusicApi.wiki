Allows you to get userid tracked tracks

Example:

```
using System;
using YandexMusicApi;

namespace ConsoleApp1
{
    class Program
    {
        static void Main(string[] args)
        {
            
            Console.WriteLine(Track.GetLikesTrack("541320800"));
        }
    }
}
```