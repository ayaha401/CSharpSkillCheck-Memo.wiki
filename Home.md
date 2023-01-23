『3 45』な感じでスペースで区切られてるのを配列に入れる
```C#
int[] data = Console.ReadLine().Trim().Split(' ').Select(a => int.Parse(a)).ToArray();
```

# 1文字ずつスペースを挿入
``` C#
string str = Console.ReadLine();
for (int i = 1; i < str.Length; i+=2)
{
    str = str.Insert(i, " ");
}
Console.WriteLine(str);
```