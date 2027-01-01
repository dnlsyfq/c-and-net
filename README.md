
```
dotnet run // builds and runs a project
dotnet new console // make project
dotnet run -- a b // 
```

```
switch (args[0]) { 
  case "add": ... break; 
  default: ... break; 
  }
```


```
// args is a string[]
// dotnet run -- Ada Lovelace
// Hello, Ada! You passed 2 words.

if (args.Length == 0)
{
    Console.WriteLine("Who should I greet?");
}
else
{
    Console.WriteLine($"Hello, {args[0]}! You passed {args.Length} words.");
}


```

```
var count = 0;
var total = 0m;


if(args.Length == 0){
    Console.WriteLine("Expense Tracker");
    Console.WriteLine($"{count} expenses");
    Console.WriteLine($"Total: {total:F2}");
} else {
    switch(args[0]){
        case "add":
            Console.WriteLine($"Added {args[1]}: {args[2]}");
            break;
        default:
            Console.WriteLine($"Unknown command: {args[0]}");
            break;
    }
}
```

```
var cups = 2;
var item = "Flat white";

// decimal
var price = 3.5m;

// F2 , 2 decimal points
Console.WriteLine($"{cups} x {item}: {price * cups:F2}");

Console.WriteLine(< text >)
Console.Write(< text >)
```
