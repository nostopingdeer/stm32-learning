![STM32 外设实验 · STM32F103C8、外部中断与编码器](docs/assets/cover.svg)

[嵌入式学习 · 软件实验](README.md)　/　[硬件设计 →](https://github.com/nostopingdeer/embedded-hardware-learning)

两个 Keil 工程都使用 **STM32F103C8**。从红外传感器的单路计数开始，再比较旋转编码器如何利用两路信号判断方向。

## 从引脚跟到屏幕

| 实验 | 触发条件 | 中断处理 | 主循环 |
| --- | --- | --- | --- |
| [5-1 对射式红外传感器](实操/5-1%20对射式红外传感器计次/project.uvprojx) | PB14 上升沿 | [EXTI14 计数加一](实操/5-1%20对射式红外传感器计次/hardware/CountSensor.c) | [读取累计值并显示](实操/5-1%20对射式红外传感器计次/User/main.c) |
| [5-2 旋转编码器](实操/5-2%20旋转编码器计次/project.uvprojx) | PB0、PB1 下降沿 | [读取另一路电平，决定增减](实操/5-2%20旋转编码器计次/hardware/Encoder.c) | [累加本次增量并显示](实操/5-2%20旋转编码器计次/User/main.c) |

两个工程都用 Keil µVision 打开对应目录下的 `project.uvprojx`，目标为 `Target 1`。源码和工程文件按实验分开存放。

### 同样叫 Get，为什么一个用赋值，另一个用加法？

`CountSensor_Get()` 返回从启动到现在的累计值，主循环直接显示。`Encoder_Get()` 取出增量后把计数清零，所以主循环需要用 `Num += Encoder_Get()` 保存总数。

例如，转动产生了 +3 的增量，随后保持不动。连续两次读取编码器会得到 +3、0，屏幕上的累计变化应当仍为 +3。这个例子用于说明读取语义。

## 课件与练习

- [EXTI 中断课件](teaching-programming/lessons/0002-exti-interrupts.html) · [中断速查](teaching-programming/reference/interrupts.html)
- [定时器计算练习](teaching-programming/lessons/0001-timer-timing-calculation.html) · [定时器速查](teaching-programming/reference/timer-timing.html)
- [术语表](teaching-programming/GLOSSARY.md) · [学习记录](teaching-programming/learning-records)

下载 HTML 文件后用浏览器打开即可查看课件。继续看 [电赛底盘双轮进度计算](https://github.com/nostopingdeer/engineering-portfolio/tree/main/projects/ball-balancer)，了解如何把脉冲计数换算成行驶进度。

---

[← 机器人与机器视觉项目集](https://github.com/nostopingdeer/engineering-portfolio)
