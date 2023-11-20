# 生クエリの書き方
## 1. 特定の地域の観光名所をJSONで取得
### 例: 東京都

```sql
[out:json];
  area[name="東京都"];
  node(area)[tourism=attraction];
out;
```

## 2. 特定の地域の観光名所で、かつ名前が登録されている場所をJSONで取得
### 例: 東京都

```
[out:json];
  area[name="東京都"];
  node[name](area)[tourism=attraction];
out;
```

生クエリは`https://overpass-turbo.eu/`でテストできる


# overpas APIに投げる方法
まず生クエリをURL文字列にエンコードする

```
%5Bout%3Ajson%5D%3B%0D%0A++area%5Bname%3D%22%E9%87%91%E6%B2%A2%E5%B8%82%22%5D%3B%0D%0A++node%28area%29%5Btourism%3Dattraction%5D%3B%0D%0Aout+body%3B
```

生クエリのURL文字列をdataパラメータにする

```
data=%5Bout%3Ajson%5D%3B%0D%0A++area%5Bname%3D%22%E9%87%91%E6%B2%A2%E5%B8%82%22%5D%3B%0D%0A++node%28area%29%5Btourism%3Dattraction%5D%3B%0D%0Aout+body%3B
```

`https://overpass-api.de/api/interpreter`にクエリパラメータとして渡す
```
https://overpass-api.de/api/interpreter?data=%5Bout%3Ajson%5D%3B%0D%0A++area%5Bname%3D%22%E9%87%91%E6%B2%A2%E5%B8%82%22%5D%3B%0D%0A++node%28area%29%5Btourism%3Dattraction%5D%3B%0D%0Aout+body%3B
```

`curl`でテストする

```
curl 'https://overpass-api.de/api/interpreter?data=%5Bout%3Ajson%5D%3B%0D%0A++area%5Bname%3D%22%E9%87%91%E6%B2%A2%E5%B8%82%22%5D%3B%0D%0A++node%28area%29%5Btourism%3Dattraction%5D%3B%0D%0Aout+body%3B'
```