- 날씨정보 API활용하여 날씨정보 얻기
- https://openweathermap.org 에서 api키 지급받기
- slack에 token을 지급 받고 메시지 보내기

```pyt
import requests
import json
from slackclient import SlackClient

# slack 토큰
slack_token = 'slack에서 얻은 토큰'


# 메시지 전달
def notification(sc, message):
    sc.api_call(
            'chat.postMessage',
            channel='#general',
            text=message
    )
    
def weather(city):       
    apikey = "api키"
    
    # 날짜를 확인할 도시 지정하기
    # API 지정
    api = "https://api.openweathermap.org/data/2.5/weather?q={city}&appid={key}"
    
    # 켈빈 온도를 섭씨 온도로 변환
    k2c = lambda k: k-273.15
    
    # API의 URL 구성하기
    url = api.format(city=city, key=apikey)
    print(url)
    # API에 요청을 보내 데이터 추출하기
    res = requests.get(url)
    # 결과를 JSON 형식으로 변환하기
    data = json.loads(res.text)
    
    result = ""
    # 결과 출력하기
    result += "+도시 =" + str(data["name"]) + "\n"
    result += "| 날씨 =" + str(data["weather"][0]["description"]) + "\n"
    result += "| 최저기온 =" + str(k2c(data["main"]["temp_min"])) + "\n"
    result += "| 최고기온 =" + str(k2c(data["main"]["temp_max"])) + "\n"
    
    return result

if __name__ == "__main__":
    # 부산날씨
    message = weather("Busan,KR")
    
    # 토큰으로 slack 접속
    sc = SlackClient(slack_token)
    notification(sc, message)
```

