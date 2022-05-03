# User.GetToken(string login, string password)

```
using System;
using YandexMusicApi;

namespace ConsoleApp1
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine(User.GetToken("loginOrEmain", "password"));
        }
    }
}
```

Output:

```
{"access_token": "TOKEN", "expires_in": 21414124, "token_type": "bearer", "uid": YouUUIDAccount}
```