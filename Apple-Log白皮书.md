
# Apple Log 配置文件白皮书-中文版
2023年 9月 版本 1.1

## 简介 (Introduction)
Apple Log 配置文件是一种使用对数曲线和宽色域的场景参考（scene-referred）编码。使用此类配置文件的目的是在拍摄时以最少的处理最大限度地保留视频数据。Log 拍摄素材并非用于直接观看，而是作为后期制作工作流中的源素材，通过调色（color grading）来应用所需的渲染外观和质感。这些拍摄素材由其转换函数和色彩空间来定义。

## 转换函数 (Transfer Function)
转换函数用于在与场景反射率成比例的信号和保存在视频文件中的像素值之间进行转换。Apple Log 转换函数已针对 iPhone 等移动设备中常见的传感器像素尺寸进行了优化。该函数是一条平滑过渡到抛物线的对数曲线，以便更好地捕捉负信号值，从而改善对噪声信号分量的保留。
![CleanShot 2026-01-12 at 19 14 10@2x](https://github.com/user-attachments/assets/5f91b3d7-35ea-48c4-8d4d-497ddfedca35)
![CleanShot 2026-01-12 at 19 14 52@2x](https://github.com/user-attachments/assets/6a8bbab7-2702-42f7-8e09-5999fe2babcd)

> _注：18% 的数值对应标准的 18% 灰卡反射率。_

## 编码函数 (Encoding Function)
编码函数在相机内部实现，此处提供仅供参考。该函数将线性场景反射率值转换为相机捕获的输出数据。
转换公式如下：
$$P = f(R) = \begin{cases} \gamma \cdot \log_2(R + \beta) + \delta & \text{当 } R \ge R_t \\ c \cdot (R - R_0)^2 & \text{当 } R_0 \le R < R_t \\ 0 & \text{当 } R < R_0 \end{cases}$$

**参数：**
- $R_0 = -0.05641088$  
- $R_t = 0.01$  
- $c = 47.28711236$  
- $\beta = 0.00964052$  
- $\gamma = 0.08550479$  
- $\delta = 0.69336945$  

相机捕获的场景反射率信号 $R$ 使用浮点编码表示。$R$ 值为 $0.18$ 对应于 18% 反射率参考灰卡产生的信号。

## 解码函数 (Decoding Function)
解码函数可应用于捕获的素材，以恢复线性场景反射率信号。
解码公式如下：
$$R = f^{-1}(P) = \begin{cases} 2^{\frac{P - \delta}{\gamma}} - \beta & \text{当 } P \ge P_t \\ \sqrt{\frac{P}{c}} + R_0 & \text{当 } 0 \le P < P_t \\ R_0 & \text{当 } P < 0 \end{cases}$$

**其中：**
$$P_t = c \cdot (R_t - R_0)^2$$
捕获的像素值 $P$ 使用归一化到 $[0, 1]$ 范围的浮点编码。

## 色彩空间 (Color Space)
色彩空间描述了颜色的表示方式。Apple Log 使用 **ITU-R BT.2020-2** 规范中定义的 RGB 原色和色彩空间转换矩阵。白点设定为 **D65** 照明体。

### CIE 色度坐标 (CIE Chromaticity Coordinates)

| **参数**                     | **x**  | **y**  |
| -------------------------- | ------ | ------ |
| **红色原色 (Red primary)**     | 0.708  | 0.292  |
| **绿色原色 (Green primary)**   | 0.170  | 0.797  |
| **蓝色原色 (Blue primary)**    | 0.131  | 0.046  |
| **白点 (White point - D65)** | 0.3127 | 0.3290 |

### Y'C'BC'R' 转换
RGB 与亮度-色度 $Y'C'_B C'_R$ 表示法之间的转换由以下公式管理：

$$Y' = 0.2627R' + 0.6780G' + 0.0593B'$$$$C'_B = \frac{B' - Y'}{1.8814}$$$$C'_R = \frac{R' - Y'}{1.4746}$$

_版权所有 © 2023 Apple Inc. 保留所有权利。Apple、Apple 标志和 iPhone 是 Apple Inc. 在美国及其他国家和地区的注册商标。_



# Apple Log Profile White Paper
September 2023 Version 1.1
## Introduction
The Apple Log profile is a scene-referred encoding using a logarithmic curve and a wide color gamut. The purpose of using this type of profile is to best preserve video data at capture time, with minimal processing. Log captures are not intended for direct viewing, but rather as source clips used in post-production workflows, where the desired rendering look and feel are applied during color grading. These captures are characterized by a transfer function and a color space.

## Transfer Function
The transfer function converts between the signal proportional to the scene reflectance and the pixel values saved in the movie file. The Apple Log transfer function has been optimized for sensors with pixel sizes typically found in mobile devices such as iPhone. The function is a logarithmic curve smoothly transitioning into a parabola in order to better capture negative signal values for improved preservation of the noise signal component.
![CleanShot 2026-01-12 at 19 14 10@2x](https://github.com/user-attachments/assets/5f91b3d7-35ea-48c4-8d4d-497ddfedca35)
![CleanShot 2026-01-12 at 19 14 52@2x](https://github.com/user-attachments/assets/6a8bbab7-2702-42f7-8e09-5999fe2babcd)


> _Note: The 18% value corresponds to standard 18% gray card reflectance._

## Encoding Function

The encoding function is implemented inside the camera and is provided for informational purposes only. This function converts linear scene reflection values to the output data captured by the camera.

The conversion is given by the equation:

$$P = f(R) = \begin{cases} \gamma \cdot \log_2(R + \beta) + \delta & \text{if } R \ge R_t \\ c \cdot (R - R_0)^2 & \text{if } R_0 \le R < R_t \\ 0 & \text{if } R < R_0 \end{cases}$$

**Parameters:**

- $R_0 = -0.05641088$  
    
- $R_t = 0.01$  
    
- $c = 47.28711236$  
    
- $\beta = 0.00964052$  
    
- $\gamma = 0.08550479$  
    
- $\delta = 0.69336945$  
    

The scene reflection signal $R$ captured by the camera is represented using a floating point encoding. The $R$ value of $0.18$ corresponds to the signal produced by an 18% reflectance reference gray chart.

## Decoding Function

The decoding function can be applied to the captured footage in order to recover the linear scene reflection signal.

The decoding function is given by the equation:

$$R = f^{-1}(P) = \begin{cases} 2^{\frac{P - \delta}{\gamma}} - \beta & \text{if } P \ge P_t \\ \sqrt{\frac{P}{c}} + R_0 & \text{if } 0 \le P < P_t \\ R_0 & \text{if } P < 0 \end{cases}$$

**Where:**

$$P_t = c \cdot (R_t - R_0)^2$$

The captured pixel value $P$ is using a floating point encoding normalized to the $[0, 1]$ range.

## Color Space

The color space describes how colors are represented. Apple Log uses RGB primaries and color space conversion matrices as defined in the **ITU-R BT.2020-2** specification. The white point is set to the **D65** illuminant.

### CIE Chromaticity Coordinates

|   |   |   |
|---|---|---|
|**Parameter**|**x**|**y**|
|**Red primary (R)**|0.708|0.292|
|**Green primary (G)**|0.170|0.797|
|**Blue primary (B)**|0.131|0.046|
|**White point (D65)**|0.3127|0.3290|

### Y'C'BC'R' Conversion

The conversion between the RGB and luminance-chrominance $Y'C'_B C'_R$ representation is governed by the following formula:

$$Y' = 0.2627R' + 0.6780G' + 0.0593B'$$$$C'_B = \frac{B' - Y'}{1.8814}$$$$C'_R = \frac{R' - Y'}{1.4746}$$

_Copyright © 2023 Apple Inc. All rights reserved. Apple, the Apple logo, and iPhone are trademarks of Apple Inc., registered in the U.S. and other countries and regions._