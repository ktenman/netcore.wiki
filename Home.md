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

Avame kogu projekti tekstiredaktoriga (atom, visual code vms).
Lisame faili netcore.csproj järgmised read:

```
<ItemGroup>
 <DotNetCliToolReference Include="Microsoft.DotNet.Watcher.Tools" Version="1.0.0" />
</ItemGroup> 
```
Nüüd saab käsklusega `dotnet watch run` projekti tööle jätta ning ei pea seda kogu aeg uuesti käivitama.

(näitame kontrolleri muutmist ja kuidas see aadressireal muutub)

Muudame ValuesController.cs failis ridasid:
```
// GET api/values/5
[HttpGet("{id:int}")]
public string Get (int id)
{
   return $"value {id}";
}
```

Lisame faili lõpu:
```
public class Values
{
   public int Id {get; set;}
   public string Text{get; set;}
}
```

Muudame:
```
//GET api/values
public IEnumerable<Value> Get()
{
   return new Value[]{new Value{Id = 1, Text = "value1"}, new Value{Id = 2, Text = "value2"}};
}
```
Muudame:
```
//GET api/values/5
[HttpGet("{id:int}")]
public Value Get (int id)
{
   return new Value {Id = id, Text = "value"};
}
```

Muudame: 
```
//POST api/values
[HttpPost]
public IActionResult POST([FromBody]Value value)
{
   return CreatedAtAction("Get", new {id = value.Id}, value);
}
```
Lisame faili netcore.csproj järgmised read:

```
<ItemGroup>
   <PackageReference Include="Microsoft.AspNetCore.Mvc.Formatters.Xml" Version="1.1.1" />
</ItemGroup>
```

Muudame Startup.cs failis:
```
// This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            // Add framework services.
            services.AddMvc()
                .AddXmlDataContractSerializerFormatters();
        }
```

Muudame:
```
POST api/values
[HttpPost]
[Produces("application/json", Type = typeof(Value))]
```