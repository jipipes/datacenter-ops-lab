# LAB-002 · 하드웨어 진단

Ubuntu VM에서 부팅 로그와 현재 마운트 상태를 확인했다.

- `journalctl -k -b --no-pager -g 'sda'`로 커널이 가상 디스크 `sda`와 파티션 `sda1`, `sda2`, `sda3`를 인식한 기록을 확인했다.

![부팅 로그에서 확인한 sda 디스크와 파티션 인식 기록](./images/lab-002-disk-boot-log.png)

- `journalctl -k -b -p warning --no-pager`로 그래픽 드라이버 호환성 메시지와 블록 I/O 작업의 CPU 점유 경고를 확인했다. 확인한 출력에는 디스크 읽기·쓰기 실패 메시지가 없었다.
- `findmnt`로 루트 논리 볼륨과 `/dev/sda2`가 각각 `/`와 `/boot`에 `ext4`, `rw`로 마운트된 상태를 확인했다.

![findmnt로 확인한 루트와 부팅 파일시스템의 마운트 상태](./images/lab-002-mount-status.png)

진단 범위는 이번 부팅에서의 가상 디스크 인식과 현재 마운트 상태다. `rw`는 마운트 모드이며 실제 쓰기 테스트는 수행하지 않았다.