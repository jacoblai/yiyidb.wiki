# 当对KV库要求同一库支持多个分组处理时，可以选择kvdb chan模式

##创建支持分组的kvdb
```
dir, err := filepath.Abs(filepath.Dir(os.Args[0]))
if err != nil {
	panic(err)
}
//注意参数3此时需要设置为true开启分组功能
kv, err := OpenKvdb(dir + "/yiyidbchan", true, false, 10)
if err != nil {
	panic(err)
}
defer kv.Close()
```

## 写入数据到分组
```
//写入两条数据到"jac"分组
kv.PutChan("jac", []byte("yudfuud dekjrker"), 0)
kv.PutChan("jac", []byte("dfdfseeee ee value2"), 0)

//写入两个对象到"yum"分组
type object struct{
 Value int
}
kv.PutObjectChan("yum", object{111}, 0)
kv.PutObjectChan("yum", object{222}, 0)
```

## 删除分组
```
kv.Clear("jac")
```