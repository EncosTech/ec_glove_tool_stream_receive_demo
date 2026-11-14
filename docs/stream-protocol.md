# EcGlove TCP/UDP 数据协议

## 数据含义

- `angles`：PDO 换算出的原始弧度。
- `delta_angles`：`remainder(sign * (当前原始角度 - 零位原始角度), 2*pi)`，单位弧度，范围 [-pi, pi]，按最短角差处理跨界，不累计多圈。V1 每指零基 CS 0/1/3/4 取反，V2 为 3/6/9；正方向与对应模型一致，固定 offset 在做差时抵消。
- 两类角度均为 5×10 数组，行顺序 thumb、fore、middle、ring、pinky，列顺序零基 CS 0–9。
- `mediapipe`：21×3，MediaPipe 点序，单位米，URDF 根坐标系，直接采用 core 输出。需要对应版本、手侧已完成手型标定；缺少标定时该段为 null，界面显示原因，角度仍可发送。临时增量零位不会改变 MediaPipe。

每帧始终有 `left`、`right` 对象，每个对象含 `enabled`、`connected`、`glove_type`、`sample_sequence`、`timestamp_us`、`valid`、`angles`、`delta_angles`、`mediapipe`。`valid` 为 5×10 布尔矩阵。未选择/未启用/整手离线的数据段为 JSON `null`，局部无效角度元素为 `null`，通道不完整时整段 MediaPipe 为 `null`。`connected` 描述手套有效数据，不是 TCP 状态。

顶层含 `version: 1`、`sequence`、`timestamp_us`、`left`、`right`。时间戳为相对本次进程启动的单调微秒数；顶层表示本帧处理开始时间，各手表示各自采样时间，不能作为跨机器 UTC 时间。顶层序号为 uint32，回绕；重连不重置。每次启动设备时各手采样序号可以重新开始。

## 帧格式与连接状态

```text
0xEC | 0x01 | sequence:uint32 little-endian | payload_length:uint16 little-endian
     | payload: 0x11 + compact UTF-8 JSON | CRC8:uint8 | 0xCE
```

payload 长度包含消息类型字节 `0x11`，不含头尾。CRC8 多项式 0x07、初始 0、无反射、无结果异或，仅覆盖 payload。

TCP 连续写完整帧，接收端按长度拆帧；发送端处理部分写入，超时后关闭整条连接，重连不会接着发送旧半帧。连接超时 2 秒，发送超时 500 ms，失败后每秒自动重连。重连中继续采样，成功后使用最新帧；界面显示连接中、连接正常或错误及重连状态。

UDP 每个数据报为一个完整帧，本地发送成功显示 `Sending OK`，不代表接收端确认收到。发送错误显示原因并重试。单手启动失败时对应数据为 null，另一只手仍可发送；同总线故障可能影响该总线两只手。
