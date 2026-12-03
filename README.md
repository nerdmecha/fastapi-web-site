# FastAPI 웹 서버

간단한 FastAPI 예제 프로젝트입니다. 현재 `GET /` 요청에 JSON 응답을 반환합니다.

## 시작하기

Python이 설치된 환경에서 프로젝트 폴더로 이동한 뒤 의존성을 설치합니다.

```powershell
python -m pip install -r requirements.txt
```

개발 서버를 실행합니다.

```powershell
fastapi dev app.py
```

서버가 실행되면 브라우저에서 다음 주소를 확인할 수 있습니다.

| 주소 | 설명 |
| --- | --- |
| `http://127.0.0.1:8000/` | 기본 API 응답 |
| `http://127.0.0.1:8000/docs` | 대화형 API 문서 |

기본 API의 응답은 다음과 같습니다.

```json
{"message": "Hello World"}
```

서버를 종료하려면 터미널에서 `Ctrl+C`를 누릅니다.

## 프로젝트 구성

- `app.py`: FastAPI 앱과 `GET /` 경로
- `requirements.txt`: Python 의존성
