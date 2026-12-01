---
title: lnkib.com
summary: Instagram 댓글 키워드 기반 공개 답글·자동 DM 발송과 링크인바이오 페이지를 하나로 연결하는 크리에이터 운영 자동화 서비스.
year: '2026'
stack: [TypeScript, NestJS, Next.js, PostgreSQL, Meta API]
featured: true
url: https://lnkib.com/about
facts: [라이브 서비스 운영 중, 실제 Instagram 계정 검증, Blue/Green 자동 배포]
initials: LK
---

<section id="problem" class="story-section">
  <p class="section-label">01 · 시작한 이유</p>
  <h2>크리에이터가 댓글 응대와 링크 안내를 수동으로 반복하는 병목을 줄이기 위해 만들었습니다.</h2>
  <p class="section-intro">Instagram 게시물에 댓글이 달릴 때마다 일일이 답글을 달고 DM으로 링크를 보내는 작업은 크리에이터에게 큰 반복 부담입니다. 댓글 키워드 감지부터 공개 답글, 자동 DM, 링크인바이오 페이지까지 한 흐름으로 연결했습니다.</p>
</section>

<section id="architecture" class="story-section">
  <p class="section-label">02 · 구현과 운영</p>
  <h2>기획·디자인·개발·출시·운영 모니터링까지 직접 구축해 실제 계정에서 검증했습니다.</h2>
  <div class="value-grid">
    <article class="value-card">
      <h3>Meta 공식 API 자동화</h3>
      <p>Instagram 웹훅과 공식 Graph API를 연동해 댓글 키워드 매칭, 공개 답글, 자동 DM 발송을 실제 운영 계정에서 검증했습니다.</p>
    </article>
    <article class="value-card">
      <h3>링크인바이오 & BYO-UI 샌드박스</h3>
      <p>기본 템플릿 바이오 페이지와 함께 화이트리스트 기반 격리 iframe·CSP 샌드박스 커스텀 UI 모드를 지원합니다.</p>
    </article>
    <article class="value-card">
      <h3>무중단 배포와 운영 감시</h3>
      <p>GitHub Actions 기반 OCI Blue/Green 자동 배포 파이프라인과 상시 헬스체크·운영 모니터링을 구축했습니다.</p>
    </article>
  </div>
</section>
