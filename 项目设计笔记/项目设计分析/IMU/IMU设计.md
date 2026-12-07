设计参考：
[RoboMaster 机甲大师赛 陀螺仪PCB设计要点,BMI088陀螺仪PCB layout设计要点,MPU6500陀螺仪,MPU6600陀螺仪，bmi270_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV19M411s7Zo/?spm_id_from=333.337.search-card.all.click&vd_source=f463c94bb693bc70ae0b1979f04aa8aa)

## 一、供电：线性稳压器
芯片：RT9193  
带载能力：Vout=3.3V下，Iout=300mA；  
引脚说明   

| 引脚   | 功能    |
| ---- | ----- |
| VIN  | 电源输入  |
| VSS  | 接地    |
| CE   | 使能端   |
| VOUT | 电源输出端 |

## 二、磁力计
芯片：IST8310  
引脚说明：  

| 引脚   | 功能                     |
| ---- | ---------------------- |
| SCL  | IIC时钟信号                |
| AVDD | 模拟电源电压，实际使用中接供电3.3供电即可 |
| CAD0 | IIC从机地址                |
| CAD1 | IIC从机地址                |
| VPP  |                        |
| VSS  | 接GND                   |
| DVDD | 数字电源电压，实际使用中接供电3.3供电即可 |
| RSTN | 复位引脚。低电平有效，内部默认上拉。     |
| DRDY | 数据就位输出引脚               |
| SDA  | IIC数据线                 |

从机地址配置说明  
