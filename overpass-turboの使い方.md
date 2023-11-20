# 特定の地域の観光名所をJSONで取得
## 例: 金沢市
```sql
[out:json];
  area[name="金沢市"];
  node(area)[tourism=attraction];
out body;
```