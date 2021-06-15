### JWT token 버전 관련 에러
simple-jwt 4.6.0 이하 버전에서, 토큰은 decode된 상태로 제공되지만 라이브러리에서 다시 decode해 타입 에러가 발생하는 이슈가 있음.
4.6.0 이상 버전 설치하고자 했으나 현재 프로젝트의 가상환경 내 설치가 안된 점으로 수동으로 변경한 파일이 있어 기록해둠.

/server-matzip/venv/lib/python3.6/site-packages/rest_framework_simplejwt/backends.py
43번째 줄, `return token.decode('utf-8')` 에서 `return token` 으로 변경
추후 버전 업데이트 요망.

