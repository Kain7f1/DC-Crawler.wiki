# 칼럼정리

## 1. url 크롤러 : crawl_url()

- community : 커뮤니티 이름 - ex) dcinside
- gall_id : 갤러리의 id. url에 "id="라고 나오는 부분의 값이다 - ex) jusik
- search_keyword : 검색어 - ex) 기아
- number : 글 번호 - ex) 4577705
- date : 글 생성 날짜 - ex) 2023-10-20
- time : 글 생성 시간 - ex) 14:39:50
- url : 글 링크 - ex) https://gall.dcinside.com/board/view/?id=cs_new1&no=4577705&page=1
- title : 글 제목 - ex) 붕어빵 많이 비싸졋구나
- nickname : 글 작성자 - ex) ㅇㅇ
- recommend : 글 추천수 - ex) 76


## 2. text 크롤러 : crawl_text()

- community : 커뮤니티 이름 - ex) dcinside
- gall_id : 갤러리의 id. url에 "id="라고 나오는 부분의 값이다 - ex) jusik
- search_keyword : 검색어 - ex) 기아
- number : 글 번호 - ex) 4577705
- date : 글 생성 날짜 - ex) 2023-10-20
- time : 글 생성 시간 - ex) 14:39:50
- url : 글 링크 - ex) https://gall.dcinside.com/board/view/?id=cs_new1&no=4577705&page=1
- title : 글 제목 - ex) 붕어빵 많이 비싸졋구나
- nickname : 글 작성자 - ex) ㅇㅇ
- recommend : 글 추천수 - ex) 76
- is_reply : 댓글이면 1 본문이면 0 - ex) 1
- text : 텍스트 - ex) ㄹㅇㅋㅋ

## 3. 크롤링 로그

목적 : 크롤링 로그를 저장하여, 크롤러의 성능을 파악하고 오류를 추적한다

- crawler_type : 크롤러의 종류 - ex) url_crawler
- community : 커뮤니티 이름 - ex) dcinside
- gall_id : 갤러리의 id. url에 "id="라고 나오는 부분의 값이다 - ex) jusik
- gall_name : 갤러리 이름 - ex) 실전주식투자
- gall_url : 갤러리 url - ex) https://gall.dcinside.com/mgallery/board/lists?id=jusik
- search_keyword : 검색어 - ex) 기아
- blacklist : 블랙리스트. 제목/본문에 블랙리스트에 포함된 단어가 있으면, 정보를 수집하지 않음 - ex) 얘기아님, 사기아님
- whitelist : 화이트리스트. 블랙리스트에 해당될 때, 제목/본문에 화이트리스트에 포함된 단어가 있으면, 정보를 수집함 - ex) 기아차, 기아자동차, 현대
- crawling_start_time : 크롤링을 시작한 날짜/시각 - ex) 2023-10-20 14:39:50
- crawling_end_time : 크롤링이 끝난 날짜/시각 - ex) 2023-10-21 02:27:21
- crawling_duration : 크롤링에 걸린 시간 (초) - ex) 42451
- count : 수집한 url/content의 수 - ex) 59434
- black_count : 블랙리스트로 걸러진 url/content의 수 - ex) 432
- white_count : 화이트리스트로 수집된 url/content의 수 - ex) 15
- error_count : 에러 발생한 횟수 - ex) 0

## 4. 에러 로그

목적 : 어떤 오류가 어디서 발생하였는지 추적/파악한다

- crawler_type : 크롤러의 종류 - ex) url_crawler / content_crawler
- community : 커뮤니티 이름 - ex) dcinside
- gall_name : 갤러리 이름 - ex) 실전주식투자
- search_keyword : 검색어 - ex) 기아
- error_info : traceback.format_exc()를 이용하여 오류 정보를 저장한다 - ex) Traceback (most recent call last):
  File "C:\Users\Administrator\PycharmProjects\DC-Crawler\test_hash.py", line 4, in problematic_function
    return 1 / 0  
           ~~^~~