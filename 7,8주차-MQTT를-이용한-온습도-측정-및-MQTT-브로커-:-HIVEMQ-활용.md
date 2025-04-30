# 7주차 MQTT 브로커 활용 온습도 측정

라즈베리파이에서 측정한 데이터를 인터넷상 송신을 하기 위해서는 MQTT 브로커를 활용하여 읽도록 할 예정
 
## 필수 라이브러리 설치
`sudo apt update`

`sudo apt install python3-pip`

`pip3 install paho-mqtt Adafruit_DHT`

## MQTT 브로커 : HIVEMQ

 MQTT 브로커로 HIVE MQ를 활용
* HiveMQ Cloud에서 제공하는 MQTT 클러스터 접속 정보를 받아서 코드를 작성

![스크린샷 2025-04-16 165833](https://github.com/user-attachments/assets/abbad7e9-5e17-4d81-930e-2048ae384097)

* 데이터를 측정하기 위한 예시 코드

```python
import Adafruit_DHT
import paho.mqtt.client as mqtt
import time

SENSOR = Adafruit_DHT.DHT11
PIN = 4

MQTT_BROKER = "d129fc52b4dd48079dc5434ac3d76f27.s1.eu.hivemq.cloud"
MQTT_PORT = 8883
MQTT_TOPIC = "iot/raspberrypi/temperature"

client = mqtt.Client()

# TLS 보안 설정 추가 (중요!)
client.tls_set()

# HiveMQ Cloud는 인증 필요 - 여기엔 사용자명/비밀번호 넣어야 함
client.username_pw_set("너의 HiveMQ 사용자이름", "비밀번호")

client.connect(MQTT_BROKER, MQTT_PORT, 60)

while True:
    humidity, temperature = Adafruit_DHT.read_retry(SENSOR, PIN)
    if humidity is not None and temperature is not None:
        payload = f"Temp: {temperature:.1f}C, Humidity: {humidity:.1f}%"
        print(f"Sending payload: {payload}")
        client.publish(MQTT_TOPIC, payload)
    else:
        print("Sensor failure. Check wiring.")
    time.sleep(10)
```

## 측정 결과
* 1초마다 온습도 값을 읽어서 보여줌.



***


# 8주차 카메라 모듈을 이용한 MJPEG 스트리밍

## 필요한 준비물
1. 라즈베리파이 (모델에 상관없이)
2. Raspberry Pi Camera Module 또는 USB 카메라

## 카메라 설정

## 아래 파일에 들어가서 설정 변경
`/boot/firmware/config.txt`

![스크린샷 2025-04-30 160818](https://github.com/user-attachments/assets/8118ca69-fbba-42bf-ae18-b0bc6f0b1d50)

* Automatically load overlays for detected cameras
위 항목에서 코드 수정하기.

`camera_auto_detect=1`

`gpu_mem=128`

* 설정 변경하고 저장후 재부팅
`sudo reboot`

## 재부팅 후 카메라 테스트
예시코드 작성하여 카메라 테스트 진행
`libcamera-vid -t 10000 -o video.h264`


## MJPEG 스트리밍 시작
`mjpg_streamer -i "input_uvc.so -r 640x480 -f 30" -o "output_http.so -p 8080 -w /usr/local/www"
`