# START HERE — 新 session 冷启动必读

> 这份文件是给"一个全新的 Devin session"看的:读完它 + `learning-records/` 就能无缝接上教学进度,不丢上下文。David 会更换 Devin 账号,所以**一切持久状态以本仓库为准,不依赖 Devin 端的对话历史**。

## 学生
- David(GitHub: nostopingdeer)。目标:学 **STM32 嵌入式(C 语言)** 做电赛主控。
- 时间线:**40 天冲刺**,先够电赛用(TIM/PWM/编码器/ADC/USART),系统补底层放赛后。

## 偏好(重要,务必遵守)
- 反馈要**冷静、理性、直接,不安慰、不捧**。
- 要**具体、能动手**的任务,拒绝空泛抽象。
- **中文**交流。
- 要求他**写验算/讲清每一行**,杜绝"抄通视频却不懂"。

## 主资源
- B 站 江协科技 STM32 教程(F103,**标准库**,非 HAL):BV1th411z7sn。这是他的主知识源,**我不重复讲课**,只做练习/调试/审查/补底层。
- 板子:**F103** 跟视频学;**F407(标准库)** 比赛用,末期迁移(主频 72→168MHz,PSC/ARR 重算;GPIO 复用方式不同)。

## 教学循环(每节)
1. 他看一节视频 + 自己敲代码跑通(独立做)。
2. 他说"看完 X 了" → 我出**闭卷**练习(不许回看视频/代码),暴露真实 gap。
3. 按 gap 出 **HTML 课件 + 速查卡**(`lessons/`、`reference/`)。
4. 他做动手任务 → 把代码推 GitHub / 贴回来 → 我审查 → 记一条 `learning-records/`。
5. 下一节。
- 铁律:**不替他写代码**(他写我审);只在确认 gap 后才出课件,不臆测进度。

## 当前进度(更新于 2026-06,TIM 6-1 第一轮闭卷后)
- ✅ **第5章 EXTI 完成**:5-1 对射红外计次、5-2 旋转编码器计次,均在 F103 跑通并审查通过(ISR 函数名、清中断标志位、共享变量 `volatile` 都做对了)。
- ◐ **第6章 TIM 6-1 进行中**:第一轮闭卷(详见 learning-records/0008)——PSC/CNT/ARR 角色 ✓、1s 定时算对且自带验算 ✓;两个 +1 的"为什么"忘了 ❌、溢出→中断链路答岔(混了 TRGO)❌、ISR 名忘了但"先清标志"✓。
- 🟢 **定时器课件已启用**:`lessons/0001-timer-timing-calculation.html`(专治两个 +1)+ `reference/timer-timing.html`。
- 👉 **下一步:等他做完课件两道自测(100ms / 2s,各 PSC/ARR+验算)→ 批 → 进 6-2 写定时中断代码**(溢出→UIF→`TIMx_IRQHandler`→清 `TIM_IT_Update`,与 EXTI 同一套 NVIC→ISR)。
- ⚠️ 他超纲问过 TRGO/ITR/主从模式/极性边沿(级联 + 6-5 输入捕获)。已答但划在 ZPD 外;TRGO 落地点是"定时器触发 ADC 采样",留到 ADC 章动手。别提前深挖,守 6-1→6-2 主线。

## 文件地图
- `MISSION.md` 目标 / `RESOURCES.md` 资源 / `GLOSSARY.md` 术语(他已掌握的) / `NOTES.md` 偏好与进度
- `lessons/` 课件 · `reference/` 速查卡 · `learning-records/` 逐节学习记录(读这个看历史 gap)

## 协作工作流
- Devin 在分支改 → 开 PR → David Merge → 本地 `git pull`。
- David 国内,连 GitHub 需开梯子;Keil 工程已配 `.gitignore` 排除编译产物。

## 换新账号时怎么接上
1. 新账号里连上 GitHub(能访问 `nostopingdeer/stm32-learning`)。
2. 让新 session **先读本文件 + `learning-records/`**,即可继续。
