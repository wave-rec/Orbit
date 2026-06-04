# MQTT broker (Mosquitto)

로컬/배포 시 아래 예시 파일을 복사해 실제 설정을 만듭니다. **비밀번호 파일은 저장소에 커밋하지 마세요.**

```bash
cp config/mosquitto.conf.example config/mosquitto.conf
mosquitto_passwd -c config/password.txt <username>
```

`docker compose`는 `config/mosquitto.conf`와 `config/password.txt`를 마운트합니다.
