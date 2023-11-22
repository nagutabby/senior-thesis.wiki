# 生クエリの書き方
## 1. 特定の地域の観光名所をJSONで取得
東京都の場合:

```sql
[out:json];
  area[name="東京都"];
  node(area)[tourism=attraction];
out;
```

## 2. 特定の地域の観光名所で、かつ名前が登録されている場所をJSONで取得
東京都の場合:

```sql
[out:json];
  area[name="東京都"];
  node[name](area)[tourism=attraction];
out;
```

## 3. 特定のIDを持つ地点をJSONで取得
観世能楽堂の場合:

```sql
[out:json];
  node(id: 252675438);
out;
```

[overpass turbo](https://overpass-turbo.eu/)で生クエリをテストできる

# overpass APIに投げる方法
1の生クエリを例に説明する

初めに、`encodeURIComponent()`関数を使用して生クエリをURL文字列にエンコードする

```
 
%5Bout%3Ajson%5D%3B%0D%0A++area%5Bname%3D%22%E6%9D%B1%E4%BA%AC%E9%83%BD%22%5D%3B%0D%0A++node%28area%29%5Btourism%3Dattraction%5D%3B%0D%0Aout%3B
```

生クエリのURL文字列をdataパラメータにする

```
data=%5Bout%3Ajson%5D%3B%0D%0A++area%5Bname%3D%22%E6%9D%B1%E4%BA%AC%E9%83%BD%22%5D%3B%0D%0A++node%28area%29%5Btourism%3Dattraction%5D%3B%0D%0Aout%3B
```

`https://overpass-api.de/api/interpreter`にクエリパラメータとして渡す
```
https://overpass-api.de/api/interpreter?data=%5Bout%3Ajson%5D%3B%0D%0A++area%5Bname%3D%22%E6%9D%B1%E4%BA%AC%E9%83%BD%22%5D%3B%0D%0A++node%28area%29%5Btourism%3Dattraction%5D%3B%0D%0Aout%3B
```

`curl`でテストする

```
curl 'https://overpass-api.de/api/interpreter?data=%5Bout%3Ajson%5D%3B%0D%0A++area%5Bname%3D%22%E6%9D%B1%E4%BA%AC%E9%83%BD%22%5D%3B%0D%0A++node%28area%29%5Btourism%3Dattraction%5D%3B%0D%0Aout%3B'
```

# 参考
https://wiki.openstreetmap.org/wiki/JA:Overpass_API