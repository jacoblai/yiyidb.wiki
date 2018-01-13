## MIX 设计是基于原KV库只有单维度存储方式，从而缺失了二维度的存储方式，所以MIX式库被设计出来

## 写入 raw
```
//参数1 表名
//参数2 字段名
//参数3 值 
//参数4 ttl
kv.PutMix( "jac", "testkey1", []byte("testkey1"), 0)
kv.PutMix( "jac", "testkey22", []byte("testkey22"), 0)
kv.PutMix( "jac", "testke", []byte("testk3563453e"), 0)
```

## 取出一个
```
//参数1 表名
//参数2 字段名
one, err := kv.GetMix("jac", "testke")
fmt.Println("one:", string(one))
```

## 查询指定表的字段是否存在
```
//参数1 表名
//参数2 字段名
if kv.ExistsMix("jac", "testke") {
 fmt.Println("Exists")
}
```

## 以raw读出表数据
```
all := kv.AllByKVMix("jac")//表名
if err != nil {
	panic(err)
}
for _, v := range all {
	fmt.Println(string(v.Key), string(v.Value))
}
```

## 写入及取出object
```
type object struct {
    Value int
}
//写入
kv.PutObjectMix("jjj","test",object{111}, 0)//表名 字段名 值 ttl
//取出
var obj object
kv.GetObjectMix("jjj","test",&obj)/表名 字段名
fmt.Println(obj.Value)
//以object读出表数据
all := kv.AllByObjectMix("jjj", obj)//表名 对像
if err != nil {
	panic(err)
}
for _, v := range all {
	fmt.Println(string(v.Key), v.Object.(object))
}
``` 

## 删除指定表的指定字段
```
kv.DelColMix("jac", "testkey1")
```

## 删除整个表所有数据
```
kv.DelMix("jac")
```