* LifeOnMars的通过蓝牙实现多台设备的通讯，这里使用了Swift的CoreBluetooth进行蓝牙的开发。 <br>
***
## 连接建立过程
* 1.外围设备(peripheral)创建服务、设置特征UUID，并持续广播蓝牙信号等待连接。
* 2.中心设备(centralManager)发现外围设备，检查外设运行的服务，并选择性的订阅外设（建立连接）。
* 3.中心设备可以向已定阅的外设写入数据进行通讯。
>_之前在进行设备过滤时本想通过外设名(CBAdvertisementDataLocalNameKey)进行筛选，不过后来发现设置的外设名经常会改变会默认外设名，在[stackoverflow](https://stackoverflow.com/questions/18559018/peripheral-name-doesnt-comply-to-namekey/24536249#24536249)查询发现有人说这是IOS的一个bug,所以随后只能通过对所有服务建立连接后立刻向外设发出读取数据请求，外设写入自己的描述字符串来筛选外设并获得其他用户的基本信息_

***
## 外围设备(btCommon.swift)
外围设备需要实现`CBPeripheralManagerDelegate`协议，通过新建一个`CBPeripheralManager`对象并设置Delegate实现对外设的控制。
* 首先需要检测设备当前蓝牙是否可用
    * `func peripheralManagerDidUpdateState`会在每次设备蓝牙状态改变时被调用，因此在这里检测设备状态，知道蓝牙为开启状态时进入下一步。
* 为外设创建服务并初始化特征（UUID，和characteristics）。
* 通过`startAdvertising`方法开始广播。
在此App中，中心设备成功订阅外设后会读取用户信息，因此需要实现如下响应：
```swift
/** 中心设备读取数据的时候回调 */
func peripheralManager(_ peripheral: CBPeripheralManager, didReceiveRead request: CBATTRequest) {
    // 请求中的数据，这里把文本框中的数据发给中心设备，LOM作为此Apps的标识符
    request.value = ("LOM" + info!).data(using: .utf8)
    // 成功响应请求
    peripheral.respond(to: request, withResult: .success)
}
```
***
## 中心设备(btCenter)
中心设备拥有一个外设数组保存之前找到的所有可连接外设，当中心设备检测到正在广播的外设时会调用如下函数：
```swift
func centralManager(_ central: CBCentralManager, didDiscover peripheral: CBPeripheral, advertisementData: [String : Any], rssi RSSI: NSNumber)
```
而由于前边说过的外设名称设置问题，需要对每个外设都建立连接获取基本信息。中心设备行为如下：
* 扫描并连接每个外设
* 扫描外设中的每个服务，并通过`readValue`方法请求外设中的数据，将外设和描述信息分别储存到数组中：
```swift
var pers:[CBPeripheral] = []
var infos:[String] = []
```
之后连接界面在点击**下一个**按钮时只需要循环遍历infos数组并解析信息即可。 <br>
_如果扫描到外设后不出为其添加引用（句柄），则Swift会自动释放内存销毁此外设接口，因此需要使用数组保存所有可用外设_
* 建立连接
    * 由于外设及其描述在pers和infos中下标一致，因此可以通过下标建立连接：
```swift
//根据下标订阅正在广播的外设
func link(index:Int){
    mperipheral = pers[index]
    centerManager?.connect(mperipheral!, options: nil)
}
```
* 向外设发送信息
```swift
//向外设发送字符串
func send(data: String) {
    //使用utf8编码发送
    let rawdata = data.data(using: String.Encoding.utf8)
    //mperipheral为之前选择建立连接的外设
    self.mperipheral?.writeValue(rawdata!, for: self.characteristic!, type: CBCharacteristicWriteType.withResponse)
}
```