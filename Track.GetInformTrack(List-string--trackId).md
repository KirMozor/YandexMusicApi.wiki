Allows you to get information about tracks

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

            List<string> track = new List<string>();
            
            track.Add("7019818");

            Console.WriteLine(Track.GetInformTrack(track));
        }
    }
}
```

Output:

```
{
  "invocationInfo": {
    "req-id": "54685678j589j579357963790365",
    "hostname": "music-stable-back-vla-47.vla.yp-c.yandex.net",
    "exec-duration-millis": 10
  },
  "result": [
    {
      "id": "7019818",
      "realId": "7019818",
      "title": "Verdi: La Traviata: Follie! Follie!... Sempre libera - Violetta, Alfredo",
      "major": {
        "id": 39,
        "name": "ORCHARD"
      },
      "available": true,
      "availableForPremiumUsers": true,
      "availableFullWithoutPermission": false,
      "storageDir": "",
      "durationMs": 342860,
      "fileSize": 0,
      "r128": {
        "i": -10.19,
        "tp": -0.02
      },
      "previewDurationMs": 30000,
      "artists": [
        {
          "id": 4074,
          "name": "Джузеппе Верди",
          "various": false,
          "composer": true,
          "cover": {
            "type": "from-artist-photos",
            "uri": "avatars.yandex.net/get-music-content/34131/841f7563.p.4074/%%",
            "prefix": "841f7563.p.4074/"
          },
          "genres": []
        },
        {
          "id": 13460,
          "name": "Jose Carreras",
          "various": false,
          "composer": false,
          "cover": {
            "type": "from-album-cover",
            "uri": "avatars.yandex.net/get-music-content/28589/3100f603.a.7370-1/%%",
            "prefix": "3100f603.a.7370-1"
          },
          "genres": []
        },
        {
          "id": 937880,
          "name": "Nino Verchi",
          "various": false,
          "composer": false,
          "cover": {
            "type": "from-album-cover",
            "uri": "avatars.yandex.net/get-music-content/119639/01c756d4.a.5371767-1/%%",
            "prefix": "01c756d4.a.5371767-1"
          },
          "genres": []
        },
        {
          "id": 84116,
          "name": "Renata Scotto",
          "various": false,
          "composer": false,
          "cover": {
            "type": "from-album-cover",
            "uri": "avatars.yandex.net/get-music-content/49707/c0e77fff.a.96737-1/%%",
            "prefix": "c0e77fff.a.96737-1"
          },
          "genres": []
        }
      ],
      "albums": [
        {
          "id": 746964,
          "title": "La Traviata",
          "metaType": "music",
          "year": 2005,
          "releaseDate": "2005-04-05T02:00:00+06:00",
          "coverUri": "avatars.yandex.net/get-music-content/33216/fb2fe4c7.a.746964-1/%%",
          "ogImage": "avatars.yandex.net/get-music-content/33216/fb2fe4c7.a.746964-1/%%",
          "genre": "vocal",
          "buy": [],
          "trackCount": 28,
          "likesCount": 12,
          "recent": false,
          "veryImportant": false,
          "artists": [
            {
              "id": 4074,
              "name": "Джузеппе Верди",
              "various": false,
              "composer": true,
              "cover": {
                "type": "from-artist-photos",
                "uri": "avatars.yandex.net/get-music-content/34131/841f7563.p.4074/%%",
                "prefix": "841f7563.p.4074/"
              },
              "genres": []
            }
          ],
          "labels": [
            {
              "id": 68025,
              "name": "Opera d'Oro"
            }
          ],
          "available": true,
          "availableForPremiumUsers": true,
          "availableForMobile": true,
          "availablePartially": false,
          "bests": [],
          "trackPosition": {
            "volume": 1,
            "index": 8
          }
        }
      ],
      "coverUri": "avatars.yandex.net/get-music-content/33216/fb2fe4c7.a.746964-1/%%",
      "ogImage": "avatars.yandex.net/get-music-content/33216/fb2fe4c7.a.746964-1/%%",
      "lyricsAvailable": false,
      "type": "music",
      "rememberPosition": false,
      "trackSharingFlag": "COVER_ONLY",
      "lyricsInfo": {
        "hasAvailableSyncLyrics": false,
        "hasAvailableTextLyrics": false
      },
      "trackSource": "OWN"
    }
  ]
}
```