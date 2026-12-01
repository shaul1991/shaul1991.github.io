---
title: Search Visibility
summary: 외부 런타임 의존성 없이 검색엔진과 AI 검색(SEO/GEO) 가시성을 진단하는 Node.js 18+ CLI, 내부 링크 크롤러, 로컬 stdio MCP 서버, 라이브 웹 체크리스트.
year: '2026.11'
stack: [Node.js 18+, MCP, Cloudflare Workers, GitHub Actions]
featured: true
url: https://search-visibility.js.org/
repository: https://github.com/shaul1991/search-visibility
facts: [MIT 오픈소스 v1.1.0, 자동화 테스트 94개 통과, 라이브 웹 체크리스트 운영]
initials: SV
---

<section id="problem" class="story-section">
  <p class="section-label">01 · 시작한 이유</p>
  <h2>배포할 때마다 SEO와 AI 검색 가시성을 한 번에 점검할 로컬 도구가 필요했습니다.</h2>
  <p class="section-intro">웹사이트를 운영할 때 Google·네이버·Bing 색인 조건과 ChatGPT·Perplexity 등 AI 크롤러 허용 여부, <code>llms.txt</code>, 깨진 내부 링크를 매번 수동으로 확인하기 어렵습니다. 유료 GEO 도구는 구독 부담이 크고, 로컬 CLI나 코딩 에이전트·CI 게이트에 바로 붙일 수 있는 오픈소스가 부족했습니다.</p>
</section>

<section id="architecture" class="story-section">
  <p class="section-label">02 · 설계와 구현</p>
  <h2>의존성 0개로 즉시 실행하고, CLI·MCP·웹 체크리스트를 하나의 엔진으로 연결했습니다.</h2>
  <div class="value-grid">
    <article class="value-card">
      <h3>Zero-dependency CLI & 크롤러</h3>
      <p>외부 npm 패키지 없이 Node.js 18+ 표준 라이브러리만으로 기술 SEO, <code>robots.txt</code> AI 봇 정책, <code>llms.txt</code>, 동일 출처 BFS 내부 링크 크롤링을 수행합니다.</p>
    </article>
    <article class="value-card">
      <h3>로컬 stdio MCP 서버 & Agent Skills</h3>
      <p>표준 JSON-RPC 2.0 기반 <code>search-visibility mcp</code> 서버와 12개 Agent Skills를 제공해 Claude Code·Codex·Cursor에서 바로 진단을 호출할 수 있습니다.</p>
    </article>
    <article class="value-card">
      <h3>전후 비교 & 통계 검증</h3>
      <p>경쟁사 Share of Voice, Citation Gap, Wilson 95% 신뢰구간 계산, 다국어 Search Console CSV 파싱과 전후 비교(<code>compare</code>)를 지원합니다.</p>
    </article>
    <article class="value-card">
      <h3>보안과 라이브 웹 체크리스트</h3>
      <p>Cloudflare Worker 기반 라이브 체크리스트(<code>search-visibility.js.org</code>)에 리다이렉트 홉별 SSRF 방어(localhost·사설 IP·메타데이터 IP 차단)를 적용했습니다.</p>
    </article>
  </div>
</section>

<section id="status" class="story-section">
  <p class="section-label">03 · 검증과 운영</p>
  <h2>로컬 루프백 통합 테스트 94개 통과, 실제 블로그 CI 게이트에 적용 중입니다.</h2>
  <ol class="timeline">
    <li><strong>v1.0.0 · v1.1.0</strong><span>MIT 라이선스 공개 릴리즈, Node 18·24 GitHub Actions CI 자동 검증.</span></li>
    <li><strong>라이브 운영</strong><span><code>https://search-visibility.js.org/</code> 웹 체크리스트 상시 운영 및 <code>ai-team.shaul.kr</code> PR 빌드 게이트 적용.</span></li>
  </ol>
</section>
