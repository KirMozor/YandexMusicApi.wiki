The same search but returns a better result

Arguments:

* string searchRequest: search query

Examples:

```
using System;
using YandexMusicApi;

namespace ConsoleApp1
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine(Default.SearchBest(searchRequest: "Imagine Dragons"));
        }
    }
}
```

Output:

```
{"invocationInfo":{"hostname":"music-stable-back-vla-58.vla.yp-c.yandex.net","req-id":"1651661911829875-2540585700053956662","exec-duration-millis":"6"},"result":{"best":{"type":"artist","text":"imagine dragons","result":{"id":"675068","name":"Imagine Dragons","various":false,"composer":false,"cover":{"type":"from-artist-photos","prefix":"b00cf194.p.675068/","uri":"avatars.yandex.net/get-music-content/5236179/b00cf194.p.675068/%%"},"ogImage":"avatars.yandex.net/get-music-content/5236179/b00cf194.p.675068/%%","genres":["rock"],"counts":{"tracks":123,"directAlbums":30,"alsoAlbums":46,"alsoTracks":23},"available":true,"ratings":{"week":11,"month":12,"day":7},"links":[{"title":"imaginedragonsmusic.com","href":"http://www.imaginedragonsmusic.com/","type":"official"},{"title":"@imaginedragons","href":"https://www.tiktok.com/@imaginedragons","type":"social","socialNetwork":"tiktok"},{"title":"ImagineDragons","href":"https://www.facebook.com/ImagineDragons","type":"social","socialNetwork":"facebook"},{"title":"imaginedragons","href":"https://twitter.com/imaginedragons","type":"social","socialNetwork":"twitter"},{"title":"imaginedragons/","href":"https://www.instagram.com/imaginedragons/","type":"social","socialNetwork":"instagram"},{"title":"user/ImagineDragonsVEVO","href":"http://www.youtube.com/user/ImagineDragonsVEVO","type":"social","socialNetwork":"youtube"}],"ticketsAvailable":false}},"suggestions":["imagine dragons","imagine nastya dragons","imagine dragons - mercury - act 1","imagine dragons - evolve","imagine dragons - origins","imagine dragons - enemy","imagine dragons - believer","imagine dragons - bones","imagine dragons / mercury – act 1 / разбор альбома","the book of dragons imagine island","лучшее: imagine dragons","imagine dragons, 29.08.2018, «лужники»","imagine dragons ск олимпийский 24 января 2016"]}}
```