# 工程文件地址
git clone https://github.com/Bairong-Xdynamics/VoiceAI-Embedded.git


# tips
打开ESP Powershell 
cd D:\AI-agent\VoiceAI-Embedded\examples\espressif\esp32s3\esp32s3_webrtc
idf.py menuconfig          # 选择 Wakenet model with AFE
idf.py fullclean           # 清理缓存
idf.py build               # 重新编译
idf.py flash       # 烧录
idf.py monitor  #监控