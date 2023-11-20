# 特定の地域の観光名所をJSONで取得
## 例: 金沢市
### 生クエリ
```sql
[out:json];
  area[name="金沢市"];
  node(area)[tourism=attraction];
out body;
```

### overpas APIに投げるクエリ
```
data=[out%3Ajson]%3B%0A%20 area[name%3D"金沢市"]%3B%0A%20 node(area)[tourism%3Dattraction]%3B%0Aout body%3B
```

### エンドポイントに投げるURL
```
https://overpass-api.de/api/interpreter?data=[out%3Ajson]%3B%0A%20 area[name%3D"金沢市"]%3B%0A%20 node(area)[tourism%3Dattraction]%3B%0Aout body%3B
```