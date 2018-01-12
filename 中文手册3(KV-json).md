## 插入一条记录struct对象以json保存
```
type obj struct {
    Value int
}
kv.PutJson([]byte("testkey"), obj {1}, 0)
```

## 指定key取一条记录
```
var out obj 
v, err := kv.GetJson([]byte("hello1"), out)
if err != nil {
    fmt.Println(err)
}
fmt.Println(string(v.Key), v.Object.(obj))
```

## 返回所有记录
```
all := kv.AllByJson(out)
for _, v := range all {
    fmt.Println(string(v.Key), v.Object.(obj))
}
```