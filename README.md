# my-website
this website is virtual space page that personal article 

1 Fast booting for group class in undergraduate school

2 sequential actions and reactions in engineering system    

<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Research Portfolio</title>
  <style>
    :root {
      --bg-color: #05070a;
      --text-main: #e6edf3;
      --text-sub: #8b949e;
      --accent: #79c0ff;
      --border-color: rgba(255, 255, 255, 0.12);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: var(--bg-color);
      color: var(--text-main);
      font-family: -apple-system, BlinkMacSystemFont, "Pretendard", "Segoe UI", Roboto, sans-serif;
      line-height: 1.65;
      overflow-x: hidden;
      min-height: 100vh;
    }

    /* 배경 캔버스 (실사 물방울 & 파동 효과) */
    #water-canvas {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
      pointer-events: none;
    }

    /* 메인 컨테이너 */
    .container {
      position: relative;
      z-index: 1;
      max-width: 680px;
      margin: 0 auto;
      padding: 16vh 24px 12vh;
    }

    /* 헤더 (1~2줄 요약) */
    header {
      margin-bottom: 56px;
    }

    h1 {
      font-size: 1.85rem;
      font-weight: 500;
      letter-spacing: -0.02em;
      margin-bottom: 10px;
      color: #ffffff;
    }

    .tagline {
      font-size: 0.98rem;
      color: var(--text-sub);
      font-weight: 300;
    }

    /* 아코디언 메뉴 */
    .accordion-list {
      border-top: 1px solid var(--border-color);
    }

    .accordion-item {
      border-bottom: 1px solid var(--border-color);
    }

    .accordion-header {
      width: 100%;
      background: none;
      border: none;
      color: var(--text-main);
      padding: 20px 4px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      cursor: pointer;
      text-align: left;
      transition: color 0.25s ease;
    }

    .accordion-header:hover {
      color: var(--accent);
    }

    .header-left {
      display: flex;
      align-items: baseline;
      gap: 16px;
    }

    .item-title {
      font-size: 1.05rem;
      font-weight: 500;
      min-width: 110px;
    }

    .item-preview {
      font-size: 0.9rem;
      color: var(--text-sub);
      font-weight: 300;
      transition: opacity 0.25s ease;
    }

    .accordion-item.active .item-preview {
      opacity: 0;
    }

    .icon {
      font-size: 1.1rem;
      color: var(--text-sub);
      transition: transform 0.3s ease;
      font-weight: 300;
    }

    .accordion-item.active .icon {
      transform: rotate(45deg);
      color: var(--accent);
    }

    /* 아코디언 펼침 내용 */
    .accordion-content {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s cubic-bezier(0.25, 1, 0.5, 1), opacity 0.35s ease;
      opacity: 0;
    }

    .accordion-item.active .accordion-content {
      opacity: 1;
    }

    .content-inner {
      padding: 4px 4px 28px 126px;
      font-size: 0.94rem;
      color: #c9d1d9;
      font-weight: 300;
    }

    .content-inner p {
      margin-bottom: 12px;
    }

    .pub-item {
      margin-bottom: 16px;
    }

    .pub-title {
      color: #ffffff;
      font-weight: 400;
      display: block;
    }

    .pub-meta {
      font-size: 0.85rem;
      color: var(--text-sub);
    }

    a {
      color: var(--accent);
      text-decoration: none;
      border-bottom: 1px solid transparent;
      transition: border-color 0.2s;
    }

    a:hover {
      border-bottom-color: var(--accent);
    }

    /* 반응형 모바일 대응 */
    @media (max-width: 600px) {
      .container {
        padding-top: 10vh;
      }
      .header-left {
        flex-direction: column;
        gap: 4px;
      }
      .content-inner {
        padding-left: 4px;
      }
    }
  </style>
