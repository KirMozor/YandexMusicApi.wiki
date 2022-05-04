By the name, you can understand that this method returns your token from YandexMusic

```
using System;
using YandexMusicApi;

namespace ConsoleApp1
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine(Token.GetToken("loginOrEmail", "password"));
            Console.WriteLine(Token.token);
        }
    }
}
```

Output:

```
{"access_token": "TOKEN", "expires_in": 21414124, "token_type": "bearer", "uid": YouUUIDAccount}
YOUR TOKEN
```