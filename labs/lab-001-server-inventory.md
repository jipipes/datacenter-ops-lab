# LAB-001 · 서버 인벤토리

Ubuntu VM `infra-lab-01`에서 운영체제가 인식하는 CPU, 메모리,
스토리지, 네트워크 구성을 확인했다.

| 항목 | 확인 결과 | 확인 명령 |
|---|---|---|
| CPU | vCPU 2개. VM에서 1소켓 × 2코어 × 1스레드로 인식 | `lscpu` |
| 메모리 | 총 1.6 GiB, 확인 시점에 1.2 GiB 사용 가능 | `free -h` |
| 스왑 | 총 2.0 GiB, 확인 시점에 0 B 사용 | `free -h` |
| 가상 디스크 | `sda` 25G | `lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS` |
| 부팅 파일시스템 | `sda2` 2G → ext4 → `/boot` | `lsblk` |
| 루트 파일시스템 | `sda3` 23G → LVM → `ubuntu--vg-ubuntu--lv` 11.5G → ext4 → `/` | `lsblk` |
| 네트워크 | `enp0s3` UP, IPv4 `10.0.2.15/24` | `ip -br addr` |
| 기본 경로 | `10.0.2.2`를 게이트웨이로 사용, 인터페이스 `enp0s3` | `ip route` |

### 디스크 구성 확인

![lsblk 출력에서 확인한 디스크와 LVM 구성](./images/lab-001-server-inventory.png)

## 확인한 점

- `lscpu`에서 본 코어 구성은 VM에 제공된 구성이므로 호스트의 물리 코어 수는 호스트에서 확인해야 한다.
- 새 프로그램에 쓸 수 있는 RAM을 판단할 때는 회수 가능한 캐시를 고려한 `available`을 본다.
- `/`의 용량을 파악할 때는 전체 디스크 크기와 루트 논리 볼륨 크기를 구분한다.