</head>
<body>

  <canvas id="water-canvas"></canvas>

  <main class="container">
    <header>
      <h1>홍길동 · Gil-Dong Hong</h1>
      <p class="tagline">지능형 시스템 및 컴퓨팅 아키텍처를 연구합니다.</p>
    </header>

    <section class="accordion-list">
      <!-- 1. About -->
      <div class="accordion-item">
        <button class="accordion-header" aria-expanded="false">
          <div class="header-left">
            <span class="item-title">About</span>
            <span class="item-preview">연구 소개 및 소속</span>
          </div>
          <span class="icon">+</span>
        </button>
        <div class="accordion-content">
          <div class="content-inner">
            <p>
              한국대학교 컴퓨터공학과 연구실에서 분산 시스템과 자율 컴퓨팅 환경을 연구하고 있습니다.
              복잡한 연산 구조를 단순화하고 안정적인 시스템 동작을 설계하는 데 관심이 있습니다.
            </p>
            <p>
              <strong>관심 분야:</strong> Distributed Systems, Autonomous Computing, Edge AI
            </p>
          </div>
        </div>
      </div>

      <!-- 2. Publications -->
      <div class="accordion-item">
        <button class="accordion-header" aria-expanded="false">
          <div class="header-left">
            <span class="item-title">Publications</span>
            <span class="item-preview">주요 논문 및 학술 발표 (2)</span>
          </div>
          <span class="icon">+</span>
        </button>
        <div class="accordion-content">
          <div class="content-inner">
            <div class="pub-item">
              <span class="pub-title">Adaptive Load Balancing in High-Concurrency Backend Systems</span>
              <span class="pub-meta">Gil-Dong Hong, et al. · IEEE International Conference, 2026 · <a href="#">[PDF]</a></span>
            </div>
            <div class="pub-item">
              <span class="pub-title">Lightweight Motion Sensing Framework for Autonomous Nodes</span>
              <span class="pub-meta">Gil-Dong Hong · KIISE Transactions, 2025 · <a href="#">[Link]</a></span>
            </div>
          </div>
        </div>
      </div>

      <!-- 3. Projects -->
      <div class="accordion-item">
        <button class="accordion-header" aria-expanded="false">
          <div class="header-left">
            <span class="item-title">Projects</span>
            <span class="item-preview">진행 중인 연구 프로젝트</span>
          </div>
          <span class="icon">+</span>
        </button>
        <div class="accordion-content">
          <div class="content-inner">
            <p>
              <strong>실시간 트래픽 분산 처리 엔진 (2025 – 현재)</strong><br />
              대규모 요청 환경에서 지연 시간을 최소화하는 비동기 스케줄링 알고리즘 구현.
            </p>
            <p>
              <strong>센서 기반 자율 구동 제어 모듈 (2024 – 2025)</strong><br />
              저전력 임베디드 보드 환경에서의 움직임 감지 및 자동 제어 프로토타입 개발.
            </p>
          </div>
        </div>
      </div>

      <!-- 4. Contact -->
      <div class="accordion-item">
        <button class="accordion-header" aria-expanded="false">
          <div class="header-left">
            <span class="item-title">Contact</span>
            <span class="item-preview">이메일 및 연구 링크</span>
          </div>
          <span class="icon">+</span>
        </button>
        <div class="accordion-content">
          <div class="content-inner">
            <p>Email: <a href="mailto:researcher@example.ac.kr">researcher@example.ac.kr</a></p>
            <p>
              <a href="https://github.com" target="_blank">GitHub</a> ·
              <a href="https://google.com" target="_blank">Google Scholar</a> ·
              <a href="#">CV (PDF)</a>
            </p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <script>
    /* 1. 아코디언 인터랙션 */
    const items = document.querySelectorAll('.accordion-item');
    items.forEach(item => {
      const header = item.querySelector('.accordion-header');
      const content = item.querySelector('.accordion-content');

      header.addEventListener('click', () => {
        const isActive = item.classList.contains('active');

        // 다른 탭 닫기 (하나씩만 열리게 하려면 유지, 여러 개 동시에 열려면 아래 4줄 삭제)
        items.forEach(other => {
          other.classList.remove('active');
          other.querySelector('.accordion-header').setAttribute('aria-expanded', 'false');
          other.querySelector('.accordion-content').style.maxHeight = null;
        });

        if (!isActive) {
          item.classList.add('active');
          header.setAttribute('aria-expanded', 'true');
          content.style.maxHeight = content.scrollHeight + 'px';
        }
      });
    });

    /* 2. 실사 물방울 낙하 & 수면 파동 시뮬레이션 */
    const canvas = document.getElementById('water-canvas');
    const ctx = canvas.getContext('2d');

    let width, height;
    function resize() {
      width = canvas.width = window.innerWidth;
      height = canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resize);
    resize();

    const drops = [];
    const ripples = [];
    const splashes = [];

    // 떨어지는 3D 입체 물방울 클래스
    class WaterDrop {
      constructor() {
        this.x = Math.random() * width;
        this.y = -20;
        this.targetY = height * (0.25 + Math.random() * 0.65); // 수면 착지 지점
        this.vy = 2.5 + Math.random() * 1.5;
        this.gravity = 0.14;
        this.radius = 2.2 + Math.random() * 1.4;
      }

      update() {
        this.vy += this.gravity;
        this.y += this.vy;

        if (this.y >= this.targetY) {
          createRipple(this.x, this.targetY, this.radius);
          createSplash(this.x, this.targetY);
          return false; // 소멸
        }
        return true;
      }

      draw() {
        ctx.save();
        // 물방울 꼬리(수분 잔상)
        const tailLength = this.vy * 2.2;
        const grad = ctx.createLinearGradient(this.x, this.y - tailLength, this.x, this.y + this.radius);
        grad.addColorStop(0, 'rgba(180, 215, 255, 0)');
        grad.addColorStop(0.7, 'rgba(190, 225, 255, 0.25)');
        grad.addColorStop(1, 'rgba(230, 245, 255, 0.85)');

        ctx.beginPath();
        ctx.moveTo(this.x, this.y - tailLength);
        ctx.quadraticCurveTo(this.x - this.radius, this.y, this.x, this.y + this.radius);
        ctx.quadraticCurveTo(this.x + this.radius, this.y, this.x, this.y - tailLength);
