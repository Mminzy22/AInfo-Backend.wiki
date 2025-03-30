<html>
<body>
<hr>
<h1>🎯 Git Commit 규칙</h1>
<h2>📌 커밋 메시지 작성 형식</h2>
<pre><code>&lt;이모지&gt; &lt;태그&gt;: &lt;설명&gt;
</code></pre>
<ul>
<li>
<p><strong>이모지</strong>와 <strong>태그</strong>를 활용하여 커밋 목적을 명확히 구분</p>
</li>
<li>
<p>설명은 <strong>가능하면 영어로 작성</strong> (필수는 아님)</p>
</li>
<li>
<p>본문이 필요한 경우, 변경 내용과 <strong>이유</strong>를 적되 <strong>어떻게 했는지는 생략</strong></p>
</li>
</ul>
<hr>
<h2>📌 커밋 유형 및 예시</h2>

이모지 | 태그 | 설명 | 예시
-- | -- | -- | --
🎉 | Init | 프로젝트 초기화 | 🎉 Init: 최초 커밋
🔧 | Setup | 환경 설정 관련 변경 | 🔧 Setup: .gitignore 및 requirements.txt 설정
🏗 | Build | 프로젝트 구조 변경 | 🏗 Build: 프로젝트 폴더 구조 변경
✨ | Feature | 새로운 기능 추가 | ✨ Feature: 사용자 인증 기능 추가
🐛 | Fix | 버그 수정 | 🐛 Fix: 토큰 만료 문제 해결
♻️ | Refactor | 코드 리팩토링 (기능 변경 없음) | ♻️ Refactor: 인증 로직 개선
🚀 | Deploy | 배포 관련 작업 | 🚀 Deploy: 프로덕션 배포 준비
📝 | Docs | 문서 수정 및 업데이트 | 📝 Docs: API 문서 업데이트
✅ | Test | 테스트 코드 추가 또는 수정 | ✅ Test: 로그인 API 단위 테스트 추가
🔥 | Remove | 코드 또는 파일 삭제 | 🔥 Remove: 사용되지 않는 함수 삭제
🔄 | Update | 라이브러리 및 종속성 업데이트 | 🔄 Update: Django 4.2로 업그레이드
🛠 | Chore | 기타 유지보수 작업 | 🛠 Chore: pre-commit 훅 업데이트
🌐 | I18n | 다국어 및 번역 관련 변경 | 🌐 I18n: 한국어 번역 추가
⚡️ | Performance | 성능 최적화 | ⚡️ Performance: 쿼리 성능 최적화


<hr>
<h2>📌 커밋 메시지 예시</h2>
<pre><code class="language-bash">git commit -m "🎉 Init: Django 프로젝트 초기 설정"
git commit -m "🔧 Setup: .gitignore 파일 설정"
git commit -m "✨ Feature: users 앱 생성 및 설정 추가"
git commit -m "♻️ Refactor: 인증 로직 개선"
git commit -m "🐛 Fix: 로그인 시 비밀번호 검증 오류 수정"
git commit -m "🔥 Remove: 사용되지 않는 함수 삭제"
git commit -m "📝 Docs: README.md 업데이트"
</code></pre>
<hr>
<h2>📌 Git 기본 규칙</h2>
<h3><strong>1️⃣ <code inline="">main</code> 브랜치는 직접 수정하지 않는다.</strong></h3>
<ul>
<li>
<p><code inline="">main</code>은 배포용 브랜치 → <strong>항상 기능별 브랜치에서 작업</strong></p>
</li>
</ul>
<h3><strong>2️⃣ 기능별 브랜치 생성</strong></h3>
<pre><code class="language-bash">git switch -c feature/기능명
</code></pre>
<h3><strong>3️⃣ 기능 개발 후 커밋 &amp; push</strong></h3>
<pre><code class="language-bash">git add .
git commit -m "✨ Feature: 새로운 기능 추가"
git push origin feature/기능명
</code></pre>
<h3><strong>4️⃣ 최신 <code inline="">main</code> 반영하기</strong></h3>
<pre><code class="language-bash">git switch main
git pull
git switch feature/기능명
git merge main
</code></pre>
<h3><strong>5️⃣ 충돌 해결 후 커밋 &amp; 푸시</strong></h3>
<pre><code class="language-bash">git add .
git commit -m "🐛 Fix: 충돌 해결"
git push
</code></pre>
<h3><strong>6️⃣ Pull Request(PR) 요청</strong></h3>
<ul>
<li>
<p>GitHub에서 PR 생성 → 팀원 검토 후 merge 🚀</p>
</li>
</ul>
<hr>
</body></html><!--EndFragment-->
</body>
</html>