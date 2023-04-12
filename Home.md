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

# ソート
```C#
public static void BubbleSort(ref int[] arr)
{
    for (int i = 0; i < arr.Length - 1; i++)
    {
        for (int j = 0; j < arr.Length - i - 1; j++)
        {
            if (arr[j] > arr[j + 1])
            {
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}
```