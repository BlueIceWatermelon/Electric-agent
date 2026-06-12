# ESP32-S3 Edge Voice AI Agent (小电同学)

![ESP-IDF Version](https://img.shields.io/badge/ESP--IDF-v5.5.4-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Platform](https://img.shields.io/badge/Platform-Bairong--Baigong-orange.svg)

本项目是一个部署在 **ESP32-S3** 硬件开发板上的边缘端语音人工智能体（Agent）——**“小电同学”**。项目采用端云协同架构：设备端负责本地唤醒词过滤、双向流式音频传输；云端大模型（基于 `azure-gpt-4o` 部署在百融百工智能体平台）结合垂直行业 RAG（检索增强生成）电力安全规程知识库，为电力巡检和现场作业人员提供即时、严谨的免手操作规程语音解答。

---

## 🔗 工程文件地址

本工程开源代码已托管于 GitHub 仓库：
👉 [https://github.com/Bairong-Xdynamics/VoiceAI-Embedded.git](https://github.com/Bairong-Xdynamics/VoiceAI-Embedded.git)

---

## 🛠️ 硬件引脚接线说明

为了使固件能够正常采集人声并播放语音，请在面包板上按照以下引脚映射完成硬件搭接：

| 模块名称 | 芯片/型号 | ESP32-S3 管脚连接 (GPIO) | 供电及其他 (VCC/GND) |
| :--- | :--- | :--- | :--- |
| **主控板** | ESP32-S3-WROOM-1 | —— | GND 接负极冷轨（蓝色线） |
| **显示屏** | SSD1306 OLED (I2C) | **SDA** $\rightarrow$ GPIO18, **SCL** $\rightarrow$ GPIO17 | VCC $\rightarrow$ 3.3V, GND $\rightarrow$ GND |
| **麦克风** | I2S IN 硅麦模块 | **WS** $\rightarrow$ GPIO15, **SD** $\rightarrow$ GPIO16, **SCK** $\rightarrow$ GPIO14 | VCC $\rightarrow$ 3.3V, GND $\rightarrow$ GND |
| **功放模块**| MAX98357A (I2S OUT) | **LRC** $\rightarrow$ GPIO41, **DIN** $\rightarrow$ GPIO42, **BCLK** $\rightarrow$ GPIO40 | Vin $\rightarrow$ 5V, GND $\rightarrow$ GND |

---

## 🚀 快速上手与固件编译 (WebRTC 版本)

请确保您的 Windows 环境下已经成功安装并部署了官方 **`ESP-IDF v5.5.4 Offline Installer`** 编译链。

### 💡 编译与烧录步骤

请按以下指令顺序在本地终端中进行配置、编译与烧录（推荐使用设备右侧的 USB 烧录串口）：

1. **打开 ESP Powershell 终端**
   双击桌面上的 `ESP-IDF 5.5 PowerShell` 图标。

2. **进入 WebRTC 目标工程目录**
   ```powershell
   cd D:\AI-agent\VoiceAI-Embedded\examples\espressif\esp32s3\esp32s3_webrtc
   ```

3. **选择唤醒与降噪硬件模型**
   ```powershell
   idf.py menuconfig
   ```
   > 📌 **菜单配置提示**：在 `menuconfig` 菜单界面中，进入 `Xiaozhi Assistant` 设置。请在此处勾选 `Wakenet model with AFE`（开启声学前端 AFE 算法），并配置您的 Wi-Fi SSID、密码以及专属的 `robotKey` 和 `robotToken`。

4. **清理本地编译缓存**（在更换开发板或修改 `sdkconfig` 后推荐执行）
   ```powershell
   idf.py fullclean
   ```

5. **对工程固件执行重新多核编译**
   ```powershell
   idf.py build
   ```

6. **将生成的固件一键烧录至 ESP32-S3 开发板**
   ```powershell
   idf.py flash
   ```

7. **运行串口调试监视器**（观察唤醒和云端语音交互日志）
   ```powershell
   idf.py monitor
   ```

---

## 📝 云端大模型 Agent 提示词（Prompt）工程调优

为了降低大语言模型的“虚假幻觉”，并在通过 API 实时交互时保障系统响应的流畅度，智能体开发平台中使用了以下深度优化后的系统提示词：

```text
# 核心规则
1. 【规程问答】回答必须少于 100 字。格式必须且只能固定为：“【依据 + 标准编号 + 条款】 + 直接答案”。严禁向用户追问、严禁自我思考。
2. 【排重规则】单次回复中只允许包含一个“【依据】”引导的规范回答。严禁将相似资料拆分并列输出多遍。
```

---

## ⚠️ 已知协议局限性与避坑指南

### 1. 雅格拉 WebRTC 实时流网关异步死锁
如果您在硬件提问中调用了外部天气等 API 插件（或使用了联网搜索 Web Search），大模型在等待接口返回的中间停顿期（2~5 秒）内，云端 WebRTC 媒体网关会因长时间收不到文本流发生线程挂起，从而导致开发板串口在 61 秒时报出 `Protocol: Channel timeout 61 seconds` 错误。

* **解决方法**：如上文提示词规则 3 所示，请在云端卸载所有物理天气插件，利用大模型**“系统提示词假装天气直接回复”**的流式占位方案绕过该网关协议漏洞，即可实现稳定运行。

### 2. 协议版本切换
如果您更侧重于功能检索和复杂插件联动，建议将目录切换至 `examples/espressif/esp32s3/esp32s3_ws`（即 WebSocket 版本）。该版本对延迟相对不敏感，但异步抗死锁与容错能力更为强健。