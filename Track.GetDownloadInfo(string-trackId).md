Returns information about downloading the file. Returns the segment for 30 seconds. Token is not required

Example:

```
using System;
using System.Linq;
using Newtonsoft.Json.Linq;
using YandexMusicApi;

namespace ConsoleApp1
{
    class Program
    {
        static void Main(string[] args)
        {
            JObject result = Track.GetDownloadInfo("34976783"); //TrackId: Imagine Dragons
            Console.WriteLine(result);
        }
    }
}
```

Output:

```
{
  "invocationInfo": {
    "req-id": "e568k56k856795k89e579ke5679kr67",
    "hostname": "music-stable-back-vla-47.vla.yp-c.yandex.net",
    "exec-duration-millis": 1
  },
  "result": [
    {
      "codec": "mp3",
      "gain": false,
      "preview": true,
      "downloadInfoUrl": "https://storage.mds.yandex.net/file-download-info/1751270_2f9bf813.107036630.7.34976783/preview?sign=e7396f8de98ac3417603ad7142d6d17011e14a3db816b93c567eadf666f61b4b&ts=627c0258&offset=5335",
      "direct": false,
      "bitrateInKbps": 128
    }
  ]
}
```