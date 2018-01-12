## 功能支持

* 纯golang编写
* 10亿级数据量支持
* 集成先进先出数据队列
* 支持KV集合 (z-list有序集合，主键允许重复)
* 支持 TTL 超时自动删除及通知事件
* 支持嵌入式设备OpenWrt等系统 (ARM/MIPS)

## import
```
import "github.com/jacoblai/yiyidb"
```
## KET VALUE 集合操作
## 重打开或创建一个数据库
```
//取到当前程序所在物理位置
dir, err := filepath.Abs(filepath.Dir(os.Args[0]))
if err != nil {
	panic(err)
}
//创建或重打开数据库
//参数1 数据库位置, 
//参数2 是否开启ttl,当开启ttl后put操作的ttl才会生效
kv, err := yiyidb.OpenKvdb(dir + "/kvdata", true) 
if err != nil {
	fmt.Println(err)
	return
}
defer kv.Close()
```
## 注册当TTL超时删除事件通知
```
kv.OnExpirse = func(key, value []byte) {
   fmt.Println("exp:", string(key), string(value))
}
```

## 插入一条记录
```
kv.Put([]byte("hello1"), []byte("hello value"), 0)//key值，value值， 0为永不超时
```

## 插入一条记录并设置3秒后超时自动删除
```
kv.Put([]byte("hello1"), []byte("hello value"), 3)
```

## 插入一条struct对象记录
```
type object struct {
    Value int
}
kv.PutObject([]byte("testkey"), object{1}, 0)
```

## 插入一条struct对象以json字符串保存记录
```
type object struct {
    Value int
}
kv.PutJson([]byte("testkey"), object{1}, 0)
```

## 设置一条已存在记录并8秒后超时自动删除
```
kv.SetTTL([]byte("hello1"), 8)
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

## 指定key取一条记录, 按struct对象返回
```
var o object
v, err := kv.GetObject([]byte("hello1"), o)
if err != nil {
    fmt.Println(err)
}
fmt.Println(string(v.Key), v.Object)
```

## 指定key取一条记录, 按struct对象json字符串保存的记录返回
```
var o object
v, err := kv.GetJson([]byte("hello1"), o)
if err != nil {
    fmt.Println(err)
}
fmt.Println(string(v.Key), v.Object)
```

## 返回全库的Key数据
```
all := kv.AllKeys()
for _, k := range all {
    fmt.Println(k)
}
```

## 返回所有记录，并以struct对象返回
```
type object struct {
    Value int
}
var o object
all := kv.AllByObject(o)
for _, v := range all {
    fmt.Println(string(v.Key), v.Object)
}
```

## 返回所有记录，并以struct对象的json字符串反序列化返回
```
type object struct {
    Value int
}
var o object
all := kv.AllByJson(o)
for _, v := range all {
    fmt.Println(string(v.Key), v.Object)
}
```

## 返回所有K,V数据
```
all := kv.AllByKV()
for _, v := range all {
    fmt.Println(string(v.Key), string(v.Value))
}
```

## keys start with filter and struct by value
```
//写入数据
kv.PutObject([]byte("key1"), object{1}, 0)
kv.PutObject([]byte("key2"), object{2}, 0)
kv.PutObject([]byte("ke"), object{3}, 0)
//读取数据
type object struct {
	Value int
}
var o object
all, err := kv.KeyStartByObject([]byte("key"), o)
if err !=nil{
	fmt.Println(err)
}
for _, v := range all {
	fmt.Println(string(v.Key), v.Object)
}
```

## 按key范围取数据
```
type object struct {
    Value int
}
var o object
all, err := kv.KeyRangeByObject([]byte("ke"),[]byte("key1"), o)
if err !=nil{
    fmt.Println(err)
}
for _, v := range all {
    fmt.Println(string(v.Key), v.Object)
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

## QUEUE LIST (FIFO)
## open or create queue
```
dir, err := filepath.Abs(filepath.Dir(os.Args[0]))
if err != nil {
	panic(err)
}
queue, err := yiyidb.OpenQueue(dir + "/queuedata")
if err != nil {
	fmt.Println(err)
	return
}
defer queue.Close()
```

## enqueue push string
```
item, err = q.EnqueueString("value")
```

## enqueue push object
```
type object struct {
	Value int
}
item, err = q.EnqueueObject(object{Value:1})
```

## enqueue push []byte 
```
item, err := q.Enqueue([]byte("value"))
if err != nil{
	t.Error(err)
}
fmt.Print(string(item.Value))
```

## enqueue push batch of []byte
```
vals := make([][]byte, 0)
for i := 1; i < 500; i++ {
	vals = append(vals, []byte("test values" + strconv.Itoa(i)))
}

err = q.EnqueueBatch(vals)
if err != nil {
	t.Error(err)
}

item, err := q.PeekByID(499)
if err != nil {
	t.Error(err.Error())
}
if string(item.Value) != "test values499"{
	t.Error("not encode all")
}
```

## dequeue pop item
```
deqItem, err := q.Dequeue()
if err != nil {
	fmt.Println(err)
}
fmt.Println(string(deqItem.Value))
```

## peek get item (just see get on by auto remove it)
```
peekItem, err := q.Peek()
if err != nil {
	fmt.Println(err)
}
fmt.Println(string(peekItem.Value))
```

## peekbyoffset
```
peekFirstItem, err := q.PeekByOffset(0)
if err != nil {
	fmt.Println(err)
}
fmt.Println(string(peekFirstItem.Value))
```

## update queue item bytes value
```
updatedItem, err := q.Update(item.ID, []byte(newCompStr))
if err != nil {
	fmt.Println(err)
}
fmt.Println(string(updatedItem.Value))
```

## update queue item string value
```
updatedItem, err := q.UpdateString(item.ID, "new values")
if err != nil {
	fmt.Println(err)
}
fmt.Println(string(updatedItem.Value))
```

## update queue item object value
```
type object struct {
	Value int
}
updatedItem, err := q.UpdateObject(item.ID, object{Value:1})
if err != nil {
	fmt.Println(err)
}
var obj object
if err := updatedItem.ToObject(&obj); err != nil {
	fmt.Println(err)
}
```

## More sameple code in project *_test.go files

## Perfromace 
## Enqueue or insert kv list bench test
300,000	      5865ns/op	     516B/op	       9allocs/op
## Dequeue or get kv list bench test
200,000	     14379ns/op	    1119B/op	      20allocs/op

## Authors

@jacoblai

## Thanks

* syndtr, github.com/syndtr/goleveldb

