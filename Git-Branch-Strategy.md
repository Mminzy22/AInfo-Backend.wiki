<html>
<body>
<h1>🚀 Git 브랜치 전략</h1>
<h2>📌 기본 원칙</h2>
<p>✅ <strong>Pull Request(PR) 후 승인된 사람이 머지 &amp; 브랜치 삭제</strong></p>
<hr>
<h2>1️⃣ <code inline="">main</code> 브랜치 (배포 브랜치)</h2>
<ul>
<li>
<p><strong>목적:</strong></p>
<ul>
<li>
<p>항상 <strong>배포 가능한 안정적인 코드</strong>를 유지</p>
</li>
<li>
<p>제품 릴리즈 또는 프로덕션 환경 배포용</p>
</li>
</ul>
</li>
<li>
<p><strong>특징:</strong></p>
<ul>
<li>
<p>새로운 기능이 바로 적용되지 않음</p>
</li>
<li>
<p>테스트 &amp; 코드 검증 후에만 <code inline="">develop</code>에서 머지</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>2️⃣ <code inline="">develop</code> 브랜치 (통합 브랜치)</h2>
<ul>
<li>
<p><strong>목적:</strong></p>
<ul>
<li>
<p><strong>모든 개발 작업을 통합하는 브랜치</strong></p>
</li>
<li>
<p>개별 기능 브랜치(<code inline="">feature/*</code>)가 머지되는 중심 역할</p>
</li>
</ul>
</li>
<li>
<p><strong>특징:</strong></p>
<ul>
<li>
<p>메인 브랜치 배포 전에 테스트 &amp; 코드 리뷰 진행</p>
</li>
<li>
<p>안정성이 보장되면 <code inline="">main</code>에 머지</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>3️⃣ <code inline="">feature</code> 브랜치 (기능 개발)</h2>
<ul>
<li>
<p><strong>목적:</strong></p>
<ul>
<li>
<p>새로운 기능 추가 및 개선 작업</p>
</li>
</ul>
</li>
<li>
<p><strong>전략:</strong></p>
<ul>
<li>
<p><code inline="">develop</code>에서 분기 → 기능 개발 → <code inline="">develop</code>으로 병합</p>
</li>
<li>
<p><strong>충돌 방지를 위해 자주 <code inline="">develop</code> 최신 코드 반영</strong></p>
</li>
</ul>
</li>
<li>
<p><strong>이름 규칙:</strong></p>
<pre><code class="language-bash">feature/기능명
</code></pre>
</li>
<li>
<p><strong>예시:</strong></p>
<pre><code class="language-bash">feature/login  
feature/chatbot-ui  
feature/payment-system  
</code></pre>
</li>
</ul>
<hr>
<h2>4️⃣ <code inline="">release</code> 브랜치 (배포 준비)</h2>
<ul>
<li>
<p><strong>목적:</strong></p>
<ul>
<li>
<p>새로운 기능들을 안정화하고 배포 전 QA 테스트 진행</p>
</li>
</ul>
</li>
<li>
<p><strong>전략:</strong></p>
<ul>
<li>
<p><code inline="">develop</code>에서 분기 → 안정화 → <code inline="">main</code>으로 병합 후 배포</p>
</li>
<li>
<p>배포 완료 후, <code inline="">develop</code>에도 병합</p>
</li>
</ul>
</li>
<li>
<p><strong>이름 규칙:</strong></p>
<pre><code class="language-bash">release/버전명
</code></pre>
</li>
<li>
<p><strong>예시:</strong></p>
<pre><code class="language-bash">release/1.0.0  
</code></pre>
</li>
</ul>
<hr>
<h2>5️⃣ <code inline="">hotfix</code> 브랜치 (긴급 버그 수정)</h2>
<ul>
<li>
<p><strong>목적:</strong></p>
<ul>
<li>
<p><code inline="">main</code>에서 발생한 <strong>긴급한 버그</strong>를 빠르게 수정</p>
</li>
</ul>
</li>
<li>
<p><strong>전략:</strong></p>
<ul>
<li>
<p><code inline="">main</code>에서 분기 → 수정 후 <code inline="">main</code> &amp; <code inline="">develop</code>에 병합</p>
</li>
</ul>
</li>
<li>
<p><strong>이름 규칙:</strong></p>
<pre><code class="language-bash">hotfix/버그명
</code></pre>
</li>
<li>
<p><strong>예시:</strong></p>
<pre><code class="language-bash">hotfix/login-error  
hotfix/payment-crash  
</code></pre>
</li>
</ul>
<hr>
<h2>6️⃣ <code inline="">bugfix</code> 브랜치 (일반 버그 수정)</h2>
<ul>
<li>
<p><strong>목적:</strong></p>
<ul>
<li>
<p><code inline="">develop</code>에서 발견된 <strong>일반적인 버그</strong> 수정</p>
</li>
</ul>
</li>
<li>
<p><strong>전략:</strong></p>
<ul>
<li>
<p><code inline="">develop</code>에서 분기 → 수정 후 다시 <code inline="">develop</code>에 병합</p>
</li>
</ul>
</li>
<li>
<p><strong>이름 규칙:</strong></p>
<pre><code class="language-bash">bugfix/버그명
</code></pre>
</li>
<li>
<p><strong>예시:</strong></p>
<pre><code class="language-bash">bugfix/ui-alignment  
bugfix/database-connection  
</code></pre>
</li>
</ul>
<hr>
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