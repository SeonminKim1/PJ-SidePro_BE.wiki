### Base Image 선택
: Buster vs Slim vs Slim-Buster 
: 각각의 이미지 용량과 빌드 시간 고려
: Debian buster 기반의 Slim-buster 최종 선택 

![image](https://user-images.githubusercontent.com/33525798/185802891-4f9b468c-9f56-4ff8-92ba-1d70fd129432.png)


### Chaining 최적화 
: 레이어층의 축소를 위해 커맨드 체이닝 진행
![image](https://user-images.githubusercontent.com/33525798/185802894-37cc0777-715d-4763-8d4a-1075a4e2b37f.png)


<hr>
## 추가 적용 해볼 사항

### dockerignore 설정
- venv/ 와 같은 불필요한 파일들 (image 크기 줄이기 위하여)

## multistage build 활용하기
- 설치파일들 먼저 진행하고 설치된 라이브러리들만 copy 하여 layer 쌓기 시작
- src관리 container (500mb) / runtime container (4gb) / packaging container (8gb)