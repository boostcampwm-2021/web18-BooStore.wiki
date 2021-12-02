# 시나리오 소개
> - 100명의 사용자가 동시에 파일 하나(400KB)를 업로드한다.
> - 100명의 사용자가 동시에 대용량 파일을(70MB) 업로드한다.
> - 1000명의 사용자가 동시에 파일 하나(400KB)를 다운로드한다.
> - ~~100명의 사용자가 동시에 대용량 파일을(100MB) 다운로드한다.~~
> - 100명의 사용자가 동시에 현재 경로의 파일 리스트를 요청한다.
> - 100명의 사용자가 동시에 1개의 파일을 휴지통으로 이동한다.
> - 100명의 사용자가 동시에 1개의 파일을 휴지통에서 삭제한다.

# 테스트 결과
### 100명의 사용자가 동시에 파일 하나(400KB)를 업로드한다.
- Response time over time
![upload1-RTOT](https://user-images.githubusercontent.com/47695779/144385686-87842f9f-71d9-47f7-884c-9464b52646fb.png)
- Transaction Per Second
![upload1-TPS](https://user-images.githubusercontent.com/47695779/144385708-e62aa2df-4ae0-47a6-9c02-f28ccb3ce7c7.png)

### 100명의 사용자가 동시에 대용량 파일을(70MB) 업로드한다.
- Response time over time
![upload1 rtot](https://user-images.githubusercontent.com/47695779/144386858-3e259d76-16ae-4159-b55b-1fa69c5519b5.png)
- Transaction Per Second
![upload1 tps](https://user-images.githubusercontent.com/47695779/144386825-61227388-ed85-41a9-9638-2bc416bfbc9c.png)

### 1000명의 사용자가 동시에 파일 하나(400KB)를 다운로드한다.
- Response time over time
![download1-RTOT](https://user-images.githubusercontent.com/47695779/144386598-5e08a7ab-ac24-4edf-93a1-5306d2ef3287.png)

- Transaction Per Second
![download1-TPS](https://user-images.githubusercontent.com/47695779/144386493-3740577d-2456-460d-a72e-abacdb8246a9.png)


### 100명의 사용자가 동시에 현재 경로의 파일 리스트를 요청한다.
- Response time over time
![retrieve-ㄲ썠](https://user-images.githubusercontent.com/47695779/144387148-124d0ef4-bd58-4576-bbf3-18346e2d482b.png)
- Transaction Per Second
![retrieve-TPS](https://user-images.githubusercontent.com/47695779/144387070-530f8d26-f778-4672-ac10-bb1e9f5dc37a.png)

### 100명의 사용자가 동시에 1개의 파일을 휴지통으로 이동한다.
- Response time over time
![delete-RTOT](https://user-images.githubusercontent.com/47695779/144387284-096215c8-58f5-4ebf-b119-bfef2cf9db79.png)
- Transaction Per Second
![delete-TPS](https://user-images.githubusercontent.com/47695779/144387253-e1cc6d60-c21b-4ad6-929f-1472002a5f13.png)

### 100명의 사용자가 동시에 1개의 파일을 휴지통에서 삭제한다.
- Response time over time
![delete2-RTOT](https://user-images.githubusercontent.com/47695779/144387374-3999f0d2-1161-4554-a51d-b5a26608cb19.png)

- Transaction Per Second
![delete2-TPS](https://user-images.githubusercontent.com/47695779/144387384-a4fc0666-7e20-43a2-9014-26da805310d2.png)