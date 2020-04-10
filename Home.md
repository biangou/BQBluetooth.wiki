Welcome to the BQBluetooth wiki!

BQBluetooth 目前实现有两种数据回调方式，block和delegate，实现的功能类似，推荐使用block

## 快速使用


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

## 常用委托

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

    //搜索到新蓝牙设备
    BQBluetooth.blockOnNewPeripheral { (peripheral, advertisementData, rssi) in
        let peripherlName = peripheral.name ?? "nil name"
        print("发现新设备 \(peripherlName) advertisementData \(advertisementData) rssi \(rssi)")
    }
        
    //蓝牙外设监听已就绪
    BQBluetooth.blockOnPeripheralReady { (peripheral) in     
        let peripherlName = peripheral.name ?? "nil name"
        print("已就绪 \(peripherlName)")
    }
        
    //收到数据
    BQBluetooth.blockOnBluetoothReadData { (peripheral, data) in
        let peripherlName = peripheral.name ?? "nil name"
        print("\(peripherlName) 收到数据 \(data.toString())")
    }
```
## 蓝牙设备操作

```
//连接至蓝牙外设 

//连接制定蓝牙设备
let peripheral:BQPeripheral = ...
BQBluetooth.connect(BQPeripheral: peripheral)

//推荐使用
//这个连接不需要等待扫描到固定设备后连接，可以根据蓝牙名称自动连接
BQBluetooth.autoConnect(peripheralName: "your peripheral name")


//断开连接

//根据蓝牙名称断开连接 推荐使用
BQBluetooth.disConnect(peripheralName: "your peripheral name")
//断开制定蓝牙设备
BQBluetooth.discConnect(BQPeripheral: peripheral)

```