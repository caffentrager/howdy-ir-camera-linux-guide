[English](README.md) | [한국어](README.ko.md)

# Windows Hello IR 카메라 → 리눅스 얼굴 로그인(Howdy) 가이드

노트북에 내장된 **Windows Hello 호환 IR 카메라**를 [Howdy](https://github.com/boltgolt/howdy)를
통해 리눅스 인증 요소로 쓰기 위한 실전 가이드입니다. 공식 PPA가 아직 없는 최신 우분투 릴리스에서
소스 빌드로 진행하며 겪은 온갖 자잘한 함정들을 포함합니다.

이건 Howdy 공식 문서를 그대로 옮긴 게 아니라, 실제로 지저분했던 디버깅 세션에서 나온 축적된
지식입니다 — 공식 설치 가이드의 빠진 의존성, 조용히 무시되는 PAM 설정 실수, 그리고
`sudo`/`su`에서 "안 되는 것처럼 보이지만 사실 다른 이유"인 두 가지 함정까지 다룹니다.

## 이 가이드가 필요한 경우

"Windows Hello 얼굴 인증"을 마케팅 포인트로 내세운 노트북을 갖고 계시고, 그 IR 카메라를
리눅스에서 `sudo`, `su`, 그리고/또는 로그인·잠금 화면 인증에 쓰고 싶으신 경우입니다.

**먼저 하드웨어 호환성부터 확인하세요.** Howdy(와 그 의존 스택)는 표준 V4L2 커널 인터페이스로
노출되는 카메라(즉 일반 USB UVC 장치)에서만 동작합니다. 최근 노트북 다수는 대신 **Intel IPU6**
카메라를 MIPI CSI로 붙이는데, 이건 Intel 전용 카메라 HAL + libcamera 스택이 필요해서 Howdy가
아직 지원하지 않습니다. `dark_threshold` 붙잡고 씨름해도 진전이 없다면 이것부터 배제하세요.

```bash
lsusb
sudo dmesg | grep -iE "ipu6|uvcvideo|camera"
```

- **같은 vendor:product ID로 `uvcvideo` "Found UVC device" 줄이 두 개** 보이면 (예: 하나는
  UVC 1.10 스펙, 하나는 1.50) — 컬러+IR 콤보 UVC 카메라 모듈의 전형적인 시그니처입니다. 좋은
  신호니 계속 진행하세요.
- **`ipu6`가 dmesg 어디든 보이거나**, 카메라에 대한 `uvcvideo` 줄이 아예 없으면 — 이 가이드도
  (현재의) Howdy도 도움이 안 됩니다.

실제 IR 스트림이 어느 `/dev/videoN`인지(메타데이터 노드 말고) 픽셀 포맷으로 확인하세요 — IR
스트림은 `GREY`(8비트 흑백)로, 컬러 스트림은 `YUYV`/`MJPG`로 나옵니다:

```bash
sudo apt install v4l-utils
v4l2-ctl --list-devices
for d in 0 1 2 3; do echo "=== /dev/video$d ==="; v4l2-ctl -d /dev/video$d --list-formats-ext; done
```

최신 커널은 UVC 인터페이스 하나당 캡처 노드 **와** 메타데이터 노드를 같이 만들기 때문에,
2-스트림(컬러+IR) 카메라는 보통 `/dev/videoN` 노드가 총 4개로 잡힙니다 — 그중 2개는 포맷이
아예 안 나올 텐데(메타데이터 전용) 무시하시면 됩니다.

## 설치

### PPA부터 시도

```bash
sudo add-apt-repository ppa:boltgolt/howdy
sudo apt update
sudo apt install howdy
```

**사용 중인 우분투 릴리스에서 지원된다면** 가장 쉬운 경로입니다. 개인 관리자 한 명이 유지하는
PPA라, 아주 최신이거나 롤링에 가까운 릴리스는 아직 빌드가 안 올라온 경우가 잦습니다 — 그러면
`Release` 파일에서 `404 Not Found`가 뜹니다. 이건 여러분 설정 문제가 아니라 PPA 관리자가 아직
그 배포판용 빌드를 안 올린 것뿐입니다. 계속 진행하기 전에 깨진 저장소는 지워두세요 (안 지우면
`apt update`마다 계속 에러가 뜹니다):

```bash
sudo add-apt-repository --remove ppa:boltgolt/howdy
```

### 대체 경로: 소스 빌드

현재 Howdy 저장소는 **Meson**으로 빌드됩니다. 일부 오래된 가이드(심지어 Howdy 공식 README의
일부 항목도)가 여전히 언급하는 옛날 `install.sh` 스크립트가 아닙니다.

**함정 #1 — 문서의 `apt-get install` 명령에 패키지 두 개가 빠져있습니다.** Howdy 공식
README는 본문에서 `meson`과 `ninja`가 필요하다고 명시하지만, 바로 아래 복붙용
`apt-get install` 예시엔 둘 다 빠져있습니다. 명시적으로 다 설치하시고, `update`와 `install`은
**별도 명령**으로 실행하세요 — `&&`로 묶으면 `update`에서의 일시적인 저장소 에러 하나가
`install` 전체를 조용히 건너뛰게 만드는데, 실제로 이번 세션에서 가장 많은 디버깅 시간을 잡아먹은
게 바로 이거였습니다:

```bash
sudo apt-get update
sudo apt-get install -y \
  meson ninja-build cmake make build-essential \
  libpam0g-dev libinih-dev libevdev-dev \
  python3-opencv python3-dev libopencv-dev
```

**함정 #2 — `python_path` 기본값이 최신 데비안/우분투엔 없는 경로입니다.** 빌드는 기본
파이썬 인터프리터 경로로 `/usr/bin/python`을 하드코딩하고 있는데, 최신 데비안/우분투는
`python-is-python3`를 별도로 설치하지 않는 한 `/usr/bin/python3`만 있습니다. 이 심볼릭
링크 패키지를 시스템 전역에 설치하는 대신, 빌드 옵션을 직접 오버라이드하세요:

```bash
cd howdy   # 클론한 저장소
meson setup build -Dpython_path=/usr/bin/python3
meson compile -C build
sudo meson install -C build
```

`meson compile`이 dlib 관련 단계에서 한동안 멈춘 것처럼 보일 수 있는데 정상이니 기다리시면
됩니다.

**함정 #3 — meson 기본 prefix는 `/usr`나 `/etc`가 아니라 `/usr/local`입니다.** 모든
문서(Howdy 공식 README, ArchWiki)가 설정 파일이 `/etc/howdy/config.ini`에, PAM 모듈이
`/lib/<arch>/security/pam_howdy.so`에 있다고 가정합니다. 근데 그냥 `meson install`을
돌리면 `/usr/local` prefix 밑에 들어갑니다:

- 설정 파일: `/usr/local/etc/howdy/config.ini`
- PAM 모듈: `/usr/local/lib/<arch>/security/pam_howdy.so`

추측하지 말고 실제로 어디 갔는지 확인하세요:

```bash
sudo find /usr/local -iname "config.ini" -path "*howdy*"
sudo find /usr/local -iname "pam_howdy.so"
```

PAM 모듈 경로는 나중에([PAM 연동](#pam-연동) 참고) 꽤 중요해집니다 — PAM이 기본적으로 뒤지는
디렉토리가 아니라서, `/etc/pam.d/*` 항목에 전체 경로로 명시해야 하거든요.

### dlib 공백 구간

Howdy 공식 `.deb` 패키지는 설치 후 `postinst` 스크립트가 자동으로 `dlib`을 다운로드/컴파일해
줍니다. **수동 `meson install`은 이 스크립트를 아예 실행하지 않아서** — 직접 `dlib`을
설치해야 합니다. 안 그러면 `howdy add`/`howdy test`가 import 에러로 실패합니다. 패키징
스크립트가 하는 것처럼 오래된 dlib 릴리스를 하드코딩해서 소스로 빌드하지 마시고, pip을
쓰세요 — 현재 파이썬 버전에 맞는 최신 릴리스를 받아줍니다:

```bash
sudo apt install libopenblas-dev
sudo pip3 install dlib --break-system-packages
```

(`--break-system-packages`는 PEP 668이 적용된 데비안/우분투 릴리스—요즘은 거의 다
해당—에서 필요합니다.)

사전학습 모델 데이터 파일도 따로 받아야 하는데, 별도 다운로드 스크립트로 제공됩니다 (이 단계를
건너뛰면 Howdy CLI가 명시적으로 알려줍니다):

```bash
cd /usr/local/share/dlib-data   # prefix가 다르면 맞게 조정
sudo ./install.sh
```

이건 그냥 `davisking/dlib-models`(정본 dlib 모델 저장소)에서 `.dat.bz2` 파일 3개를 받아서
압축 해제하는 것뿐입니다 — 특별한 건 없고 실행해도 안전합니다.

## 설정

위에서 찾은 경로의 `config.ini`를 수정하세요. 기본값에서 바꿔야 할 가능성이 높은 두 가지:

```ini
[video]
# 위에서 GREY 픽셀 포맷으로 확인한 IR 장치 노드
device_path = /dev/video2

# 기본값(60)이 특정 IR 카메라에서 "평균 어두움"이 약 85로 측정되며 모든
# 프레임을 거부했습니다. 프레임이 안 걸러질 때까지 올리세요 — 실패했을 때
# 뜬 "Average darkness: [...]" 값보다 여유 있게 위로 잡으시면 됩니다.
dark_threshold = 95
```

`howdy add`가 모든 프레임을 너무 어둡다고 판단하면, 에러 메시지에 실제 측정된 어두움 값이
같이 나옵니다 — 추측하지 말고 그 값보다 확실히 위로 `dark_threshold`를 설정하세요. 카메라가
아예 반응이 없다면(그냥 "너무 어둡다"가 아니라 이미지 자체가 없다면), IR 이미터 자체가 켜지지
않는 문제일 가능성이 더 큽니다 — 리눅스의 범용 `uvcvideo` 드라이버는 일부 모듈에서 Windows가
쓰는 조명 LED 점등용 벤더 전용 제어 명령을 보내지 않습니다. 이건 하드웨어/펌웨어에 따라 다르고
보편적인 해결책이 없습니다.

## 등록 및 테스트

```bash
sudo howdy add     # 얼굴 모델 등록, 라벨 입력 요청
sudo howdy test    # 인식 테스트 — PAM/로그인 관여 없음, 마음껏 재시도 가능
sudo howdy snapshot # 원본 카메라 프레임을 파일로 저장, 센서가 뭘 보는지 눈으로 확인할 때 유용
```

PAM 설정을 건드리기 전에 `howdy test`가 안정적으로 성공하도록 만드세요 — 카메라/인식 문제와
PAM 문제를 분리해서 볼 수 있고, 여기서 반복하는 동안은 인증 관련해서 뭔가 깨질 위험이 전혀
없습니다.

## PAM 연동

**뭔가 수정하기 전에 이 섹션 전체를 읽으세요.** 이번 세팅 전체에서 "왜 안 되지"의 가장 큰
원인은 PAM 서비스 이름 분리였습니다. 하나의 설정 파일을 공유할 거라 예상되는 명령 여러 개가
사실 그렇지 않습니다.

### 공통 패턴

아래 각 파일마다, `@include common-auth` (또는 `auth include su`) 줄 **바로 위에** 이 줄을
추가하세요. `.so` 경로는 설치 과정에서 확인한 실제 경로로 맞추시고요:

```
auth sufficient /usr/local/lib/x86_64-linux-gnu/security/pam_howdy.so
```

`required`가 아니라 `sufficient`를 쓰는 게 이걸 안전하게 만드는 핵심입니다 — 모듈 로드가
실패하든, 타임아웃이 나든, 얼굴 인식을 못 하든 PAM은 그냥 원래 비밀번호 프롬프트로 넘어갑니다.
잠기지 않습니다. 스톡 데비안/우분투 `pam.d` 설정 기반 전체 예시 파일은 이 저장소의
[`pam.d-examples/`](pam.d-examples/)에 있습니다.

### `sudo` / `sudo-i` 함정

`sudo -i`와 그냥 `sudo <명령>`은 **서로 다른 두 PAM 서비스 이름**(각각 `sudo-i`, `sudo`)을
쓰고, 그 뒤엔 **서로 다른 두 파일** `/etc/pam.d/sudo-i`와 `/etc/pam.d/sudo`가 있습니다. 하나만
고치면 다른 쪽엔 아무 영향이 없습니다. `/etc/pam.d/sudo`만 고쳐놓고 `sudo -i`로만 테스트하면
"아무것도 안 된다"고 (잘못) 결론 내리기 딱 좋습니다.

특정 실행이 어느 서비스를 탔는지는 사후에 이렇게 확인할 수 있습니다:

```bash
sudo tail -f /var/log/auth.log
# 다른 터미널에서 `sudo -i`나 `sudo whoami`를 실행하고
# "pam_unix(sudo-i:session)" 대 "pam_unix(sudo:session)" 표시를 확인
```

두 실행 방식 다 되게 하려면 **파일 둘 다** 고치세요.

### `su` / `su-l` 함정 (같은 모양, 근데 고치기가 덜 확실함)

`su`와 `su -`/`su -l` 사이에도 똑같은 분리가 있습니다 (`su` 대 `su-l` 서비스 파일).
데비안 스톡 `/etc/pam.d/su-l`은 `auth include su`를 쓰는데, 이게 이론상으론
`/etc/pam.d/su`에 추가한 내용을 끌어와야 정상입니다 — 근데 실제 테스트에서는 불안정했습니다
(모듈이 로드되는 건 syslog로 확인됐는데, 로그인 성공까진 일관되게 이어지지 않았습니다).
`include`에 의존하는 대신 `su-l`에도 `auth sufficient pam_howdy.so ...` 줄을 **직접**
추가하는 게 더 안정적입니다. 그렇게 해도 `su`는 테스트 중 `sudo`보다 전반적으로 덜
안정적이었습니다 — 어차피 우분투 워크플로 대부분은 `sudo`를 쓰니, `su` 지원은 "되면 좋고"
정도로 두고(어느 쪽이든 안전하게 비밀번호로 폴백되니까) 여기서 멈추는 것도 합리적인
선택입니다.

### GDM (로그인 화면·잠금 화면)

GNOME/GDM에서는 현재 버전 기준 `/etc/pam.d/gdm-password` 하나가 그래픽 로그인 화면과
잠금화면 해제 대화상자 **둘 다**를 처리합니다 — "잠금 해제"용 파일을 따로 찾을 필요가
없습니다. 먼저 디스플레이 매니저부터 확인하세요 (GDM이라고 넘겨짚지 마시고):

```bash
cat /etc/X11/default-display-manager
systemctl status display-manager
```

다른 디스플레이 매니저(LightDM, SDDM)는 각자의 서비스 파일(`/etc/pam.d/lightdm`,
`/etc/pam.d/sddm`)을 쓰지만 구조는 비슷합니다 — 같은 접근법이 적용됩니다.

**이번엔 특히 이 안전 수칙을 지키세요:** 완전 로그아웃이 아니라 화면 잠금
(`loginctl lock-session`이나 데스크톱 잠금 단축키)으로 테스트하세요. 잠금화면이 안 풀려도
비밀번호 폴백은 여전히 되고, 최악의 경우 TTY 탈출구(`Ctrl+Alt+F3` → 거기서 로그인 →
파일 수정)가 있습니다. 완전 로그인 흐름이 깨지면 거기서 디버깅하는 게 훨씬 헷갈립니다. 어느
파일을 고치든 PAM 설정을 바꾸는 동안엔 기존 터미널 세션을 안전망으로 열어두세요.

## 실제로 통했던 디버깅 기법

Howdy가 뭘 하고 있는지 정확히 설명해주는 설정 옵션 두 개가 있는데, 즉시 뜨는 비밀번호
프롬프트만 보고 추측하는 것보다 훨씬 유용합니다:

```ini
[core]
detection_notice = true   # 시도 전에 "Attempting facial authentication" 출력

[debug]
end_report = true         # 매 시도 후 타이밍, 해상도, 매칭 확신도(certainty) 출력
```

잘 되는 게 확인되면 다시 꺼두세요 (둘 다 `false`) — 이 리포트는 일상적으로 쓰기엔 꽤
시끄럽습니다.

**둘 중 아무 메시지도 안 뜨면**, 모듈이 아예 도달조차 안 되고 있을 가능성이 큽니다 — 카메라나
인식 로직을 의심하기 전에, 지금 테스트하는 그 명령이 실제로 어느 PAM 서비스 파일을 쓰는지
(위의 함정들 참고) 먼저 재확인하세요.

**한 가지 더**: syslog 아이덴티티는 하나의 PAM 스택 평가 안에서 모듈 간에 이어집니다.
Howdy PAM 모듈은 `openlog("pam_howdy", ...)`를 호출하는데 — `/var/log/auth.log`에서
**나중에** 실행되는 다른 모듈(예: `pam_unix`)의 로그 줄 앞에 `pam_howdy:` 태그가 붙어있는
걸 보면, 화면에 howdy 자체 메시지가 하나도 안 떴더라도 `pam_howdy.so`가 같은 프로세스에서
먼저 실행됐다는 증거입니다. "애초에 로드는 됐는지"를 "인식이 성공했는지"와 분리해서 확인할
때 유용합니다.

## 보안 관련 참고사항

Howdy는 편의 기능이지 보안이 강화된 기능이 아닙니다 — 업스트림 README에서도 이걸 겸손
차원이 아니라 명시적으로 못 박아둡니다:

- 인식 모델은 **범용 dlib 얼굴 임베딩 모델**로, 일반 가시광선 사진으로 학습된 겁니다. 컬러
  대신 흑백 IR 프레임을 넣는다고 해서 모델이 IR을 이해하게 되는 게 아니고, 기본 파이프라인
  어디에도 깊이(depth)나 3D 형태 검증이 없습니다. IR 센서를 쓰는 실질적 이점은 (a) 어두운
  곳에서도 동작한다는 것과 (b) 인쇄된 사진/화면이 피부와 IR 반사 특성이 달라서 단순한 위조가
  다소 어려워진다는 것 정도인데, 둘 다 의도적으로 설계된 위조 방지 알고리즘은 아닙니다.
- 진짜 Windows Hello는 전용 깊이 센서(dot projector)로 진짜 3D 라이브니스 검증을 하고,
  하드웨어 기반 보안 엔클레이브로 매칭합니다. Howdy엔 둘 다 없습니다. `config.ini`의
  `[rubberstamps]`(예: 고개 끄덕임 요구)가 라이브니스 체크에 가장 가까운 기능인데, 기본값이
  꺼짐입니다.
- `sufficient`를 유지하세요 (`required`로 바꾸지 마세요) — 비밀번호 인증이 항상 가능한
  상태로 남아있어야 합니다. 이걸 대신해서 비밀번호를 아예 비활성화하지 마세요.

## 라이선스

MIT — [LICENSE](LICENSE) 참고.
