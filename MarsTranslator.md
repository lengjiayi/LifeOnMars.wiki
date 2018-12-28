## 字符翻译
使用的字符集为32个俄文的大写字母(Karachay-Balkar Cyrillic alphabet)<br>
```swift
static let alphas = [ "A","Б","В","Г","Ґ","Д","Е","Є","Ж","З","И","І","Ї","Й","К","Л","М","Н","О","П","Р","С","Т","У","Ф","Х","Ц","Ч","Ш","Щ","Ю","Я"]
```
所有输入的讯息都以Unicode编码，因此首先将Unicode编码的字符按照奇偶映射为[0, 15]或[16,31]区间中的数组，两个Unicode字符以-1作为分隔符。
```swift
private func intToHex(_ value: Int) -> [Int]{
    var hex = [Int]()
    var tmp = value
    var even = 1
    while tmp > 0 {
        hex.insert(tmp%16 + 16 * even, at: 0)
        tmp /= 16
        even = 1 - even
    }
    hex.append(-1)
    return hex
}
```
之后按照不同省份对应的单射函数为编码后的数组添加"方言"
```swift
private func addAccent(msg hexArray: [Int], province provicneName:String) -> [Int]
```
最后将[0,31]的数组通过字符集映射为新的字符串即可完成字符的翻译。
***
## 音频生成
* 本App一共有三个wav格式语音包，分别使用South Park中的Cartman(男性), Windy(女性)和SpongeBob(彩蛋) Squarepanes为素材制作。
* 每个音频包包含32个基本音节和一个结束音节，储存在[wavs](https://github.com/lengjiayi/LifeOnMars/tree/master/LifeOnMars/LifeOnMars/wavs)子目录下。
在生成语音时需要按照"火星语数组"-音节的一一对应关系将火星语映射为音节，并在最后添加结束音节构成一个完成的句子。<br>
为了提高流畅性，需要将音节合并为一个wav文件后播放，我将对wav文件的合并操作封装到工具类audioHandler中，提供如下接口获得合并后的wav数据。
```swift
func mergeWav(_ filenames: [String]) -> (Double,Data?)
//filenames为wavs文件夹下对应语音包音节文件的文件名数组，按照需要合并的顺序排列
```
首先需要读取所有的wav文件，并将wav文件中Data段合并，使用如下函数解析wav文件并获取Data段
```swift
//将小端序解析为Int型数据
private func littleEndianToInt(_ data:Data) -> Int{
    var ret : Int = 0
    for i in 0..<data.count{
        ret *= 256
        ret += Int(data[data.count-i-1])
    }
    return ret
}

private func getAudioData(_ data: Data) -> Data{
    //由于wav文件中的属性都是使用小端序储存的，因此需要进行转化，解析出Data段的长度
    let datasize = littleEndianToInt(data.subdata(in: Range(DATA_SIZE_START...DATA_SIZE_START+3)))
    //wav文件的文件头为定长的，Data段从44字节处开始
    return data.subdata(in: Range(DATA_START...DATA_START+datasize-1))
}
```
合并所有Data段后需要为新的wav文件制作一个新的文件头，由于所有语音包文件的声道数、采样率、采样位数都一致，因此可以任取一个文件头修改文件大小和数据大小两个字段即可作为新的文件头。
```swift
var tmpbytes:[UInt8] = intToLittleEndian(outputAudio.count-8)  //获得新wav文件的大小并转化为小端序写入文件头的FILESIZE字段
for i in 0...3{
    outputAudio[FILESIZE_START+i] = tmpbytes[i]
}
tmpbytes = intToLittleEndian(datasize)  //将新Data字段大小写入DATASIZE字段
for i in 0...3{
    outputAudio[DATA_SIZE_START+i] = tmpbytes[i]
}
```
最后通过采样率和文件大小即可计算出音频的播放长度作为返回参数。 <br>
audioHandler还提供了检测文件基本信息的接口，在命令行输出文件的属性
```swift
private func checkData(_ data: Data) -> Double
/*输出格式：
            文件大小：filesize    字节
            声道数：channels
            采样率：samplerate
            每秒字节数：byterate
            每次采样字节数：bytes
            采样位数：bits
            数据大小：datasize    字节
*/
```