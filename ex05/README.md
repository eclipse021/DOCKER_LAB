##MySQL 도커 파일 생성 방법

```txt
FROM mysql

ENV MYSQL_USER=ssar
ENV MYSQL_PASSWORD=ssar1234
ENV MYSQL_ROOT_PASSWORD=root1234
ENV MYSQL_DATABASE=ssardb

CMD ["--character-set-server=utf8mb4", "--collation-server=utf8mb4_unicode_ci"]
```

##UTF 8 설정 확인
```sh
SHOW VARIABLES LIKE 'character_set_%';
```