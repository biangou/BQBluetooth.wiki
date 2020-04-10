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