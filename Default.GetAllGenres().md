Getting all genres in Yandex music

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
            Console.WriteLine(Default.GetAllGenres());
        }
    }
}
```

Output:

```
{"invocationInfo":{"hostname":"music-stable-back-vla-59.vla.yp-c.yandex.net","req-id":"1651663346833178-7361460603952232057","exec-duration-millis":"0"},"result":[{"id":"all","weight":2,"composerTop":false,"title":"Музыка всех жанров","fullTitle":"Музыка всех жанров","titles":{"tr":{"title":"Tüm müzik tarzları","fullTitle":"Tüm müzik tarzları"},"he":{"title":"כל הז'אנרים","fullTitle":"כל הז'אנרים"},"ka":{"title":"ყველაფერი","fullTitle":"ყველა ჟანრის მუსიკა"},"be":{"title":"Музыка ўсіх жанраў","fullTitle":"Музыка ўсіх жанраў"},"az":{"title":"Bütün janrlarda olan musiqi","fullTitle":"Bütün janrlarda olan musiqi"},"en":{"title":"All Genres Music","fullTitle":"All Genres Music"},"uk":{"title":"Усе","fullTitle":"Музика всіх жанрів"},"ro":{"title":"Toate genurile muzicale","fullTitle":"Toate genurile muzicale"},"ru":{"title":"Музыка всех жанров","fullTitle":"Музыка всех жанров"},"uz":{"title":"Hammasi","fullTitle":"Barcha janrlar musiqasi"},"hy":{"title":"Բոլոր ժանրերի երաժշտություն","fullTitle":"Բոլոր ժանրերի երաժշտություն"},"kk":{"title":"Барлық жанрлар музыкасы","fullTitle":"Барлық жанрлар музыкасы"}},"images":{},"showInMenu":true},{"id":"pop","weight":1,"composerTop":false,"urlPart":"pop","title":"Поп","titles":{"tr":{"title":"Pop"},"he":{"title":"פופ"},"ka":{"title":"პოპი"},"be":{"title":"Поп"},"az":{"title":"Pop"},"en":{"title":"Pop"},"uk":{"title":"Поп"},"ro":{"title":"Pop"},"ru":{"title":"Поп"},"uz":{"title":"Pop"},"hy":{"title":"Փոփ"},"kk":{"title":"Поп"}},"color":"#ff6665","images":{"208x208":"http://avatars.mds.yandex.net/get-music-misc/28052/metagenre-pop-x208/orig","300x300":"http://avatars.mds.yandex.net/get-music-misc/28052/metagenre-pop-x300/orig"},"showInMenu":true,"radioIcon":{"backgroundColor":"#ff6665","imageUrl":"avatars.yandex.net/get-music-misc/34161/rotor-genre-pop-icon/%%"},"subGenres":[{"id":"ruspop","weight":1,"composerTop":false,"urlPart":"ruspop","title":"Русская поп-музыка","fullTitle":"Русская поп-музыка","titles":{"tr":{"title":"Rusça pop müziği","fullTitle":"Rusça pop müziği"},"he":{"title":"פופ רוסי","fullTitle":"פופ רוסי"},"ka":{"title":"რუსული პოპ-მუსიკა","fullTitle":"რუსული პოპ-მუსიკა"},"be":{"title":"Руская поп-музыка","fullTitle":"Руская поп-музыка"},"az":{"title":"Rus pop-musiqisi","fullTitle":"Rus pop-musiqisi"},"en":{"title":"Russian Pop","fullTitle":"Russian Pop"},"uk":{"title":"Російська поп-музика","fullTitle":"Російська поп-музика"},"ro":{"title":"Pop rusesc","fullTitle":"Pop rusesc"},"ru":{"title":"Русская поп-музыка","fullTitle":"Русская поп-музыка"} Too much JSON
```