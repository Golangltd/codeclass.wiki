团队开发需要注意点，如下：

问题一  依赖库（包）的管理
 
问题二  线程并发问题 -- 并发安全 map操作
       
问题三  网络基础类型rpc调用注意事项
      
问题四  堆内存 -- 频繁对象申请

问题五  定时器操作  Ticker After 区别

      `func Timer() {
	ttime := time.Ticker(time.Second * 10)
	for {
		select {
		case <-ttime:
		case <-time.After(time.Second * 10):
		case <-time.Ticker(time.Second * 10):
		}
	}
	return
}`

问题六  开源项目