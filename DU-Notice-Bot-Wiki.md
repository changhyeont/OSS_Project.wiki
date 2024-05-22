# 대구대학교 공지사항 스크래핑 스크립트
-----
> ## 개요
이 문서는 대구대학교 웹사이트에서 공지사항을 스크래핑하는 Python 스크립트에 대한 설명입니다. 이 스크립트는 Selenium을 사용하여 특정 날짜(오늘)의 공지사항을 추출하여 제목과 링크를 리스트로 반환합니다. 

> ## 요구 사항
이 스크립트를 실행하기 위해서는 아래와 같은 Python 패키지가 필요합니다:

selenium
webdriver-manager

> ## 설치 방법
sh
Download
코드 복사
pip install selenium webdriver-manager
코드 설명
### 1. 라이브러리 임포트
필요한 라이브러리를 임포트합니다.

`python
Download
코드 복사`

`import datetime
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager
from selenium.webdriver.common.by import By`

### 2. 함수 정의
대구대학교 공지사항을 스크래핑하는 함수 get_all_notices를 정의합니다.

`python Download
코드 복사`

`def get_all_notices():
    # Chrome 드라이버 설정
    driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))`

    today = datetime.date.today().strftime("%Y-%m-%d")

    # 원하는 URL 열기
    driver.get('https://www.daegu.ac.kr/article/DG159/list?pageIndex=1&')

    # 모든 공지사항 요소 가져오기
    notice_elements = driver.find_elements(By.CSS_SELECTOR, '#sub_contents > div > table > tbody > tr')
    
    # 공지사항을 담을 리스트 초기화
    all_notices = []

    # 각 공지사항 요소에서 제목과 링크 추출하여 리스트에 추가
    for idx, element in enumerate(notice_elements, start=1):
        if idx <= 12:  # 12번째 공지사항은 리스트에 추가하지 않음
            continue
        title_element = element.find_element(By.CSS_SELECTOR, 'td.list_left > a')
        date_element = element.find_element(By.CSS_SELECTOR, 'td:nth-child(3)')  # 공지사항의 날짜 요소 선택
        title = title_element.text.strip()
        date = date_element.text.strip()
        link = title_element.get_attribute('href')

        if date == today:
            all_notices.append({'number': idx, 'title': title, 'link': link})
    
    # 브라우저 닫기
    driver.quit()

    return all_notices
### 3. 함수 실행 및 결과 출력
함수를 실행하여 오늘 날짜의 공지사항을 가져오고, 그 결과를 출력합니다.

python
Download
코드 복사
#### 모든 공지사항 가져오기
`notices = get_all_notices()`

> ## 결과 출력
``` 
for notice in notices:
    print(notice) 
```
* #### 동작 방식<br>
     - Chrome 드라이버 설정: webdriver.Chrome을 사용하여 Chrome 브라우저를 엽니다.<br>
     - 오늘 날짜 설정: datetime.date.today()를 사용하여 오늘 날짜를 문자열 형식으로 저장합니다.<br>
     - 웹 페이지 열기: driver.get을 사용하여 대구대학교 공지사항 페이지를 엽니다.<br>
     - 공지사항 요소 가져오기: find_elements를 사용하여 모든 공지사항 요소를 가져옵니다.<br>
* #### 공지사항 추출<br>
     - 각 공지사항 요소에서 제목과 링크를 추출합니다.<br>
     - 공지사항의 날짜가 오늘 날짜와 일치하는지 확인합니다.<br>
     - 일치하는 공지사항을 리스트에 추가합니다.<br> 
     - 브라우저 닫기: driver.quit을 사용하여 브라우저를 닫습니다.<br> 
     - 결과 반환: 오늘 날짜의 공지사항을 리스트 형태로 반환합니다.<br> 
* #### 주의 사항<br> 
     - 이 스크립트는 대구대학교 공지사항 페이지의 구조가 변경될 경우 동작하지 않을 수 있습니다. 페이지 구조가 변경되면 CSS_SELECTOR를 수정해야 합니다.<br> 
     - 크롬 드라이버가 설치되어 있어야 하며, webdriver-manager 패키지를 사용하여 자동으로 설치할 수 있습니다.<br> 
     - 이 문서를 통해 대구대학교 공지사항 스크래핑 스크립트의 사용법과 동작 방식을 이해할 수 있습니다. 스크립트의 수정이나 확장이 필요할 경우, 위의 설명을 참고하여 적절히 수정하세요.
