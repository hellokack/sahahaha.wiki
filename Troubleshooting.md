# 🚨 문제 해결 가이드 (Troubleshooting)

개발 및 실행 과정에서 자주 발생하는 에러와 해결책을 모아둔 문서입니다.

## 🐛 Q1. CORS 에러가 발생해요!
* **증상:** 프론트엔드에서 API 호출 시 통신이 차단됨.
* **해결:** FastAPI의 `CORSMiddleware` 설정에서 프론트엔드 주소가 `allow_origins`에 포함되어 있는지 확인하세요.

## 🔗 연관 문서 안내
* 🚀 **프로젝트 처음 세팅하기:** [Getting-Started](https://github.com/hellokack/sahahaha/wiki/Getting%E2%80%90Started)
* 🛠️ **개발 및 커밋 규칙:** [Development-Guide](https://github.com/hellokack/sahahaha/wiki/Development%E2%80%90Guide)