---
title: k8s-guard
summary: Kubernetes YAML, Dockerfile, Terraform 설정의 운영·보안·비용 함정을 배포 전에 점검하고 AI 수정 프롬프트를 생성하는 Zero-dependency 감사 CLI & MCP 서버.
year: '2026.12'
stack: [Node.js 18+, Kubernetes, Terraform, MCP]
featured: true
repository: https://github.com/shaul1991/k8s-guard
facts: [MIT 오픈소스, Zero-dependency Node 18+, CLI · MCP · 웹 지원]
initials: KG
---

<section id="problem" class="story-section">
  <p class="section-label">01 · 시작한 이유</p>
  <h2>인프라 설정의 작은 누락이 장애와 과금 폭탄으로 이어지는 문제를 배포 전에 막고자 했습니다.</h2>
  <p class="section-intro"><code>resources</code> 누락, <code>:latest</code> 태그, <code>readinessProbe</code> 미설정, <code>Service</code> selector 불일치, HPA <code>maxReplicas</code>와 DB 커넥션 풀 충돌, Terraform <code>0.0.0.0/0</code> 민감 포트 개방 같은 실수는 배포 전 정적 감사로 충분히 걸러낼 수 있습니다.</p>
</section>

<section id="architecture" class="story-section">
  <p class="section-label">02 · 주요 기능</p>
  <h2>별도 바이너리 설치 없이 Node.js 18+로 K8s·Dockerfile·Terraform을 함께 검사합니다.</h2>
  <div class="value-grid">
    <article class="value-card">
      <h3>멀티문서 경량 YAML 파서</h3>
      <p>외부 의존성 없이 <code>---</code> 구분자가 포함된 Kubernetes 멀티문서 매니페스트를 직접 파싱해 검사합니다.</p>
    </article>
    <article class="value-card">
      <h3>운영·보안·비용 감사 규칙</h3>
      <p>K8s 리소스·프로브·보안 컨텍스트·평문 시크릿, Dockerfile, Terraform AWS 비용/보안 함정(EKS, NAT Gateway 등)을 탐지합니다.</p>
    </article>
    <article class="value-card">
      <h3>로컬 stdio MCP 서버</h3>
      <p><code>audit_infra</code> MCP 도구를 통해 코딩 에이전트가 인프라 설정을 수정하기 전·후에 스스로 감사를 실행할 수 있습니다.</p>
    </article>
  </div>
</section>
