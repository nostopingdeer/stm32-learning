# EXTI 实操通关:5-1 对射红外 + 5-2 旋转编码器,代码审查通过

David 把第5章两个 EXTI 工程(5-1 对射式红外计次、5-2 旋转编码器计次)在 F103 上敲出来跑通,推到 GitHub。审查结果:

## 做对的(已成为能力,不再盯)
- ISR 函数名全对:`EXTI15_10_IRQHandler`(PB14)、`EXTI0/EXTI1_IRQHandler`(PB0/PB1)。
- **两个工程都清了中断标志位**(`EXTI_ClearITPendingBit`)——课件反复强调的第一大坑,他记住并做对了。
- 5-2 主动用了 `EXTI_GetITStatus`(我提的更优写法),方向判断逻辑正确。
- GPIO/AFIO/EXTI/NVIC 配置链路完整。

## 纠正过的
- 共享计数变量没加 `volatile`(江协视频本身的瑕疵)。指出后他给 5-1 `CountSensor_Count`、5-2 `Encoder_Count` 都补上了 `volatile`。这一条让他从"照抄视频"升到"懂为什么"。

## git/工作流副线
- 本节同时打通了 git 工作流:clone(梯子修好后)、.gitignore 排除 Keil 编译产物、add/commit -m/push。纠正了两个常见误解:① commit 失败(编辑器路径坏)导致没真正提交;② commit message 只是标签,提交内容由 `git add` 决定。

## 下一步
EXTI 章完成,进入第6章 TIM(定时器)。之前误建、封存的 timer 课件(0001-timer-timing-calculation.html,PSC/ARR/两个 +1 陷阱)此时正式启用。先让他看 6-1 定时中断,再用闭卷验 PSC/ARR/公式。
