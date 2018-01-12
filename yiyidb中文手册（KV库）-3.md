## 插入一条struct对象以json字符串保存记录
```
type obj struct {
    Value int
}
kv.PutJson([]byte("testkey"), obj {1}, 0)
```

## 指定key取一条记录, 按struct对象json字符串保存的记录返回
```
var out obj 
v, err := kv.GetJson([]byte("hello1"), out)
if err != nil {
    fmt.Println(err)
}
fmt.Println(string(v.Key), v.Object.(obj))
```

## 返回所有记录，并以struct对象的json字符串反序列化返回
```
all := kv.AllByJson(out)
for _, v := range all {
    fmt.Println(string(v.Key), v.Object.(obj))
}
```