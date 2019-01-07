## 注册界面<img src="https://github.com/lengjiayi/LifeOnMars/blob/master/media/wikimedia/login.png"  width="30%" height="30%" align="right">
<br>

登陆界面包含三个区域，用户信息输入区域、下方的提示文本框和中间的火箭按钮。
* 用户信息输入区域为一个**UIView**控件**loginInfo**，其包括了昵称输入框、性别选择器、分割线和边框。
    * 姓名输入框即为一个普通的**UITextField**,在输入有效内容前禁止退出。
    * 性别选择框为两个**UIButton**，当被点击时会变为蓝色并将另一个按钮变为白色。
    * 为了显示分割线和边框重写了`override func draw(_ rect: CGRect)`方法，通过绘制直线和圆弧实现。
<br>

* 下方提示文本框为一个半透明**UITextField**控件，禁用了用户输入。
<br>

* 火箭图标为一个**UIButton**，一共使用了下列三个贴图： <br>
<img src="https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/Assets.xcassets/Login/rocketSilent.imageset/silent.png"><img src="https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/Assets.xcassets/Login/rocketPrepare.imageset/rocket.png"><img src="https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/Assets.xcassets/Login/rocketGo.imageset/rocketGo.png">
    * 通过三个贴图的切换实现了火箭的喷射动画，当点击此按钮时会执行一段动画模拟火箭发射之后通过segue切换到下一个界面。 <br>
>**相关文件：**<br>
[注册信息框](https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/loginInfo.swift) - [ViewController](https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/LoginViewController.swift)


***

## 位置选择界面<img src="https://github.com/lengjiayi/LifeOnMars/blob/master/media/wikimedia/province.png"  width="30%" height="30%" align="right">
<br>

* 位置选择界面是通过一个**UITableView**实现的，每个单元格都是可展开/收起的。
<br>

* 为实现展开/收起功能需要其控制器(**provinceTableViewController**)使用一个**Bool**数组`var selected:[Bool]`保存每个单元格当前是否处于展开状态，并在某个单元格被点击时重置其状态。
<br>

* 可展开的单元格实际上即具有两种高度，当处于收起状态时其高度很小，不会显示下方的详细信息，当处于展开状态时高度为完整单元格的高度，即可以展示全部信息。
<br><br><br>

```swift
//此函数会在任意单元格被选择时调用
override func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
    //切换该单元格的展开/收起状态
    selected[indexPath.row] = !selected[indexPath.row]
    //重新刷新该单元格的UI
    tableView.reloadRows(at: [indexPath], with: .automatic)
}
```
并需要为显示单元格的函数添加当前状态的判断：
```swift
override func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat {
    var height:CGFloat = 44
    if(selected[indexPath.row]){
        //如果此单元格处于展开状态则其高度要变为完全高度
        height += infoheight[indexPath.row]
    }
    //返回值为此单元格的高度
    return height        
}
```
所有单元格的详细信息是在[provinceInfo.plist](https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/provinceInfo.plist)文件中储存的，并且具有一个该位置的卫星图，因此不同单元格的描述文字+图片的高度不同，使用一个数组`var infoheight : [CGFloat]`储存所有单元格的高度，并在初始化每一个单元格时更新其完整高度。 <br><br>
这里使用如下方法获得描述信息字符串所需的矩形高度：
```swift
        let size = info.boundingRect(with: CGSize(width: InfoLabel.frame.width, height: 8000), options: .usesLineFragmentOrigin, attributes: [NSAttributedStringKey.font: InfoLabel.font], context: nil)
```

<br>

>**相关文件：**<br>
[TableView](https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/provinceTableViewController.swift) - [TableViewCell](https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/provinceTableViewCell.swift) - [地理位置信息](https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/provinceInfo.plist)
<br>

***

## 连接界面<img src="https://github.com/lengjiayi/LifeOnMars/blob/master/media/wikimedia/connect.png"  width="30%" height="30%" align="right">
<br>

