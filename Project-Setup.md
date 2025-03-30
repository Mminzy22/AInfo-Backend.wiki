
## 💿 설치 및 실행 방법

### 1. 백엔드 프로젝트 클론

```bash
git clone https://github.com/your-repo/AInfo-Backend.git
cd AInfo-Backend
```

### 2. 환경 변수 설정

`.env` 파일을 생성하여 필요한 환경 변수를 설정합니다.

```
# 디버그 모드 (운영에서는 False)
DEBUG=True
# DEBUG=False

# Django Secret Key
DJANGO_SECRET_KEY="YOUR DJANGO_SECRET_Key"

# 운영 환경에서만 적용됨
ALLOWED_HOSTS=example.com
CORS_ALLOWED_ORIGINS=http://example.com

# 운영 환경에서만 적용됨 (개발 환경에서는 SQLite 사용)
DATABASE_URL=postgres://<이름>:<패스워드>@<이름>.czc602cim9iz.ap-northeast-2.rds.amazonaws.com:5432/<DB이름>

# 로컬 개발 환경용 Google OAuth & Redirect URI
GOOGLE_CLIENT_ID=YOUR GOOGLE_CLIENT_ID

# 운영 환경용 Google OAuth & Redirect URI
# GOOGLE_CLIENT_ID=your-prod-client-id

# OPENAI_API Key
OPENAI_API_KEY="YOUR OPENAI_API_KEY"

# DB API Key 
GOV24_API_KEY="YOUR API KEY" 
YOUTH_POLICY_API_KEY="YOUR API KEY" 
EMPLOYMENT_API_KEY="YOUR API KEY" 

# PDF 파일명(경로는 settings.py에서 자동으로 설정됨) 
PDF_PATH=2025년_중앙부처_및_지자체_창업지원사업_안내책자.pdf

# ChromaDB 저장 경로 
CHROMA_DB_DIR=./chroma_db

# 기본 권한 클래스 설정
DEFAULT_PERMISSION_CLASSES=rest_framework.permissions.IsAuthenticated

# 웹 검색 API
TAVILY_API_KEY="YOUR API KEY"

# Gmail SMTP서버 관련 설정
EMAIL_PORT="YOUR PORT"
EMAIL_ID="YOUR EMAIL ID"
EMAIL_APP_PW="YOUR EMAIL APP PW"
```

### 3. 패키지 설치

```bash
pip install -r requirements.txt
```

### 4. 데이터베이스 마이그레이션

```bash
python manage.py migrate
```

### 5. 데이터 로드

```bash
python -m dataload.load_data
```

### 6. 서버 실행

```bash
docker run --rm -p 6379:6379 --name redis-server redis
python manage.py runserver

# celery-worker 실행
celery -A config worker --loglevel=info
# celery-beat 실행
celery -A config beat --loglevel=info
```