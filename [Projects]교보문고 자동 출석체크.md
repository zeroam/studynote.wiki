## 교보문고에 자동으로 로그인해서 출석체크

- 셀레니움 헤드리스 모드로 실행(리눅스 cli 환경에서 실행가능)

```py
#!/usr/bin/env python
from selenium import webdriver

USER = "교보문고 아이디"
PASS = "교보문고 비밀번호"

options = webdriver.ChromeOptions()
options.add_argument('headless') # 헤드리스 모드
options.add_argument('window-size=1920x1080') # 가상의 화면 크기

driver = webdriver.Chrome('chromedriver', options=options)
driver.implicitly_wait(3) # 암묵적으로 웹 자원을 (최대) 3초 기다리기

# 로그인
driver.get("http://www.kyobobook.co.kr/login/login.laf")
driver.find_element_by_id("memid").send_keys(USER)
driver.find_element_by_id("pw").send_keys(PASS)
driver.find_element_by_xpath('//*[@id="login_zone1"]/p[2]/input').click()
driver.implicitly_wait(3) # 암묵적으로 웹 자원을 (최대) 3초 기다리기

# 출석체크 페이지 이동
driver.get("http://www.kyobobook.co.kr/prom/2017/book/170103_dailyCheck.jsp")
driver.implicitly_wait(3)

# 출석체크 이미지 클릭
driver.find_element_by_xpath('//*[@id="wrap"]/div[3]/div[2]/div[2]/a/img').click()
driver.implicitly_wait(3)

driver.quit()
```

