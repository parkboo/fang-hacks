# 샤오팡 카메라: 노란불만 켜지고 접속이 안 될 때

fang-hacks를 설치한 샤오팡(XiaoFang) 카메라가 노란불만 켜진 채 네트워크에 나타나지 않던 문제의 원인과 해결 기록입니다.

## 증상

- 전원을 켜면 노란불이 계속 켜져 있고, 공유기 접속 목록에 카메라가 없습니다.
- 카메라 자체는 부팅된 상태였습니다. Wi-Fi 연결을 기다리느라 시작 과정이 끝나지 않은 것이었습니다.

## 원인

### 1. Wi-Fi 정보가 자리표시자였음

`data/etc/wpa_supplicant.conf`의 `ssid`와 `psk`가 모두 `XXXXXXXX`였습니다. `DISABLE_CLOUD=1`, `NETWORK_MODE=1` 설정에서는 이 파일만으로 Wi-Fi에 접속합니다.

### 2. 스크립트가 카드에 없는 프로그램을 실행함

사용하던 SD 카드의 스크립트는 원본 fang-hacks와 달랐고, 카드에 없는 `/media/mmcblk0p2/updates/` 폴더의 프로그램을 실행했습니다.

| 스크립트 | 없는 프로그램 | 결과 |
|---|---|---|
| `01-network` | `updates/wpa_supplicant/...` | Wi-Fi 접속 불가 |
| `20-rtsp-server` | `updates/rtsp_server/...` | 영상 서버 실행 불가 |

`02-ntpd`는 IP를 받을 때까지 끝없이 기다립니다. 그래서 뒤에 있는 스크립트가 실행되지 않았고, LED를 끄는 `99-status-led`까지 가지 못해 노란불이 남은 것으로 보입니다.

### 3. 라이브러리 버전 충돌

RTSP 서버 경로를 고친 뒤에도 서버가 시작하자마자 종료됐습니다. `snx_rtsp_server`에는 `snx_md_drop_fps` 함수가 필요한데, 먼저 읽히는 `data/lib/libsnx_rc.so`에 이 함수가 없었습니다. 맞는 버전은 `data/usr/lib`에 있습니다.

## 수정 내용

- `etc/scripts/01-network`: 카메라에 내장된 `wpa_supplicant`를 사용합니다. 고친 결과가 원본 `xf-data` 브랜치의 최신 파일과 같아서 이 브랜치에 변경 사항은 없습니다.
- `etc/scripts/20-rtsp-server`: `data/usr/bin/snx_rtsp_server`를 사용하고, `LD_LIBRARY_PATH=/media/mmcblk0p2/data/usr/lib:/lib`로 맞는 라이브러리를 먼저 읽게 합니다.
- `12-ftpd`: 비밀번호 없이 카메라 전체 파일을 읽고 쓸 수 있어서, 카메라에서는 `etc/scripts-disabled/`로 옮겨 껐습니다. 이 저장소의 파일은 그대로 두었습니다.

> `20-rtsp-server`는 `/etc/config/.rtsp_auth` 파일이 있으면 `-A` 옵션을 붙입니다. 이 저장소의 `snx_rtsp_server`는 `-A`를 지원하지 않으므로 그 파일을 만들지 마세요.

## SD 카드를 다시 만들 때

### 방법 A. 백업 이미지로 복원 (권장)

1. 정상 동작하던 카드의 전체 이미지(`.img`)를 balenaEtcher나 Rufus(DD 모드)로 SD 카드에 씁니다. **카드의 기존 내용은 모두 지워집니다.**
2. Windows가 "디스크를 포맷해야 합니다"라고 물으면 **취소**합니다. 두 번째 파티션은 리눅스용(ext2)이라 Windows가 읽지 못하는 것이 정상입니다.
3. 아래의 "Wi-Fi 정보 넣기"를 진행합니다.

### 방법 B. 이미지가 없을 때 (시험하지 않음)

1. fang-hacks 원본 안내대로 vfat와 ext2 두 파티션이 있는 카드를 만들거나, 원본의 릴리스 이미지를 씁니다.
2. 리눅스나 WSL에서 ext2 파티션의 `data/etc/scripts/`에 이 브랜치의 `01-network`와 `20-rtsp-server`를 덮어쓰고 실행 권한(`755`)을 줍니다.
3. FTP를 쓰지 않으면 `12-ftpd`를 `scripts` 폴더 밖으로 옮깁니다.
4. 아래의 "Wi-Fi 정보 넣기"를 진행합니다.

### Wi-Fi 정보 넣기

1. FAT32 파티션의 `bootstrap/wpa_supplicant.conf.tmpl`을 같은 폴더에 `wpa_supplicant.conf`로 복사합니다.
2. `ssid`와 `psk`를 실제 값으로 바꿉니다. 큰따옴표는 남겨 둡니다. 2.4GHz Wi-Fi여야 합니다.
3. 카드를 안전하게 꺼내 전원이 꺼진 카메라에 넣고 켭니다. 부팅할 때 이 파일이 ext2 파티션으로 옮겨집니다.
4. 3분쯤 뒤 `rtsp://<카메라 IP>/unicast`로 영상을 확인합니다.

이 방법은 카메라 내부 메모리에 fang-hacks가 설치돼 있어야 동작합니다. SD 카드만 포맷했다면 내부 설치는 남아 있습니다. 카메라를 공장 초기화했다면 fang-hacks README의 설치 과정(`/cgi-bin/status`에서 Apply)부터 다시 해야 합니다.

## 문제가 생기면

- **공유기에 안 보임:** 카드를 PC에 꽂아 `bootstrap/wpa_supplicant.conf`를 확인합니다. 파일이 그대로 있으면 내부의 fang-hacks가 실행되지 않은 것입니다. 없어졌다면 Wi-Fi 이름과 비밀번호를 다시 확인합니다.
- **접속은 되는데 영상이 없음:** SSH로 접속해 `/tmp/hacks.log`와 `/var/log/messages`를 봅니다. `rtsp server seems hung`이 반복되면 RTSP 서버가 시작 직후 종료되는 것입니다.
