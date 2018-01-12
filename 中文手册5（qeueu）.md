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