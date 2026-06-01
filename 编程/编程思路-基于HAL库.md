## “机器人电机驱动控制框架”

代码采用：

```text
STM32CubeMX + HAL
```

---

# 一、目标

实现：

| 功能        | 说明     |
| --------- | ------ |
| PWM调速     | 控制电机速度 |
| ADC-DMA采样 | 实时采集电流 |
| 过流保护      | 超限自动关闭 |
| 多路电机      | 支持4路扩展 |

---

# 二、硬件映射

# PWM输出

| 电机 | PWM | 定时器 |
|---|---|
| MOTOR1 | TIM1_CH1 | PE9 |
| MOTOR2 | TIM1_CH2 | PE11 |
| MOTOR3 | TIM1_CH3 | PE13 |
| MOTOR4 | TIM1_CH4 | PE14 |

# EN使能

| 电机  | GPIO  |
| --- | ----- |
| EN1 | GPIOA |
| EN2 | GPIOB |

# ADC采样

| 信号       | ADC通道    |
| -------- | -------- |
| CURRENT1 | ADC1_CH0 |
| CURRENT2 | ADC1_CH1 |
| CURRENT3 | ADC1_CH2 |
| CURRENT4 | ADC1_CH3 |

---

# 三、PWM调制程序（HAL）

# 1. PWM初始化

CubeMX配置：

| 项目        | 参数             |
| --------- | -------------- |
| TIM1      | PWM Generation |
| PWM频率     | 20kHz          |
| 计数模式      | Up             |
| Prescaler | 0              |


# PWM频率计算

PWM公式：

```math
f_{PWM}=\frac{f_{TIM}}{(PSC+1)(ARR+1)}
```

例如：

```text
TIMCLK = 168MHz
PSC = 0
ARR = 8399
```

得到：

```text
20kHz PWM
```

适合电机驱动。

---

# 2. PWM启动代码

```c
/* USER CODE BEGIN Includes */
#include "main.h"
/* USER CODE END Includes */

extern TIM_HandleTypeDef htim1;

void Motor_PWM_Start(void)
{
    HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_1);
    HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_2);
    HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_3);
    HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_4);
}
```

---

# 3. PWM占空比设置

```c
void Motor_SetSpeed(uint8_t motor, uint16_t duty)
{
    if(duty > 8399)
        duty = 8399;

    switch(motor)
    {
        case 1:
            __HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_1, duty);
            break;

        case 2:
            __HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_2, duty);
            break;

        case 3:
            __HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_3, duty);
            break;

        case 4:
            __HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_4, duty);
            break;
    }
}
```

---

# 4. 电机使能控制

```c
#define EN1_GPIO_Port GPIOA
#define EN1_Pin       GPIO_PIN_0

void Motor_Enable(void)
{
    HAL_GPIO_WritePin(EN1_GPIO_Port, EN1_Pin, GPIO_PIN_SET);
}

void Motor_Disable(void)
{
    HAL_GPIO_WritePin(EN1_GPIO_Port, EN1_Pin, GPIO_PIN_RESET);
}
```

---

# 四、ADC + DMA 电流采样程序

# 1. ADC-DMA 架构

数据流：

```text
CURRENTx
   ↓
ADC1
   ↓
DMA
   ↓
adc_buffer[]
```

DMA自动搬运：

* CPU零干预
* 实时采样

---

# 2. CubeMX配置

## ADC

| 项目         | 参数     |
| ---------- | ------ |
| Scan Mode  | ENABLE |
| Continuous | ENABLE |
| DMA        | ENABLE |
| Channel数   | 4      |

## DMA

| 参数         | 配置       |
| ---------- | -------- |
| Mode       | Circular |
| Data Width | Halfword |


# 3. ADC DMA缓冲区

```c
#define ADC_CHANNEL_NUM 4

uint16_t adc_buffer[ADC_CHANNEL_NUM];
```

---

# 4. 启动ADC DMA

