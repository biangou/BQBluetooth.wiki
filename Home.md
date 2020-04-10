Welcome to the BQBluetooth wiki!

BQBluetooth 目前实现有两种数据回调方式，block和delegate，实现的功能类似，推荐使用block

#### 快速使用


```
//建立监听

BQBluetooth.blockOnPeripheralStateChange { (peripheral, state) in
    let peripherlName = peripheral.name ?? "nil name"
           
    switch state {
    case .connnetSuccesed:
        print("\(peripherlName) 连接成功")
    case .connnetFaild:
        print("\(peripherlName) 连接失败")
    case .disConnnet:
        print("\(peripherlName) 断开链接")
    default:break
    }
}
``` 



```
//开始连接

BQBluetooth.autoConnect(peripheralName: peripheralName)
```



//开始连接
BQBluetooth.autoConnect(peripheralName: peripheralName)
`
