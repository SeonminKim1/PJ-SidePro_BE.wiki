### 1. BE 셋팅
- ec2 생성, ec2 rdb 생성
- docker, docker-compose 설치 (config/deploy.sh or [AWS 20.04 Docker, Docker-compose 설치하기](https://yubi5050.tistory.com/127) 참고 
- ec2 내부에서 sidepro_be/ 폴더 생성
- 프로젝트 git pull, clone 후 checkout publish
- 하단 3. 까지 수행 후 sudo docker-compose up (nginx, redis, gunicorn, daphne / 4개 뜨면 성공)
- EC2 인바운드 규칙

![image](https://user-images.githubusercontent.com/33525798/186121053-0dcc59f4-9777-4cfe-afa9-e107140cce29.png)


### 2. FE 셋팅
- S3에 FE 프로젝트 코드 sidepro.shop 이란 Bucket 이름으로 올리기
- 버킷 (권한 탭) 퍼블릭 엑세스 차단 비활성화
- 버킷 (권한 탭) 버킷 정책 기입
```
{
    "Version": "2012-10-17",
    "Id": "Policy1659318780435",
    "Statement": [
        {
            "Sid": "Stmt1659318778829",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::sidepro.shop/*"
        }
    ]
}
```
- 버킷 (속성 탭) 정적 웹 사이트 호스팅 활성화 => 인덱스 문서 : home.html
- aws 정적 호스팅 링크 (ex. http://sidepro.shop.s3-website.ap-northeast-2.amazonaws.com 로 접속)


### 3. BE, FE
#### 3-1. BE 체크사항
- settings.py ALLOWED_HOSTS, redis_ip, CORS 설정 여부
- .env ec2 sidepro로 전달 (scp 명령어 권장)
```
scp -i /c/aws_keys/sidepro_ec2.pem -r C:/Users/urse/Desktop/vscode/_sidepro_BE/.env ubuntu@ec2-3-37-194-222.ap-northeast-2.compute.amazonaws.com:~/
```
- 혹시 daphne 이 정상적으로 실행되지 않을 경우
```
# case 1. 최초 서버 run시 안되는 경우
mkdir /run/daphne # 생성
cd /run/daphne # 서버 돌린후 해당파일안에 .sock이 정상적으로 생성되는지 확인

# case 2. docker-compose down 후 재 up 시 sock이 사용 중이라고 뜨는 경우
ps -ef | grep daphne # daphne pid 찾아서 kill 필요
kill -9 <pid> 
```

#### 3-2. FE 체크사항
- _base.js에서 IP 맞춰주기