---
title: BYO-UI
summary: 서버는 API와 경로 격리만 제공하고, 사용자가 자신의 UI를 브라우저에서 직접 로드해 사용하는 Page-Scoped Client-Hosted UI 오픈소스 레퍼런스와 라이브 데모.
year: '2026.11'
stack: [JavaScript, Cloudflare Workers, Chrome Extension, CSP Sandbox]
featured: true
url: https://byo-ui.io/
repository: https://github.com/shaul1991/byo-ui
facts: [MIT 오픈소스, 라이브 데모 byo-ui.io, 의존성 0개 레퍼런스 서버]
initials: BY
---

<section id="problem" class="story-section">
  <p class="section-label">01 · 시작한 이유</p>
  <h2>AI가 UI를 몇 분 만에 만들 수 있는 시대, 왜 모든 사용자가 같은 화면을 써야 할까요?</h2>
  <p class="section-intro">기존 웹 서비스는 서버가 고정된 UI를 내려주고 사용자는 정해진 화면에 맞춰야 합니다. BYO-UI는 서비스의 데이터·권한 경계는 서버가 지키되, 화면 표현은 사용자가 원하는 UI로 안전하게 갈아끼울 수 있는 아키텍처를 실험한 오픈소스입니다.</p>
</section>

<section id="architecture" class="story-section">
  <p class="section-label">02 · 핵심 구조</p>
  <h2>경로 격리와 CSP 샌드박스로 안전한 클라이언트 호스팅 UI를 구현했습니다.</h2>
  <div class="value-grid">
    <article class="value-card">
      <h3>경로 단위 격리 (Page-Scoped)</h3>
      <p>쿠키 <code>Path</code> 격리와 경로별 권한 게이트로 특정 페이지에서만 커스텀 UI를 허용하고, 비허용 경로(<code>/blocked</code>)는 403으로 차단합니다.</p>
    </article>
    <article class="value-card">
      <h3>CSP iframe 샌드박스</h3>
      <p>외부 네트워크 유출을 막는 <code>connect-src 'none'</code> CSP 샌드박스 안에서 사용자 정의 UI를 렌더링해 보안 경계를 유지합니다.</p>
    </article>
    <article class="value-card">
      <h3>라이브 데모 & 금융 예제</h3>
      <p><code>byo-ui.io/demo</code>에서 3가지 UI 모드 전환을, <code>byo-ui.io/finance</code>에서 기업 재무정보 BYO-UI 예제를 바로 체험할 수 있습니다.</p>
    </article>
    <article class="value-card">
      <h3>Chrome Extension (MV3)</h3>
      <p>Manifest V3 크롬 확장과 의존성 0개 Node 레퍼런스 서버를 함께 제공해 로컬에서도 바로 재현할 수 있습니다.</p>
    </article>
  </div>
</section>
