* LifeOnMars的通过蓝牙实现多台设备的通讯，这里使用了Swift的CoreBluetooth进行蓝牙的开发。 <br>
***
## 连接建立过程
* 1.外围设备创建服务、设置特征UUID，并持续广播蓝牙信号等待连接。
* 2.中心设备发现外围设备，检查外设运行的服务，并选择性的订阅外设（建立连接）。
* 3.中心设备可以向已定阅的外设写入数据进行通讯。
>_之前在进行设备过滤时本想通过外设名(CBAdvertisementDataLocalNameKey)进行筛选，不过后来发现设置的外设名经常会改变会默认外设名，在[stackoverflow](https://stackoverflow.com/questions/18559018/peripheral-name-doesnt-comply-to-namekey/24536249#24536249)查询发现有人说这是IOS的一个bug,所以随后只能通过对所有服务建立连接后立刻向外设发出读取数据请求，外设写入自己的描述字符串来筛选外设并获得其他用户的基本信息_

***
## 外围设备(btCommon.swift)
