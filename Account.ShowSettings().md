Gives you account settings

Examples:

```
using YandexMusicApi;
using System;

namespace ConsoleApp1
{
    class Program
    {
        static void Main(string[] args)
        {
            Token.token = "YOURTOKEN";
            Console.WriteLine(Account.ShowSettings());
        }
    }
}
```

Examples:

```
using YandexMusicApi;
using System;

namespace ConsoleApp1
{
    class Program
    {
        static void Main(string[] args)
        {
            Token.GetToken("YOURLOGIN", "YOURPASSWORD");
            Console.WriteLine(Account.ShowSettings());
        }
    }
}
```

Output:

```
{
  "invocationInfo": {
    "req-id": "56534645453763473473475",
    "hostname": "music-stable-back-vla-19.vla.yp-c.yandex.net",
    "exec-duration-millis": 13
  },
  "result": {
    "uid": 23452346326236,
    "lastFmScrobblingEnabled": true,
    "facebookScrobblingEnabled": sdfgsdfg,
    "shuffleEnabled": sdfgsdgfs,
    "addNewTrackOnPlaylistTop": asda,
    "volumePercents": 2312,
    "userMusicVisibility": "PRIVATE",
    "userSocialVisibility": "23455",
    "adsDisabled": sdag,
    "modified": "3242sdfsd",
    "rbtDisabled": sadfasdf,
    "theme": "default",
    "promosDisabled": asd,
    "autoPlayRadio": truasdfe,
    "syncQueueEnabled": trdfsue,
    "childModEnabled": faadsassdflse
  }
}
```