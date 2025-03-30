<html>
<body>
<h1>🚀 Git 브랜치 전략</h1>
<h2>📌 기본 원칙</h2>
<p>✅ <strong>Pull Request(PR) 후 승인된 사람이 머지 &amp; 브랜치 삭제</strong></p>
<hr>
<h2>1️⃣ <code inline="">main</code> 브랜치 (배포 브랜치)</h2>

<h2>2️⃣ <code inline="">develop</code> 브랜치 (통합 브랜치)</h2>

<h2>3️⃣ <code inline="">feature</code> 브랜치 (기능 개발)</h2>

<h2>4️⃣ <code inline="">release</code> 브랜치 (배포 준비)</h2>

<h2>5️⃣ <code inline="">hotfix</code> 브랜치 (긴급 버그 수정)</h2>

<h2>6️⃣ <code inline="">bugfix</code> 브랜치 (일반 버그 수정)</h2>

<h2>7️⃣ 기타 브랜치</h2>

브랜치 | 목적 | 예시
-- | -- | --
setup/* | 초기 환경 설정 | setup/docker
docs/* | 문서 수정 및 업데이트 | docs/readme-update
refactor/* | 코드 리팩토링 | refactor/auth-module
test/* | 테스트 코드 작성 및 수정 | test/unit-tests


<hr>
<h2>📌 Git 브랜치 사용 흐름</h2>
<p>1️⃣ <strong>기능 개발</strong></p>
<pre><code class="language-bash">git switch -c feature/기능명
git add .
git commit -m "✨ Feature: 새로운 기능 추가"
git push origin feature/기능명
</code></pre>
<p>2️⃣ <strong>PR 요청 후 코드 리뷰</strong></p>
<p>3️⃣ <strong>승인되면 develop에 머지 &amp; 브랜치 삭제</strong></p>
<pre><code class="language-bash">git switch develop
git pull
git merge feature/기능명
git push origin develop
git branch -d feature/기능명
</code></pre>
<p>4️⃣ <strong>배포 준비 (release 브랜치 생성)</strong></p>
<pre><code class="language-bash">git switch -c release/1.0.0
git push origin release/1.0.0
</code></pre>
<p>5️⃣ <strong>배포 완료 후 release 브랜치 삭제</strong></p>
<pre><code class="language-bash">git switch main
git merge release/1.0.0
git push origin main
git branch -d release/1.0.0
</code></pre>
</body></html><!--EndFragment-->
</body>
</html>