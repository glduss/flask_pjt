# flask_pjt

여러 카메라 영상을 한 화면에서 보고, YOLO로 물체를 찾아 기록하는 Flask 앱입니다.

## 준비 (처음 한 번)

Python 3.12 기준, macOS 명령어입니다.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Windows는 `source .venv/bin/activate` 대신 `.venv\Scripts\activate`를 씁니다.

## 실행

터미널을 2개 열고, 둘 다 가상환경을 켠 뒤 `d58` 폴더에서 실행합니다.

```bash
# 터미널 1: 가짜 카메라 3대
cd d58
python d58_fake_video.py
```

```bash
# 터미널 2: 메인 앱
cd d58
python d58_app4.py
```

브라우저에서 http://127.0.0.1:5050 에 접속하고, 카메라 주소로
`127.0.0.1:8101`, `127.0.0.1:8102`, `127.0.0.1:8103`을 등록합니다.

## 파일 안내

| 파일 | 역할 |
|---|---|
| `d58/d58_app.py` | 카메라 등록·삭제·녹화 |
| `d58/d58_app4.py` | 위 기능 + 탐지 사진 저장·검색 |
| `d58/d58_fake_video.py` | MP4를 가짜 카메라로 송출 |
| `d58/d58_fake_people.py` | 사진을 가짜 카메라로 송출 |
| `d58/d58_fake_cameras.py` | 움직이는 동그라미를 가짜 카메라로 송출 |
| `d58/d58_result.py` | YOLO 결과 확인 연습 |

## 협업 규칙

1. `dev`를 최신으로 받습니다: `git switch dev` → `git pull`
2. 작업 브랜치를 만듭니다: `git switch -c feature/기능이름`
3. push 후 `dev`로 PR을 보냅니다. PR 하나에 기능 하나만 담습니다.
4. 팀원 1명의 승인을 받고 합칩니다.
5. `.env`와 비밀번호는 절대 올리지 않습니다.
