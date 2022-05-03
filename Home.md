# Welcome to the YandexMusicApi wiki!

####
#### _Here I will explain in an accessible language how to use the API._
#### _Pursuit!!!_

## Library installation

The library is not packaged in NuGet at the moment. Therefore, you will have to add the library to your project and add it as a dependency to the main project, I show you how to do it in JetBrains Rider

[YouTube - Click me!](https://youtu.be/9bmVGuU0U-0)

I will give all examples of work with new methods in the form of clear:

### User.GetToken(string login, string password)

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