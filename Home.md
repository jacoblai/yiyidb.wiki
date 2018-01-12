## 功能支持

* 纯golang编写
* 10亿级数据量支持
* 集成先进先出数据队列
* 支持KV集合 (z-list有序集合，主键允许重复)
* 支持 TTL 超时自动删除及通知事件
* 支持嵌入式设备OpenWrt等系统 (ARM/MIPS)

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