* 在这个界面中会使用蓝牙连接功能，因此包含了**ViewController**具有一个一对蓝牙控制器**btCenter**和**btCommon**，蓝牙原理见[Connection](https://github.com/lengjiayi/LifeOnMars/wiki/Connection)
<br>

* 此界面由四个部分组成，右上方显示其他用户身份信息的区域、外星人图标、提示气泡和下方的"下一个"按钮。
    * 用户身份区域和注册界面的loginInfo实现类似，通过重写draw方法绘制边框和分割线。
    * 外星人点击后会通过Segue切换到下一个界面。
    * 提示气泡同样通过重写draw方法绘制
    * 下一个为一个按钮，当点击后会更新用户身份信息为btCenter外设信息数组中的下一个用户信息。
<br>

>**相关文件：**<br>
[ViewController](https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/connectionViewController.swift) - [气泡提示框](https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/hitsView.swift) - [用户信息框](https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/friendInfoBar.swift)<br>

***

## 通讯界面（主界面）<img src="https://github.com/lengjiayi/LifeOnMars/blob/master/media/wikimedia/main3.png"  width="30%" height="30%" align="right">
<br>

* 此界面包含四个原件：**输入框、"断开连接"按钮、外星人图标、波形动态图**和两个隐藏原件：**信息弹窗、冲击波**。
    * **输入框**为普通的**UITextField**，不过为了方便使用，当用户进入编辑模式后会执行一段动画将整个界面上移使得输入框处于屏幕中心。
    ```swift
        func //等待版本更新
    ```
    * **"断开连接"按钮**即为普通的**UIButton**，点击后通过`UIView.dispose`方法返回连接界面。
    * **外星人图标**为一个UIImage，为其添加了手势，当 ~~向两侧滑动~~ 点击时会向已连接的另一台设备发送输入的信息并通过Translator转化为火星文文字和语音。原理见[Translator](https://github.com/lengjiayi/LifeOnMars/wiki/MarsTranslator)
        * 外星人图标实际上是由两部分组成的，即身体和嘴。嘴可以在说话时展示一个逐帧动画，实现可见[代码及注释](https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/mouthView.swift)。
    * 对于波形图为一个具有动画的UIView，包含三个不同振幅波长和一个边框四个**CAShapeLayer**，动画效果通过**Timer.scheduledTimer**实现。
        ```swift
        //当前振幅与实际振幅的比值，用于开始/结束动画
        var Wrate:CGFloat = 0.0
        //flat为true时振幅比例0%，会显示一条直线
        var flat:Bool = true{
            didSet{
                if flat{
                    Wrate = 1.0
                }else{
                    Wrate = 0.0
                }
            }
        }

        //每隔0.1s刷新一次四层Layer
        let timer = Timer.scheduledTimer(timeInterval: 0.1, target: self, selector: #selector(handleTimer), userInfo: nil, repeats: true)
        RunLoop.current.add(timer, forMode: .commonModes)
        @objc private func handleTimer()
        {
            //如果正处于开始阶段，需要将振幅从0%增加到100%
            if !flat && Wrate < 1.0{
                Wrate += 0.2
                if Wrate > 1.0{
                    Wrate = 1.0
                }
            }
            //如果正处于结束阶段，需要将振幅从100%增加到0%
            if flat && Wrate > 0{
                Wrate -= 0.2
                if(Wrate < 0){
                    Wrate = 0
                }
            }
            //绘制三个不同振幅的波形图
            let path1 = UIBezierPath()
            let path2 = UIBezierPath()
            let path3 = UIBezierPath()
            path1.move(to: CGPoint(x: margin, y: frame.height/2))
            path2.move(to: CGPoint(x: margin, y: frame.height/2))
            path3.move(to: CGPoint(x: margin, y: frame.height/2))
            waveLayer1.strokeColor = getRandomColor().cgColor
            waveLayer2.strokeColor = getRandomColor().cgColor
            waveLayer3.strokeColor = getRandomColor().cgColor
            var h1:CGFloat = 0
            var h2:CGFloat = 0
            var h3:CGFloat = 0
            let dx:CGFloat = (frame.width - 2*margin) / 30
            //随机生成30个振幅值连接成一个波形图
            for _ in 1...30{
                h1 = (CGFloat(Int(arc4random()%100)+1) - 50)*Wrate
                h2 = (CGFloat(Int(arc4random()%50)+1) - 25)*Wrate
                h3 = (CGFloat(Int(arc4random()%20)+1) - 10)*Wrate
                h1 = h1 / 100 * (frame.height - margin * 2) + frame.height/2
                h2 = h2 / 100 * (frame.height - margin * 2) + frame.height/2
                h3 = h3 / 100 * (frame.height - margin * 2) + frame.height/2
                path1.addLine(to: CGPoint(x: path1.currentPoint.x + dx, y: h1))
                path2.addLine(to: CGPoint(x: path2.currentPoint.x + dx, y: h2))
                path3.addLine(to: CGPoint(x: path3.currentPoint.x + dx, y: h3))
            }
            waveLayer1.path = path1.cgPath
            waveLayer2.path = path2.cgPath
            waveLayer3.path = path3.cgPath
            //绘制彩色边框
            ...
        }

        ```
        * 在使用**audioHandler**合并音频文件时会得到音频的时长，因此可以设置定时器在音频播放完毕后结束波形动画。
        ```swift
        //获得合并后的wav文件和时长
        let (duration,tmpdata) = audio.mergeWav(hexArray)
        if tmpdata != nil{
            audioPlayer = try! AVAudioPlayer(data: tmpdata!)
            audioPlayer.prepareToPlay()
            audioPlayer.play()
            //在播放后结束波形动画
            perform(#selector(silence), with: self, afterDelay: duration)
            //清空输入框
            inputTextField.text = ""
        }

        @objc private func silence(){
            // stop playing wave
            self.audioWave.flat = true
            // close the mouth
            mouth?.state = .slience
            Disapear()
        }
        ```
    * **信息弹窗**默认状态下为隐藏的，只有当发送信息/受到信息时才会通过渐变动画出现/消失。
    * **冲击波**为默认状态下同样为隐藏的，在点击**外星人**会从屏幕下方火星中心开始发出一个冲击波直到渐变减弱到消失。

>**相关文件：**<br>
[ViewController](https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/mainViewController.swift) - [波形图](https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/AudioWaveView.swift) - [信息弹窗](https://github.com/lengjiayi/LifeOnMars/blob/master/LifeOnMars/LifeOnMars/bubbleLogView.swift)