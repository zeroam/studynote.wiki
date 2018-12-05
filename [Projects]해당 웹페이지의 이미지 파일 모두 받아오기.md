```python
#! python
# image_downloader.py - 현재 경로에 있는 이미지 파일 모두 다운로드

import requests, os, bs4

# url : url 경로, path : 이미지 파일 저장 경로
def img_down(url, path='.'):
    # 절대경로 변환
    path = os.path.abspath(path)
    # 같은 폴더 있을 경우에도 예외 발생 x
    os.makedirs(path, exist_ok=True)
    
    res = requests.get(url)
    res.raise_for_status()
    
    soup = bs4.BeautifulSoup(res.text, 'lxml')
    
    # img 태그 및 소스 찾기
    imgElems = soup.select('img')
    if imgElems == []:
        print('이미지 파일이 없습니다.')
    else:
        print('총 {}개의 이미지 태그'.format(len(imgElems)))
        count = 0
        for imgElem in imgElems:
            imgUrl = imgElem.get('src')
            # 상대 경로일 경우
            if not imgUrl.startswith(url):
                imgUrl = url + imgUrl
            
            # 이미지 res 객체
            res = requests.get(imgUrl)
            res.raise_for_status()
            
            # 이미지 다운로드
            imageFile = open(os.path.join(path, os.path.basename(imgUrl)), 'wb')
            for chunk in res.iter_content(100000):
                imageFile.write(chunk)
            imageFile.close()
            count += 1
        print('총 {}개의 이미지 파일 다운로드 완료'.format(count))
        
```

