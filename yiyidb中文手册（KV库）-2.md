## 以struct对象的相关操作
```
type obj struct {
    Value int
}
//插入单条记录
kv.PutObject([]byte("testkey"), obj{1}, 0)
```

## 指定key取一条记录, 按struct对象返回
```
var out obj
v, err := kv.GetObject([]byte("testkey"), out)
if err != nil {
    fmt.Println(err)
}
//此时需要用v.object属性
fmt.Println(string(v.Key), v.Object.(obj))
```

## 返回所有记录，并以struct对象返回
```
all := kv.AllByObject(out)
for _, v := range all {
    fmt.Println(string(v.Key), v.Object.(obj))
}
```
## 按key开始过滤返回
```
//插入测试
kv.PutObject([]byte("key1"), obj{1}, 0)
kv.PutObject([]byte("key2"), obj{2}, 0)
kv.PutObject([]byte("ke"), obj{3}, 0)
//读取数据
all, err := kv.KeyStartByObject([]byte("key"), out)
if err !=nil{
	fmt.Println(err)
}
for _, v := range all {
	fmt.Println(string(v.Key), v.Object.(obj))
}
```

## 按key范围取数据
```
all, err := kv.KeyRangeByObject([]byte("ke"),[]byte("key1"), out)
if err !=nil{
    fmt.Println(err)
}
for _, v := range all {
    fmt.Println(string(v.Key), v.Object.(obj))
}
```