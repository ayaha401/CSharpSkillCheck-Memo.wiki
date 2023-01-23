『3 45』な感じでスペースで区切られてるのを配列に入れる
```C#
int[] data = Console.ReadLine().Trim().Split(' ').Select(a => int.Parse(a)).ToArray();
```