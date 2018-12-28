## 位置选择界面<img src="https://github.com/lengjiayi/LifeOnMars/blob/master/media/wikimedia/province.png"  width="30%" height="30%" align="right">
位置选择界面是通过一个UITableView实现的，不过每个单元格都是可展开的，因此需要其控制器(provinceTableViewController)需要使用一个Bool数组`var selected:[Bool]`保存每个单元格当前是否处于展开状态，并在某个单元格被点击时重置其状态。 <br>
可展开的单元格实际上即具有两种高度，当处于收起状态时其高度很小，不会显示下方的详细信息，当处于展开状态时高度为完整单元格的高度，即可以展示全部信息。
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
所有单元格的详细信息是在provinceInfo.plist文件中储存的，并且具有一个该位置的卫星图，因此不同单元格的描述文字+图片的高度不同，使用一个数组`var infoheight : [CGFloat]`储存所有单元格的高度，并在初始化每一个单元格时更新其完整高度。