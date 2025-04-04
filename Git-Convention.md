Welcome to the NBE4-5-3-Team07 wiki!
<h1> 깃 컨벤션 </h1>

<ol>
<li><strong><code>main</code> 브랜치는 항상 배포 가능한 상태를 유지</strong>
모든 변경 사항은 <code>main</code>에서 분기하여 개발 후 즉시 병합/배포</li>
<li><strong>기능 단위 브랜치 사용</strong><code>feat/이슈번호</code> 형식으로 생성 (예: <code>feat/#3</code>)</li>
</ol>
<ul>
<li>브랜치는 영어로!</li>
<li>권장 유형: <code>feat</code>(기능), <code>fix</code>(버그), <code>docs</code>(문서), <code>refact</code>(리팩토링)</li>
</ul>
<ol>
<li><strong>리뷰 반영</strong>: PR요청 있을 시 자주자주 확인합시다!</li>
</ol>
<h3>작업 흐름</h3>
<ol>
<li>
<p><code>main</code>에서 새 브랜치 생성 (기능 개발 시 반드시 이슈에 맞는 브랜치를 생성)</p>
<pre><code class="language-bash">git checkout -b feat/#3
</code></pre>
</li>
<li>
<p>주기적 커밋 &amp; 원격 저장소 푸시</p>
</li>
<li>
<p><strong>Pull Request(PR)</strong> 생성 → 코드 리뷰 진행</p>
</li>
<li>
<p><strong>Squash and Merge</strong>로 병합 → 코드 확인 후 코멘트 + merge</p>
</li>
<li>
<p><strong>자동 브랜치 삭제 활성화</strong>
GitHub 저장소 Settings → Merge Button → ☑️ Automatically delete head branches</p>
</li>
</ol>

커밋 유형 | 코드 | 사용 설명
-- | -- | --
feat: | :sparkles: | 신기능 추가
fix: | :bug: | 버그 수정
docs: | :books: | 문서 업데이트
style: | :lipstick: | 코드 포맷팅/코스메틱 변경
refactor: | :recycle: | 코드 리팩토링
test: | :white_check_mark: | 테스트 코드 추가
chore: | :wrench: | 빌드/설정 변경


<pre><code class="language-bash"># 좋은 예
git commit -m &quot;feat: 사용자 프로필 편집 기능 추가&quot;

# 나쁜 예
git commit -m &quot;기능 추가&quot;  # 유형 명시 누락!
</code></pre>
<!-- notionvc: 086e6e20-7112-4762-b4de-24b79add2e38 -->
