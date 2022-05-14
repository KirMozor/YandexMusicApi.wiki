Allows you to get similar tracks. To get a similar track, you need to send trackId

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
            Console.WriteLine(Track.GetTrackSimular("34976783")); //TrackId: Imagine Dragons Thunder
        }
    }
}
```

Output:

```
{
  "invocationInfo": {
    "req-id": "ee5858k5k8578k375k875837h35678j3535678j",
    "hostname": "music-stable-back-vla-30.vla.yp-c.yandex.net",
    "exec-duration-millis": 9
  },
  "result": {
    "track": {
      "id": "34976783",
      "realId": "34976783",
      "title": "Thunder",
      "major": {
        "id": 1,
        "name": "UNIVERSAL_MUSIC"
      },
      "available": true,
      "availableForPremiumUsers": true,
      "availableFullWithoutPermission": false,
      "storageDir": "",
      "durationMs": 187140,
      "fileSize": 0,
      "r128": {
        "i": -6.59,
        "tp": 1.74
      },
      "previewDurationMs": 30000,
      "artists": [
        {
          "id": 675068,
          "name": "Imagine Dragons",
          "various": false,
          "composer": false,
          "cover": {
            "type": "from-artist-photos",
            "uri": "avatars.yandex.net/get-music-content/5236179/b00cf194.p.675068/%%",
            "prefix": "b00cf194.p.675068/"
          },
          "genres": []
        }
      ],
      "albums": [
        {
          "id": 5568718,
          "title": "Evolve",
          "metaType": "music",
          "year": 2017,
          "releaseDate": "2017-06-23T03:00:00+06:00",
          "coverUri": "avatars.yandex.net/get-music-content/98892/a6be0789.a.5568718-1/%%",
          "ogImage": "avatars.yandex.net/get-music-content/98892/a6be0789.a.5568718-1/%%",
          "genre": "rock",
          "buy": [],
          "trackCount": 12,
          "likesCount": 697,
          "recent": false,
          "veryImportant": false,
          "artists": [
            {
              "id": 675068,
              "name": "Imagine Dragons",
              "various": false,
              "composer": false,
              "cover": {
                "type": "from-artist-photos",
                "uri": "avatars.yandex.net/get-music-content/5236179/b00cf194.p.675068/%%",
                "prefix": "b00cf194.p.675068/"
              },
              "genres": []
            }
          ],
          "labels": [
            {
              "id": 449526,
              "name": "KIDinaKORNER"
            },
            {
              "id": 2004,
              "name": "Interscope"
            }
          ],
          "available": true,
          "availableForPremiumUsers": true,
          "availableForMobile": true,
          "availablePartially": false,
          "bests": [
            35170143,
            34976783,
            33311009
          ],
          "trackPosition": {
            "volume": 1,
            "index": 10
          }
        }
      ],
      "coverUri": "avatars.yandex.net/get-music-content/98892/a6be0789.a.5568718-1/%%",
      "ogImage": "avatars.yandex.net/get-music-content/98892/a6be0789.a.5568718-1/%%",
      "lyricsAvailable": true,
      "type": "music",
      "rememberPosition": false,
      "backgroundVideoUri": "https://strm.yandex.ru/vh-music-videoshots-converted/vod-content/270518212828814548/mp4/mp4/360x642p.mp4",
      "trackSharingFlag": "VIDEO_ALLOWED",
      "playerId": "vH0OqxPT1jl8",
      "lyricsInfo": {
        "hasAvailableSyncLyrics": false,
        "hasAvailableTextLyrics": true
      },
      "trackSource": "OWN"
    },
    "similarTracks": [
      {
        "id": "4669907",
        "realId": "4669907",
        "title": "Sundown",
        "contentWarning": "explicit",
        "major": {
          "id": 3,
          "name": "SONY"
        },
        "available": true,
        "availableForPremiumUsers": true,
        "availableFullWithoutPermission": false,
        "storageDir": "",
        "durationMs": 306030,
        "fileSize": 0,
        "r128": {
          "i": -7.45,
          "tp": 1.76
        },
        "previewDurationMs": 30000,
        "artists": [
          {
            "id": 188916,
            "name": "Labrinth",
            "various": false,
            "composer": false,
            "cover": {
              "type": "from-artist-photos",
              "uri": "avatars.yandex.net/get-music-content/2358262/d754b35a.p.188916/%%",
              "prefix": "d754b35a.p.188916/"
            },
            "genres": []
          }
        ],
        "albums": [
          {
            "id": 523631,
            "title": "Electronic Earth",
            "metaType": "music",
            "version": "Expanded Edition",
            "contentWarning": "explicit",
            "year": 2012,
            "releaseDate": "2012-04-02T02:00:00+06:00",
            "coverUri": "avatars.yandex.net/get-music-content/38044/abc43503.a.523631-1/%%",
            "ogImage": "avatars.yandex.net/get-music-content/38044/abc43503.a.523631-1/%%",
            "genre": "pop",
            "buy": [],
            "trackCount": 15,
            "likesCount": 5,
            "recent": false,
            "veryImportant": false,
            "artists": [
              {
                "id": 188916,
                "name": "Labrinth",
                "various": false,
                "composer": false,
                "cover": {
                  "type": "from-artist-photos",
                  "uri": "avatars.yandex.net/get-music-content/2358262/d754b35a.p.188916/%%",
                  "prefix": "d754b35a.p.188916/"
                },
                "genres": []
              }
            ],
            "labels": [
              {
                "id": 161476,
                "name": "Simco"
              },
              {
                "id": 3693,
                "name": "Sony Music Entertainment UK"
              }
            ],
            "available": true,
            "availableForPremiumUsers": true,
            "availableForMobile": true,
            "availablePartially": false,
            "bests": [
              4669905,
              4634666,
              2984626
            ],
            "trackPosition": {
              "volume": 1,
              "index": 8
            }
          }
        ],
        "coverUri": "avatars.yandex.net/get-music-content/38044/abc43503.a.523631-1/%%",
        "ogImage": "avatars.yandex.net/get-music-content/38044/abc43503.a.523631-1/%%",
        "lyricsAvailable": true,
        "type": "music",
        "rememberPosition": false,
        "trackSharingFlag": "COVER_ONLY",
        "lyricsInfo": {
          "hasAvailableSyncLyrics": true,
          "hasAvailableTextLyrics": true
        },
        "trackSource": "OWN"
      },
      {
        "id": "4480225",
        "realId": "4480225",
        "title": "Chris Benoit",
        "version": "Kuma’s Scrub Club Remix",
        "contentWarning": "explicit",
        "major": {
          "id": 39,
          "name": "ORCHARD"
        },
        "available": true,
        "availableForPremiumUsers": true,
        "availableFullWithoutPermission": false,
        "storageDir": "",
        "durationMs": 344180,
        "fileSize": 0,
        "r128": {
          "i": -8.04,
          "tp": 0.28
        },
        "previewDurationMs": 30000,
        "artists": [
          {
            "id": 1031104,
            "name": "Brian Kuma",
            "various": false,
            "composer": false,
            "cover": {
              "type": "from-album-cover",
              "uri": "avatars.yandex.net/get-music-content/98892/82cfc2ec.a.4074011-1/%%",
              "prefix": "82cfc2ec.a.4074011-1"
            },
            "genres": []
          },
          {
            "id": 8939,
            "name": "Ice Cube",
            "various": false,
            "composer": false,
            "cover": {
              "type": "from-artist-photos",
              "uri": "avatars.yandex.net/get-music-content/139444/a82318ae.p.8939/%%",
              "prefix": "a82318ae.p.8939/"
            },
            "genres": []
          },
          {
            "id": 104080,
            "name": "Insane Clown Posse",
            "various": false,
            "composer": false,
            "cover": {
              "type": "from-album-cover",
              "uri": "avatars.yandex.net/get-music-content/32236/d9ca771e.a.488440-1/%%",
              "prefix": "d9ca771e.a.488440-1"
            },
            "genres": []
          },
          {
            "id": 170474,
            "name": "Mike E. Clark",
            "various": false,
            "composer": false,
            "cover": {
              "type": "from-album-cover",
              "uri": "avatars.yandex.net/get-music-content/5531900/53808ea1.a.20246302-1/%%",
              "prefix": "53808ea1.a.20246302-1"
            },
            "genres": []
          },
          {
            "id": 1303,
            "name": "Scarface",
            "various": false,
            "composer": false,
            "cover": {
              "type": "from-album-cover",
              "uri": "avatars.yandex.net/get-music-content/42108/0ab5d6e4.a.64809-1/%%",
              "prefix": "0ab5d6e4.a.64809-1"
            },
            "genres": []
          }
        ],
        "albums": [
          {
            "id": 2683344,
            "title": "The Mighty Death Pop! Box Set",
            "metaType": "music",
            "contentWarning": "explicit",
            "year": 2015,
            "releaseDate": "2015-04-01T03:00:00+06:00",
            "coverUri": "avatars.yandex.net/get-music-content/118603/0ccc6780.a.2683344-2/%%",
            "ogImage": "avatars.yandex.net/get-music-content/118603/0ccc6780.a.2683344-2/%%",
            "genre": "foreignrap",
            "buy": [],
            "trackCount": 43,
            "likesCount": 1,
            "recent": false,
            "veryImportant": false,
            "artists": [
              {
                "id": 104080,
                "name": "Insane Clown Posse",
                "various": false,
                "composer": false,
                "cover": {
                  "type": "from-album-cover",
                  "uri": "avatars.yandex.net/get-music-content/32236/d9ca771e.a.488440-1/%%",
                  "prefix": "d9ca771e.a.488440-1"
                },
                "genres": []
              }
            ],
            "labels": [
              {
                "id": 1568,
                "name": "Psychopathic"
              }
            ],
            "available": true,
            "availableForPremiumUsers": true,
            "availableForMobile": true,
            "availablePartially": false,
            "bests": [
              4480437,
              4480311,
              4480461
            ],
            "trackPosition": {
              "volume": 2,
              "index": 2
            }
          }
        ],
        "coverUri": "avatars.yandex.net/get-music-content/118603/0ccc6780.a.2683344-2/%%",
        "ogImage": "avatars.yandex.net/get-music-content/118603/0ccc6780.a.2683344-2/%%",
        "lyricsAvailable": true,
        "type": "music",
        "rememberPosition": false,
        "trackSharingFlag": "COVER_ONLY",
        "lyricsInfo": {
          "hasAvailableSyncLyrics": true,
          "hasAvailableTextLyrics": true
        },
        "trackSource": "OWN"
      }
    ]
  }
}
```