```c
extern ADC_HandleTypeDef hadc1;

void ADC_DMA_Start(void)
{
    HAL_ADC_Start_DMA(&hadc1,
                     (uint32_t*)adc_buffer,
                     ADC_CHANNEL_NUM);
}
```

# 5. 电流值读取

假设：

```text
3.3V -> 3.24A
12bit ADC
```

ADC换算：

```math
I=\frac{ADC}{4095}\times3.24A
```

# 代码实现

```c
float Motor_GetCurrent(uint8_t motor)
{
    uint16_t adc;

    adc = adc_buffer[motor - 1];

    return ((float)adc / 4095.0f) * 3.24f;
}
```

---

# 五、过流保护程序

# 1. 过流保护逻辑

系统目标：

```text
电流 > 阈值
      ↓
关闭PWM
      ↓
关闭EN
      ↓
进入保护状态
```

---

# 2. 过流阈值

暂定：

```text
3A
```

# 3. 过流检测任务

```c
#define CURRENT_LIMIT 3.0f

uint8_t motor_fault = 0;

void Motor_Protection_Task(void)
{
    float current;

    current = Motor_GetCurrent(1);

    if(current > CURRENT_LIMIT)
    {
        motor_fault = 1;

        /* 关闭PWM */
        __HAL_TIM_SET_COMPARE(&htim1,
                              TIM_CHANNEL_1,
                              0);

        /* 关闭驱动 */
        Motor_Disable();
    }
}
```

---

# 4. 故障恢复

```c
void Motor_Fault_Reset(void)
{
    motor_fault = 0;

    Motor_Enable();
}
```

---

# 六、PWM同步ADC采样

普通ADC采样：存在PWM噪声

## “PWM中心点采样”

# 原理

PWM中点：电流最稳定。因此：

```text
TIM1 Update Event
      ↓
触发ADC
```

# CubeMX配置

ADC Trigger：

```text
TIM1_TRGO
```

# 优势

| 普通采样 | 同步采样 |
| ---- | ---- |
| 噪声大  | 噪声小  |
| 抖动明显 | 数据稳定 |
| 容易误判 | 精度高  |

---

# 七、推荐：软件低通滤波

电机电流：噪声很大。建议：滑动平均

# 代码实现

```c
float Current_Filter(float input)
{
    static float output = 0;

    output = 0.9f * output
           + 0.1f * input;

    return output;
}
```

---

# 八、推荐：PID 调速框架

机器人需要形成速度闭环

# PID框架

```c
typedef struct
{
    float kp;
    float ki;
    float kd;

    float err;
    float last_err;

    float integral;

}PID_TypeDef;
```

# PID输出PWM

```c
float PID_Calc(PID_TypeDef *pid,
               float target,
               float measure)
{
    float out;

    pid->err = target - measure;

    pid->integral += pid->err;

    out = pid->kp * pid->err
        + pid->ki * pid->integral
        + pid->kd * (pid->err - pid->last_err);

    pid->last_err = pid->err;

    return out;
}
```

---

# 九、AI 建议


# 1. PWM频率推荐

| 场景   | 推荐       |
| ---- | -------- |
| 有刷电机 | 20kHz    |
| 舵机   | 50Hz     |
| BLDC | 20~40kHz |

# 2. ADC采样频率

建议：10kHz
过高：
* CPU压力大
* DMA压力大

# 3. 必须加入死区时间

若使用H桥：必须：

```text
Deadtime
```

否则：

```text
上下MOS直通
```

会炸MOS。

# 4. 推荐使用高级定时器TIM1/TIM8

因为支持：

| 功能                | 作用   |
| ----------------- | ---- |
| Deadtime          | 防直通  |
| Break             | 紧急关闭 |
| Complementary PWM | 半桥   |

---

# 十、最终架构

最终推荐：

```text
TIM1 PWM
   ↓
DRV8251A
   ↓
Motor
   ↓
IPROPI
   ↓
ADC + DMA
   ↓
Current Loop
   ↓
Over Current Protection
```

形成：“闭环电机驱动系统”