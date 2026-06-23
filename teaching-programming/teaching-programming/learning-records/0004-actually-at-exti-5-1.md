# 更正:David 实际看的是 5-1 EXTI 外部中断,不是 6-1 TIM

David 更正:他上一节看的是**第5章 5-1 EXTI 外部中断(中断系统理论)**,不是 6-1 TIM 定时中断。这解释了他之前闭卷的表现——我问的是 TIM 的 PSC/ARR,他答"公式好像没讲"是诚实的(EXTI 视频确实没讲定时公式),而第5题"中断让 CPU 停下手头工作去处理"答得好,正因为 5-1 讲的就是中断。

## Implications
- 当前真实位置:第5章 EXTI(中断系统/NVIC/EXTI/ISR)。先在这打地基,它是 TIM 定时中断的前置心智模型。
- 我已做的定时器课件 `lessons/0001-timer-timing-calculation.html` + 速查卡 `reference/timer-timing.html` **内容有效,但属于第6章,先封存待用**。
- 教训(给我自己):别再凭记忆假设视频章节内容。先让他闭卷暴露 gap,再按 gap 出课件,而不是先假设再出课。
- 待与 David 确认课程顺序:是 5(EXTI)→6(TIM) 顺着走,还是别的安排。
