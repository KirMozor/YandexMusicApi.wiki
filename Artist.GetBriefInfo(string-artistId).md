Returns the news about the artist according to his ID. Token is required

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
            Token.token = "YOURTOKEN";
            Console.WriteLine(Artist.GetBriefInfo("675068")); //ArtistId: Imagine Dragons
        }
    }
}
```

Output:

```
{
  "invocationInfo": {
    "req-id": "1651857925973581-11306352424934987269",
    "hostname": "music-stable-back-sas-31.sas.yp-c.yandex.net",
    "exec-duration-millis": 121
  },
  "result": {
    "artist": {
      "id": "675068",
      "name": "Imagine Dragons",
      "various": false,
      "composer": false,
      "cover": {
        "type": "from-artist-photos",
        "uri": "avatars.yandex.net/get-music-content/5236179/b00cf194.p.675068/%%",
        "prefix": "b00cf194.p.675068/"
      },
      "ogImage": "avatars.yandex.net/get-music-content/5236179/b00cf194.p.675068/%%",
      "genres": [
        "rock"
      ],
      "counts": {
        "tracks": 123,
        "directAlbums": 30,
        "alsoAlbums": 46,
        "alsoTracks": 23
      },
      "available": true,
      "ratings": {
        "week": 11,
        "month": 12,
        "day": 7
      },
      "links": [
        {
          "title": "imaginedragonsmusic.com",
          "href": "http://www.imaginedragonsmusic.com/",
          "type": "official"
        },
        {
          "title": "@imaginedragons",
          "href": "https://www.tiktok.com/@imaginedragons",
          "type": "social",
          "socialNetwork": "tiktok"
        },
        {
          "title": "ImagineDragons",
          "href": "https://www.facebook.com/ImagineDragons",
          "type": "social",
          "socialNetwork": "facebook"
        },
        {
          "title": "imaginedragons",
          "href": "https://twitter.com/imaginedragons",
          "type": "social",
          "socialNetwork": "twitter"
        },
        {
          "title": "imaginedragons/",
          "href": "https://www.instagram.com/imaginedragons/",
          "type": "social",
          "socialNetwork": "instagram"
        },
        {
          "title": "user/ImagineDragonsVEVO",
          "href": "http://www.youtube.com/user/ImagineDragonsVEVO",
          "type": "social",
          "socialNetwork": "youtube"
        }
      ],
      "ticketsAvailable": false,
      "likesCount": 3415709,
      "description": {
        "text": "Американская инди-рок-группа, образованная в 2008 году в городе Лас-Вегас, США. Стали известны после выпуска дебютного студийного альбома Night Visions в сентябре 2012 года. Американский журнал Billboard назвал их самыми яркими новыми звёздами 2013 года и самой большой группой 2017 года, а журнал Rolling Stone назвал их сингл «Radioactive» самым большим рок-хитом года.",
        "uri": "http://ru.wikipedia.org/wiki/Imagine Dragons"
      },
      "countries": [
        "США"
      ],
      "initDate": "2008",
      "enWikipediaLink": "http://en.wikipedia.org/wiki/Imagine Dragons",
      "dbAliases": [
        "イマジンドラゴンズ",
        "イマジン・ドラゴンズ",
        "Imagine dragons",
        "imagine dragons"
      ]
    },
    "albums": [
      {
        "id": 21002416,
        "title": "Mercury - Act 1",
        "metaType": "music",
        "version": "Additional Track Version",
        "year": 2021,
        "releaseDate": "2021-09-03T03:00:00+06:00",
        "coverUri": "avatars.yandex.net/get-music-content/5531900/c62fdddc.a.21002416-1/%%",
        "ogImage": "avatars.yandex.net/get-music-content/5531900/c62fdddc.a.21002416-1/%%",
        "genre": "rock",
        "buy": [],
        "trackCount": 14,
        "likesCount": 673,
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
          79177545,
          94074268,
          86416030
        ]
      },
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
        "likesCount": 494,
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
        ]
      },
A lot of text
```