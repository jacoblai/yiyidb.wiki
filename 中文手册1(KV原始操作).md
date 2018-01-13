## KET VALUE 集合操作

## import
```
import "github.com/jacoblai/yiyidb"
```
## 重打开或创建一个数据库
```
//取到当前程序所在物理位置
dir, err := filepath.Abs(filepath.Dir(os.Args[0]))
if err != nil {
	panic(err)
}
//创建或重打开数据库
//参数1 数据库路径,
//参数2 是否开启同库数据分组(chan库开启标识) 
//参数3 是否开启ttl自动删除记录,当开启ttl后put操作的ttl才会生效
//参数4 数据碰测优化，输入可能出现key的最大长度
kv, err := yiyidb.OpenKvdb(dir+"/yiyidb", false, false, 10)
if err != nil {
	panic(err)
}
defer kv.Close()
```
## 注册当TTL超时删除事件通知
```
kv.OnExpirse = func(key, value []byte) {
   fmt.Println("exp:", string(key), string(value))
}
```

## 插入一条记录，(当重复Put同key时操作等同于更新内容操作)
```
kv.Put([]byte("hello1"), []byte("hello value"), 0)//key值，value值， 0为永不超时
```

## 插入一条记录并设置3秒后超时自动删除
```
kv.Put([]byte("hello1"), []byte("hello value"), 3)
```

## 设置一条已存在记录并8秒后超时自动删除
```
kv.SetTTL([]byte("hello1"), 8)
```

## 删除一条记录
```
kv.Del([]byte("hello1"))
```

## 操量操作（事务） Op为put时操作插入或更新，Op为del时操作删除
```
items := make([]BatItem,0)
for i := 1; i < 5; i++ {
    item := BatItem{
    	Op: "put",
    	Ttl: 1,
    	Key: []byte("test" + strconv.Itoa(i)),
    	Value: []byte("bat values"),
    }
    items = append(items, item)
}
for i := 1; i < 5; i++ {
    item := BatItem{
    	Op: "del",
    	Ttl: 1,
    	Key: []byte("test" + strconv.Itoa(i)),
    	Value: []byte("bat values"),
    }
    items = append(items, item)
}
kv.BatPutOrDel(&items)
```

## 指定key取一条记录
```
vaule, err := kv.Get([]byte("hello1"))
if err != nil {
    fmt.Println(err)
}
```

## 返回全库的Key数据
```
all := kv.AllKeys()
for _, k := range all {
    fmt.Println(k)
}
```

## 返回所有K,V数据
```
all := kv.AllByKV()
for _, v := range all {
    fmt.Println(string(v.Key), string(v.Value))
}
```

## 按key开始位返回后续所有数据
```
searchkeys := kv.KeyStart([]byte("ke"))
for _, v := range all {
    fmt.Println(string(v.Key), string(v.Value))
}
```

## 以时间范围查询数据示例
```
randkeys, err := kv.KeyRange([]byte("2017-06-01T01:01:01"), []byte("2017-07-01T01:01:01"))
if err !=nil{
	fmt.Println(err)
}
for _, v := range all {
	fmt.Println(string(v.Key), string(v.Value))
}
```
## 匹配正则表达式为开头的数据
```
//插入模拟数据
topics := []string{"foo/bar/baz",
	"foo/jhg/baz",
	"foo/uyt/kkk",
	"foo/bar/+",
	"foo/#",
	"foo/bar/#",
	"foo/ytr/#"}
for _, v := range topics {
	kv.Put([]byte(v), []byte(v), 0)
}
//按key开头匹配正则的数据返回
all, err := kv.RegexpKeys(`foo/((?:[^/#+]+/)*)`)
if err != nil {
	t.Error(err)
}
for _, v := range all {
	fmt.Println(v)
}
```
