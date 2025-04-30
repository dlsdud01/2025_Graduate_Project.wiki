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
