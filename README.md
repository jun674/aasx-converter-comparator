# AASX Converter Comparator - Google Cloud 배포 가이드

이 문서는 `aasx-converter-comparator-0.0.1-SNAPSHOT.jar` 파일을 Google Cloud Platform의 VM 인스턴스에 배포하고 실행하는 방법을 설명합니다.

## 사전 준비

### 1. JAR 파일 빌드 (로컬)

#### Gradle 사용 시:
```bash
./gradlew clean build
```

#### Maven 사용 시:
```bash
mvn clean package
```

빌드 완료 후 `target/aasx-converter-comparator-0.0.1-SNAPSHOT.jar` 파일이 생성됩니다.

## Google Cloud Console에서 배포하기

### 1. SSH 접속
1. Google Cloud Console에서 VM 인스턴스 페이지로 이동
2. 해당 인스턴스의 **SSH** 버튼 클릭
3. 브라우저에서 SSH 터미널이 열립니다

### 2. JAR 파일 업로드
1. SSH 터미널 상단의 **톱니바퀴 아이콘(⚙️)** 클릭
2. **Upload file** 선택
3. `aasx-converter-comparator-0.0.1-SNAPSHOT.jar` 파일 선택하여 업로드

### 3. 애플리케이션 실행

#### 기본 실행
```bash
java -jar aasx-converter-comparator-0.0.1-SNAPSHOT.jar
```

#### 백그라운드 실행 (권장)
```bash
nohup java -jar aasx-converter-comparator-0.0.1-SNAPSHOT.jar > aasx-converter.log 2>&1 &
```

#### 포트 지정 실행
```bash
java -jar aasx-converter-comparator-0.0.1-SNAPSHOT.jar --server.port=8080
```

#### 메모리 설정과 함께 실행
```bash
java -Xms512m -Xmx1024m -jar aasx-converter-comparator-0.0.1-SNAPSHOT.jar
```

#### 프로덕션 프로파일로 실행
```bash
java -jar aasx-converter-comparator-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
```

## 애플리케이션 관리

### 실행 중인 프로세스 확인
```bash
ps aux | grep aasx-converter
```

### 로그 실시간 확인
```bash
tail -f aasx-converter.log
```

### 최근 100줄 로그 확인
```bash
tail -n 100 aasx-converter.log
```

### 애플리케이션 종료
```bash
# 프로세스 ID 확인
ps aux | grep aasx-converter

# 프로세스 종료 (PID는 위에서 확인한 프로세스 ID)
kill -9 [PID]
```

## 자동 시작 설정 (선택사항)

VM 재시작 시 애플리케이션을 자동으로 시작하려면 systemd 서비스를 설정합니다.

### 1. 서비스 파일 생성
```bash
sudo nano /etc/systemd/system/aasx-converter.service
```

### 2. 서비스 파일 내용 작성
```ini
[Unit]
Description=AASX Converter Comparator Application
After=syslog.target

[Service]
User=your-username
ExecStart=/usr/bin/java -jar /home/your-username/aasx-converter-comparator-0.0.1-SNAPSHOT.jar
SuccessExitStatus=143
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

**주의**: `your-username`을 실제 사용자명으로 변경하세요.

### 3. 서비스 활성화 및 시작
```bash
# 서비스 파일 리로드
sudo systemctl daemon-reload

# 서비스 활성화 (부팅 시 자동 시작)
sudo systemctl enable aasx-converter.service

# 서비스 시작
sudo systemctl start aasx-converter.service

# 서비스 상태 확인
sudo systemctl status aasx-converter.service
```

### 4. 서비스 로그 확인
```bash
# 실시간 로그 확인
sudo journalctl -u aasx-converter.service -f

# 최근 로그 확인
sudo journalctl -u aasx-converter.service -n 100
```

## 문제 해결

### 포트가 이미 사용 중인 경우
```bash
# 포트 사용 확인
sudo netstat -tlnp | grep 8080

# 다른 포트로 실행
java -jar aasx-converter-comparator-0.0.1-SNAPSHOT.jar --server.port=8090
```

### 메모리 부족 오류
```bash
# 더 많은 메모리 할당
java -Xms1g -Xmx2g -jar aasx-converter-comparator-0.0.1-SNAPSHOT.jar
```

### 권한 문제
```bash
# 실행 권한 부여
chmod +x aasx-converter-comparator-0.0.1-SNAPSHOT.jar
```

## 보안 고려사항

1. **방화벽 규칙**: GCP 방화벽에서 필요한 포트만 열어두세요
2. **HTTPS 설정**: 프로덕션 환경에서는 HTTPS를 사용하세요
3. **환경 변수**: 민감한 정보는 환경 변수로 관리하세요

```bash
# 환경 변수와 함께 실행
export DB_PASSWORD=your-password
java -jar aasx-converter-comparator-0.0.1-SNAPSHOT.jar
```

## 모니터링

### CPU 및 메모리 사용량 확인
```bash
top -p $(pgrep -f aasx-converter)
```

### 디스크 사용량 확인
```bash
df -h
```

### 애플리케이션 헬스체크
```bash
curl http://localhost:8080/actuator/health
```

---

**참고**: 이 가이드는 `aasx-converter-comparator-0.0.1-SNAPSHOT.jar` 파일을 기준으로 작성되었습니다. 버전이 변경되면 파일명을 적절히 수정하여 사용하세요.