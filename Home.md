.NET core lihtne webapi. 

download .net core SDK https://www.microsoft.com/net/download/core - .exe versioon
installi .net core SDK

Ava powershell ja mine kausta, kuhu tahad projekti paigutada. 

Kirjuta käsklus, mis loob uue .net core webapi:
```
dotnet new webapi
```
Järgmiseks kirjutame käskluse, mis installib vajalikud sõltuvused: 
```
dotnet restore
```

Ning käivitame projekti käsklusega:
```
dotnet run
```

