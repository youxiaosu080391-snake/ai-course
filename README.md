<!doctype html>
<html lang="zh-CN" class="antialiased">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>AI 学习课件 · 费曼训练场 V2</title>
    <style>
:root {
  --black: #000000;
  --obsidian: #0d0d11;
  --panel: rgba(255, 255, 255, 0.055);
  --panel-strong: rgba(255, 255, 255, 0.085);
  --border: rgba(255, 255, 255, 0.1);
  --border-strong: rgba(255, 255, 255, 0.18);
  --white: #ffffff;
  --muted: #86868b;
  --muted-light: #b6b6bd;
  --blue: #007aff;
  --green: #00ffa3;
  --red: #ff5f57;
  --shadow: 0 40px 110px rgba(0, 0, 0, 0.48);
  --ease: cubic-bezier(0.22, 1, 0.36, 1);
}

* {
  box-sizing: border-box;
}

html {
  min-width: 320px;
  scroll-behavior: smooth;
  -webkit-font-smoothing: antialiased;
  text-rendering: geometricPrecision;
}

body {
  margin: 0;
  min-height: 100vh;
  color: var(--white);
  background:
    radial-gradient(circle at 50% -8%, rgba(0, 122, 255, 0.22), transparent 34rem),
    radial-gradient(circle at 92% 28%, rgba(0, 255, 163, 0.08), transparent 28rem),
    linear-gradient(180deg, var(--black), var(--obsidian) 50%, var(--black));
  font-family: Inter, -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Arial, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
}

button,
input,
textarea {
  font: inherit;
}

button {
  cursor: pointer;
}

a {
  color: inherit;
  text-decoration: none;
}

.page-shell {
  min-height: 100vh;
  overflow-x: hidden;
}

.page-shell::before {
  content: "";
  position: fixed;
  inset: -30%;
  z-index: -1;
  background:
    linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.022) 1px, transparent 1px);
  background-size: 88px 88px;
  mask-image: radial-gradient(circle at 50% 20%, black, transparent 66%);
}

.site-nav {
  position: sticky;
  top: 0;
  z-index: 20;
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 72px;
  padding: 18px clamp(18px, 5vw, 72px);
  background: rgba(0, 0, 0, 0.68);
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
  backdrop-filter: blur(22px);
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  color: var(--white);
  font-size: 14px;
  font-weight: 800;
  letter-spacing: -0.01em;
}

.brand span {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--blue);
  box-shadow: 0 0 24px rgba(0, 122, 255, 0.9);
}

.nav-actions {
  display: flex;
  gap: 10px;
}

.icon-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 42px;
  height: 42px;
  border: 1px solid var(--border);
  border-radius: 999px;
  color: var(--white);
  background: rgba(255, 255, 255, 0.06);
  box-shadow: 0 20px 48px rgba(0, 0, 0, 0.32);
  transition: transform 500ms var(--ease), border-color 500ms var(--ease), background 500ms var(--ease);
}

.icon-button:hover {
  transform: scale(1.05);
  border-color: rgba(0, 122, 255, 0.6);
  background: rgba(0, 122, 255, 0.16);
}

.icon-button.danger:hover {
  border-color: rgba(255, 95, 87, 0.7);
  background: rgba(255, 95, 87, 0.14);
}

main {
  width: min(1520px, 100%);
  margin: 0 auto;
  padding: 0 clamp(18px, 5vw, 72px) 96px;
}

.hero-section {
  display: grid;
  gap: 54px;
  padding: 112px 0 88px;
  text-align: center;
}

.hero-copy {
  width: min(1120px, 100%);
  margin: 0 auto;
}

.eyebrow {
  margin: 0 0 18px;
  color: var(--blue);
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

h1,
h2,
h3,
h4,
p {
  margin-top: 0;
}

h1 {
  margin-bottom: 26px;
  color: var(--white);
  font-size: clamp(48px, 8vw, 112px);
  font-weight: 800;
  letter-spacing: -0.075em;
  line-height: 0.94;
}

.hero-subtitle {
  width: min(820px, 100%);
  margin: 0 auto;
  color: var(--muted);
  font-size: clamp(18px, 2vw, 27px);
  font-weight: 500;
  letter-spacing: -0.025em;
  line-height: 1.36;
}

.metric-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
  width: min(900px, 100%);
  margin: 0 auto;
}

.metric-card,
.glass-card {
  border: 1px solid var(--border);
  background:
    linear-gradient(145deg, rgba(255, 255, 255, 0.095), rgba(255, 255, 255, 0.035)),
    var(--panel);
  box-shadow: var(--shadow);
  backdrop-filter: blur(24px);
}

.metric-card {
  min-height: 112px;
  padding: 24px;
  border-radius: 28px;
  text-align: left;
}

.metric-card span {
  display: block;
  color: var(--white);
  font-size: 34px;
  font-weight: 800;
  letter-spacing: -0.05em;
  line-height: 1;
}

.metric-card small {
  display: block;
  margin-top: 12px;
  color: var(--muted);
}

.learning-shell {
  display: grid;
  grid-template-columns: 340px minmax(0, 1fr);
  gap: 28px;
  align-items: start;
}

.course-sidebar {
  position: sticky;
  top: 96px;
  display: grid;
  gap: 14px;
  max-height: calc(100vh - 118px);
  overflow: auto;
  padding: 16px;
  border: 1px solid var(--border);
  border-radius: 30px;
  background:
    linear-gradient(145deg, rgba(255, 255, 255, 0.085), rgba(255, 255, 255, 0.035)),
    rgba(255, 255, 255, 0.045);
  box-shadow: var(--shadow);
  backdrop-filter: blur(24px);
  scrollbar-width: none;
}

.course-sidebar::-webkit-scrollbar {
  width: 0;
  height: 0;
}

.search-wrap {
  display: grid;
  gap: 10px;
}

.search-wrap label {
  color: var(--muted-light);
  font-size: 13px;
  font-weight: 700;
}

.search-wrap input,
textarea,
.note-input {
  width: 100%;
  border: 1px solid var(--border);
  border-radius: 22px;
  outline: none;
  color: var(--white);
  background: rgba(0, 0, 0, 0.22);
  transition: border-color 500ms var(--ease), box-shadow 500ms var(--ease), background 500ms var(--ease);
}

.search-wrap input {
  height: 48px;
  padding: 0 16px;
}

.search-wrap input::placeholder,
textarea::placeholder {
  color: rgba(134, 134, 139, 0.9);
}

.search-wrap input:focus,
textarea:focus {
  border-color: rgba(0, 122, 255, 0.62);
  box-shadow: 0 0 0 6px rgba(0, 122, 255, 0.1);
}

.lesson-list {
  display: grid;
  gap: 10px;
}

.lesson-button {
  display: grid;
  grid-template-columns: 46px minmax(0, 1fr);
  gap: 12px;
  width: 100%;
  min-height: 88px;
  padding: 12px;
  border: 1px solid var(--border);
  border-radius: 22px;
  color: var(--white);
  background: rgba(255, 255, 255, 0.045);
  text-align: left;
  transition: transform 500ms var(--ease), border-color 500ms var(--ease), background 500ms var(--ease);
}

.lesson-button:hover,
.lesson-button.active {
  transform: translateY(-2px);
  border-color: rgba(0, 122, 255, 0.54);
  background: rgba(0, 122, 255, 0.11);
}

.lesson-number {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 46px;
  height: 46px;
  border-radius: 16px;
  color: var(--white);
  background: var(--blue);
  font-weight: 800;
  box-shadow: 0 16px 36px rgba(0, 122, 255, 0.24);
}

.lesson-title {
  display: block;
  overflow: hidden;
  color: var(--white);
  font-weight: 800;
  line-height: 1.25;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.lesson-meta {
  display: block;
  margin-top: 6px;
  color: var(--muted);
  font-size: 12px;
  line-height: 1.4;
}

.lesson-progress-bar {
  grid-column: 1 / -1;
  height: 5px;
  overflow: hidden;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.08);
}

.lesson-progress-bar span {
  display: block;
  height: 100%;
  border-radius: inherit;
  background: linear-gradient(90deg, var(--blue), var(--green));
}

.primary-button,
.secondary-button,
.tab-button {
  min-height: 46px;
  border-radius: 999px;
  font-weight: 800;
  transition: transform 500ms var(--ease), border-color 500ms var(--ease), background 500ms var(--ease), box-shadow 500ms var(--ease);
}

.primary-button {
  border: 0;
  color: var(--white);
  background: var(--blue);
  box-shadow: 0 20px 52px rgba(0, 122, 255, 0.24);
}

.primary-button:hover {
  transform: scale(1.025);
  box-shadow: 0 28px 70px rgba(0, 122, 255, 0.34);
}

.primary-button.compact {
  min-height: 40px;
  padding: 0 18px;
}

.secondary-button,
.tab-button {
  border: 1px solid var(--border);
  color: var(--white);
  background: rgba(255, 255, 255, 0.055);
}

.secondary-button:hover,
.tab-button:hover {
  transform: translateY(-1px);
  border-color: rgba(0, 122, 255, 0.56);
}

.full {
  width: 100%;
}

.lesson-panel {
  min-width: 0;
}

.lesson-header {
  padding: clamp(24px, 4vw, 44px);
  border-radius: 34px;
}

.lesson-header-main {
  display: flex;
  justify-content: space-between;
  gap: 24px;
}

.lesson-header h2 {
  margin: 0 0 14px;
  color: var(--white);
  font-size: clamp(40px, 5vw, 76px);
  font-weight: 800;
  letter-spacing: -0.065em;
  line-height: 0.98;
}

.lesson-header p {
  max-width: 900px;
  margin: 0;
  color: var(--muted-light);
  font-size: 18px;
  line-height: 1.62;
}

.source-link {
  flex: 0 0 auto;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 108px;
  min-height: 46px;
  padding: 0 18px;
  border: 1px solid var(--border);
  border-radius: 999px;
  color: var(--white);
  background: rgba(255, 255, 255, 0.055);
  font-weight: 800;
}

.step-row {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 12px;
  margin-top: 34px;
}

.step-button {
  min-height: 96px;
  padding: 14px;
  border: 1px solid var(--border);
  border-radius: 22px;
  color: var(--white);
  background: rgba(255, 255, 255, 0.04);
  text-align: left;
  transition: border-color 500ms var(--ease), background 500ms var(--ease), transform 500ms var(--ease);
}

.step-button:hover,
.step-button.done {
  transform: translateY(-2px);
  border-color: rgba(0, 255, 163, 0.42);
  background: rgba(0, 255, 163, 0.08);
}

.step-button strong {
  display: block;
  margin-bottom: 8px;
}

.step-button span {
  color: var(--muted);
  font-size: 12px;
  line-height: 1.45;
}

.tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 24px 0;
}

.tab-button {
  padding: 0 22px;
}

.tab-button.active {
  border-color: var(--blue);
  background: var(--blue);
}

.section-grid,
.learn-grid,
.deep-grid,
.formula-grid,
.template-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.lesson-section {
  padding: clamp(20px, 3vw, 30px);
  border-radius: 30px;
}

.block-section,
.v2-section {
  margin-top: 18px;
}

.lesson-section h3 {
  margin: 0 0 16px;
  color: var(--white);
  font-size: 22px;
  letter-spacing: -0.03em;
}

.lesson-section h4 {
  margin: 0 0 12px;
  color: var(--white);
  font-size: 16px;
}

.lesson-section p,
.lesson-section li {
  color: var(--muted-light);
  line-height: 1.72;
}

.lesson-section ul,
.lesson-section ol {
  margin: 0;
  padding-left: 22px;
}

.section-heading-row {
  display: flex;
  justify-content: space-between;
  gap: 16px;
  align-items: flex-start;
  margin-bottom: 18px;
}

.version-pill {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 46px;
  height: 30px;
  border-radius: 999px;
  color: var(--white);
  background: var(--blue);
  font-size: 12px;
  font-weight: 900;
}

.v2-stack,
.deep-block {
  display: grid;
  gap: 14px;
}

.deep-block + .deep-block {
  margin-top: 14px;
}

.deep-card,
.formula-card,
.template-card,
.learn-item,
.prompt-card,
.standard-item,
.tool-table,
.flashcard,
.feedback-box,
.gap-item,
.empty-state {
  border: 1px solid var(--border);
  border-radius: 22px;
  background: rgba(0, 0, 0, 0.24);
}

.deep-card,
.formula-card,
.template-card,
.learn-item {
  padding: 18px;
}

.deep-card strong,
.template-card strong,
.learn-item strong {
  display: block;
  margin-bottom: 10px;
  color: var(--white);
}

.learn-item p,
.standard-item p,
.tool-row p,
.template-card pre {
  margin: 0;
  color: var(--muted-light);
  line-height: 1.68;
}

.formula-card span {
  display: block;
  margin-bottom: 8px;
  color: var(--blue);
  font-size: 13px;
  font-weight: 900;
}

.formula-card strong {
  color: var(--white);
  line-height: 1.55;
}

.standard-list {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}

.standard-item {
  display: grid;
  grid-template-columns: 26px minmax(0, 1fr);
  gap: 10px;
  padding: 14px;
}

.standard-item span {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 26px;
  border-radius: 999px;
  color: #001b12;
  background: var(--green);
  font-size: 12px;
  font-weight: 900;
}

.tool-table {
  overflow: hidden;
}

.tool-row {
  display: grid;
  grid-template-columns: minmax(100px, 0.8fr) minmax(120px, 0.9fr) minmax(0, 1.5fr);
  gap: 12px;
  padding: 14px;
  border-bottom: 1px solid var(--border);
}

.tool-row:last-child {
  border-bottom: 0;
}

.tool-row strong {
  color: var(--white);
}

.tool-row span {
  color: var(--blue);
  font-weight: 900;
}

.template-card pre {
  overflow: auto;
  white-space: pre-wrap;
  font-family: inherit;
}

.concept-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.concept-chip {
  display: inline-flex;
  align-items: center;
  min-height: 32px;
  padding: 4px 11px;
  border-radius: 999px;
  color: var(--white);
  background: rgba(0, 122, 255, 0.16);
  font-size: 13px;
  font-weight: 800;
}

.teach-layout {
  display: grid;
  grid-template-columns: minmax(0, 1.15fr) minmax(320px, 0.85fr);
  gap: 18px;
}

textarea {
  min-height: 250px;
  padding: 18px;
  resize: vertical;
  line-height: 1.7;
}

.control-row,
.flash-controls {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 10px;
  margin-top: 14px;
}

.feedback-box {
  margin-top: 14px;
  padding: 16px;
  color: var(--muted-light);
}

.feedback-box.ok {
  border-color: rgba(0, 255, 163, 0.36);
  background: rgba(0, 255, 163, 0.08);
}

.prompt-list,
.quiz-stack,
.mission-checklist,
.gap-list {
  display: grid;
  gap: 12px;
}

.prompt-card {
  padding: 14px;
  color: var(--muted-light);
  line-height: 1.68;
}

.quiz-item {
  padding: 20px;
  border-radius: 26px;
}

.quiz-item fieldset {
  display: grid;
  gap: 10px;
  margin: 14px 0;
  padding: 0;
  border: 0;
}

.quiz-option,
.mission-checklist label {
  display: flex;
  gap: 10px;
  align-items: flex-start;
  min-height: 42px;
  padding: 12px;
  border: 1px solid var(--border);
  border-radius: 18px;
  color: var(--muted-light);
  background: rgba(0, 0, 0, 0.22);
}

.quiz-option.correct {
  border-color: rgba(0, 255, 163, 0.44);
  background: rgba(0, 255, 163, 0.08);
}

.quiz-option.wrong {
  border-color: rgba(255, 95, 87, 0.48);
  background: rgba(255, 95, 87, 0.1);
}

.quiz-feedback {
  margin: 12px 0 0;
  color: var(--muted-light);
  line-height: 1.65;
}

.confidence-wrap {
  display: grid;
  gap: 10px;
}

.confidence-wrap input {
  width: 100%;
  accent-color: var(--blue);
}

.flashcard {
  display: grid;
  place-items: center;
  min-height: 190px;
  padding: 28px;
  text-align: center;
}

.flashcard strong {
  color: var(--white);
  font-size: 24px;
  line-height: 1.35;
}

.flashcard p {
  margin: 0;
}

.gap-item {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 42px;
  gap: 10px;
  align-items: start;
  padding: 14px;
}

.gap-item p {
  margin: 0;
}

.empty-state {
  padding: 16px;
  color: var(--muted);
}

@media (max-width: 1160px) {
  .learning-shell,
  .teach-layout {
    grid-template-columns: 1fr;
  }

  .course-sidebar {
    position: static;
    max-height: none;
  }
}

@media (max-width: 760px) {
  .site-nav {
    padding-inline: 16px;
  }

  main {
    padding-inline: 16px;
  }

  .hero-section {
    padding: 76px 0 56px;
  }

  .metric-grid,
  .step-row,
  .section-grid,
  .learn-grid,
  .deep-grid,
  .formula-grid,
  .template-grid,
  .standard-list {
    grid-template-columns: 1fr;
  }

  .lesson-header-main {
    display: grid;
  }

  .source-link {
    width: 100%;
  }

  .lesson-title {
    white-space: normal;
  }

  .tool-row {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 480px) {
  h1 {
    font-size: 48px;
  }

  .brand {
    max-width: 220px;
  }

  .metric-card,
  .lesson-header,
  .lesson-section {
    border-radius: 24px;
  }

  .tabs {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

</style>
  </head>
  <body>
    <div class="page-shell">
      <header class="site-nav">
        <a class="brand" href="#top" aria-label="AI 学习课件费曼训练场">
          <span></span>
          AI Course · Feynman V2
        </a>
        <div class="nav-actions">
          <button class="icon-button" type="button" data-export aria-label="导出学习记录" title="导出学习记录">↓</button>
          <button class="icon-button danger" type="button" data-reset aria-label="重置进度" title="重置进度">↺</button>
        </div>
      </header>

      <main id="top">
        <section class="hero-section">
          <div class="hero-copy">
            <p class="eyebrow">Deep Thinking System · Feynman Method</p>
            <h1>把 AI 课程，学成能讲清楚的能力。</h1>
            <p class="hero-subtitle">
              第二版保留完整课程知识：基础概念、提示词分层、四大要素、语料工程、内容运营、工具搭配、数字员工与个人增长系统。
            </p>
          </div>

          <div class="metric-grid" aria-label="学习进度">
            <div class="metric-card">
              <span id="metric-lessons">0/6</span>
              <small>课程完成</small>
            </div>
            <div class="metric-card">
              <span id="metric-steps">0/30</span>
              <small>循环节点</small>
            </div>
            <div class="metric-card">
              <span id="metric-confidence">0</span>
              <small>平均掌握度</small>
            </div>
          </div>
        </section>

        <section class="learning-shell">
          <aside class="course-sidebar" aria-label="课程目录">
            <div class="search-wrap">
              <label for="course-search">搜索课程知识</label>
              <input id="course-search" type="search" placeholder="MCP / 语料一致性 / 低粉爆款">
            </div>
            <div class="lesson-list" id="lesson-list"></div>
            <button class="primary-button full" type="button" data-next>下一讲</button>
          </aside>

          <section class="lesson-panel" aria-live="polite">
            <div id="lesson-content"></div>
          </section>
        </section>
      </main>
    </div>

    <script>
window.COURSE_DATA = [
  {
    id: "lesson-1",
    order: "01",
    title: "元提示词五步法",
    subtitle: "AI 时代的原能力",
    source: "3期_第1讲_元提示词五步法 (1).pdf",
    sourceHref: "../raw:原始资料层/ai学习课件/3期_第1讲_元提示词五步法 (1).pdf",
    pages: 42,
    feynmanGoal: "能用生活例子讲清楚：为什么好结果来自清晰问题、足够上下文、稳定规则和持续反馈。",
    oneSentence: "提示词不是一句命令，而是一套让 AI 明确目标、边界、资料和验收标准的协作系统。",
    analogy: "把 AI 当成新同事：原提示词像你先说明业务问题，系统提示词像岗位说明书，用户提示词像今天交办的任务，上下文和知识库像交给他的资料包。",
    concepts: [
      "原提示词",
      "系统提示词",
      "用户提示词",
      "上下文",
      "知识库",
      "问题定义专家",
      "负反馈迭代",
      "模型搭配",
      "API",
      "工作流"
    ],
    learn: [
      {
        label: "三层提示词",
        text: "原提示词负责把混乱需求变成清晰问题，系统提示词负责长期角色和规则，用户提示词负责单次任务。三者分层，输出才稳定。"
      },
      {
        label: "AI 干活三步",
        text: "先说清任务和背景，再给材料与标准，最后根据结果给负反馈。不要指望第一次输出就完美。"
      },
      {
        label: "知识库不是万能",
        text: "知识库提供上下文和事实边界，但仍需要你定义目标、判断质量、拆解流程。资料越干净，AI 越容易稳定发挥。"
      },
      {
        label: "模型要测试",
        text: "同一个提示词在不同模型上的表现会不同。重要任务要用同样样本做横向测试，再选模型搭配。"
      }
    ],
    workflow: [
      "把真实需求说成一个可判断的问题",
      "补齐背景、角色、目标用户、输出场景",
      "定义输出格式、质量标准和禁止事项",
      "让 AI 先复述理解，再开始执行",
      "根据差距给负反馈，迭代系统提示词"
    ],
    easyMistakes: [
      "只写一句命令，不给背景和标准",
      "把系统提示词、用户提示词混在一起",
      "把所有任务都塞进一个对话，不拆流程",
      "不保存迭代后的好提示词，下一次从零开始"
    ],
    explainPrompts: [
      "用给新员工派活的例子，解释原提示词、系统提示词、用户提示词的区别。",
      "把“知识库”和“上下文”的关系讲给一个完全没用过 AI 的朋友听。",
      "用一句话说明为什么负反馈比反复换提示词更重要。"
    ],
    flashcards: [
      {
        front: "什么是原提示词？",
        back: "它是一切协作的起点，用来定义真实问题、目标、背景和需要 AI 帮你一起完成的方向。"
      },
      {
        front: "系统提示词和用户提示词的区别是什么？",
        back: "系统提示词是长期角色与规则，用户提示词是某一次具体任务。"
      },
      {
        front: "为什么要让 AI 先复述理解？",
        back: "可以提前发现需求偏差，减少后面大段输出跑偏的成本。"
      }
    ],
    quiz: [
      {
        q: "如果你想长期复用一个“问题定义专家”，最适合沉淀成什么？",
        options: ["系统提示词", "一次性用户提问", "随手截图", "模型名称"],
        answer: 0,
        explain: "长期复用的角色、流程和判断标准应沉淀为系统提示词。"
      },
      {
        q: "AI 输出不理想时，最符合课程思路的第一反应是什么？",
        options: ["直接换一个领域", "给出差距和标准，继续负反馈迭代", "删除所有上下文", "只要求语气更好"],
        answer: 1,
        explain: "关键是评估结果离目标的差距，再给可执行的负反馈。"
      },
      {
        q: "知识库对 AI 协作最大的价值是？",
        options: ["让人不用判断", "提供稳定上下文和事实材料", "替代业务目标", "保证所有模型结果一样"],
        answer: 1,
        explain: "知识库负责材料和边界，目标、判断和迭代仍然需要人来负责。"
      }
    ],
    mission: {
      title: "把一个模糊需求改写成可执行提示词",
      steps: [
        "写下一个你真实想让 AI 帮忙的任务",
        "补齐背景、目标用户、输出格式和成功标准",
        "让 AI 先复述它的理解",
        "根据复述结果补充边界，再输出第一版"
      ],
      template: "我的任务是：\n背景是：\n目标用户是：\n输出格式是：\n好结果的标准是：\n请先复述你的理解，再执行。"
    }
  },
  {
    id: "lesson-2",
    order: "02",
    title: "AI 万能写作开锁术",
    subtitle: "从结构化写作到逆向拆解",
    source: "3期_第2讲_AI万能写作开锁术.pdf",
    sourceHref: "../raw:原始资料层/ai学习课件/3期_第2讲_AI万能写作开锁术.pdf",
    pages: 38,
    feynmanGoal: "能讲清楚：好文案不是让 AI 凭空写，而是先拆结构、心理模型和风格，再让 AI 复现。",
    oneSentence: "AI 写作的关键不是“帮我写一篇”，而是把好文案拆成可复用的结构和标准。",
    analogy: "像学一道菜：不要只看成品，要拆食材、火候、步骤、味型，再让 AI 按同一套菜谱做新菜。",
    concepts: [
      "工程思维写作",
      "逆向拆解",
      "万能钥匙",
      "文案骨架",
      "心理模型",
      "风格配置",
      "模型差异",
      "评估结果",
      "负反馈",
      "智能体迭代"
    ],
    learn: [
      {
        label: "结构化写作",
        text: "先确定受众、场景、目的、结构和语气，再让 AI 写。结构比灵感稳定。"
      },
      {
        label: "逆向拆解",
        text: "把优秀文案拆成开头、冲突、论证、转折、金句和行动指令，找到它为什么有效。"
      },
      {
        label: "心理模型",
        text: "文案之所以打动人，常常来自损失规避、身份认同、认知冲突、二元对立等心理机制。"
      },
      {
        label: "结果评估",
        text: "生成后要对照原文节奏、字数、情绪密度和关键结构，不合格就给具体负反馈。"
      }
    ],
    workflow: [
      "选一篇高质量对标文案",
      "拆出文案骨架和关键心理触发点",
      "提炼语气、句式、节奏和禁区",
      "生成适配新主题的系统提示词",
      "用样例测试，按差距继续迭代"
    ],
    easyMistakes: [
      "只让 AI 仿写语气，却没有拆心理机制",
      "只看结果，不看拆解过程",
      "提示词过长但没有真正的验收标准",
      "把拆解、生成、评估全塞进一个步骤"
    ],
    explainPrompts: [
      "用“学做菜”的比喻解释为什么文案要先拆解再仿写。",
      "向新人解释：什么叫文案的心理模型，为什么它比句子漂亮更重要。",
      "用一个例子讲清楚：工程思维写作和灵感式写作有什么区别。"
    ],
    flashcards: [
      {
        front: "万能写作开锁术解决的核心问题是什么？",
        back: "把写作从凭感觉变成可拆解、可复用、可评估、可迭代的流程。"
      },
      {
        front: "逆向拆解时至少要看哪三类东西？",
        back: "结构骨架、心理触发、语言风格。"
      },
      {
        front: "为什么不同模型要交叉测试？",
        back: "不同模型的遵循能力、表达风格和推理深度不同，同一任务会产生不同质量。"
      }
    ],
    quiz: [
      {
        q: "课程更推荐怎样做文案仿写？",
        options: ["直接让 AI 模仿语气", "先拆结构和心理机制，再生成提示词", "只要求字数一样", "只换标题"],
        answer: 1,
        explain: "核心是拆出可复用的文案骨架、心理模型和风格规则。"
      },
      {
        q: "如果生成文案超字数，最有效的反馈是？",
        options: ["“再短一点”", "“按原文段落数和字数区间重写，并保留冲突结构”", "“换个模型随便写”", "“写得高级一点”"],
        answer: 1,
        explain: "负反馈要具体到可执行标准，不能只给抽象感受。"
      },
      {
        q: "文案心理模型的作用是？",
        options: ["让文案更玄", "解释文案为什么能触发用户反应", "替代产品信息", "减少事实准确性"],
        answer: 1,
        explain: "心理模型用于解释用户为什么被吸引、被说服或产生行动。"
      }
    ],
    mission: {
      title: "拆一篇你喜欢的爆款文案",
      steps: [
        "复制一篇你认为有效的文案",
        "标出它的开头、冲突、论证、转折、结尾",
        "写出它用了哪些心理触发",
        "生成一版适配你自己主题的仿写提示词"
      ],
      template: "对标文案：\n骨架拆解：\n心理触发：\n语气和句式：\n我的新主题：\n生成要求："
    }
  },
  {
    id: "lesson-3",
    order: "03",
    title: "掌握爆款流量密码",
    subtitle: "对标、低粉爆款与内容运营",
    source: "3期_第3讲_掌握爆款流量密码.pdf",
    sourceHref: "../raw:原始资料层/ai学习课件/3期_第3讲_掌握爆款流量密码.pdf",
    pages: 10,
    feynmanGoal: "能把“找对标”讲成一套可执行标准，而不是凭感觉刷账号。",
    oneSentence: "内容运营的本质是让人看见、让人信任、让人付钱，而对标库是把运气变成系统的入口。",
    analogy: "像开店选址：不是看哪家店最热闹就学谁，而是看它是不是小店爆了、能不能赚钱、你能不能复制、和你的人群是否匹配。",
    concepts: [
      "内容运营",
      "像素级模仿",
      "低粉爆款",
      "变现情况",
      "模仿条件",
      "匹配程度",
      "对标审计",
      "CRS 商业意图",
      "V 指数",
      "对标库"
    ],
    learn: [
      {
        label: "内容三目标",
        text: "先让人看见，再让人信任，最后让人愿意付钱。流量不是终点，业务结果才是终点。"
      },
      {
        label: "四个对标标准",
        text: "优先找低粉爆款，看变现情况、模仿条件和匹配程度。标准越量化，AI 越不容易发散。"
      },
      {
        label: "Agent 更适合找对标",
        text: "Chat Bot 容易停留在回答，Agent 更适合理解需求后自动搜索、收集、筛选和整理。"
      },
      {
        label: "对标库要持续监控",
        text: "一次性找完不够，展示端、存储端和工作流端要连起来，让新内容不断进入系统。"
      }
    ],
    workflow: [
      "定义你的账号领域、人群和变现目标",
      "给出低粉爆款、商业意图和匹配度标准",
      "用 AI 浏览器或 Agent 搜索候选账号",
      "按 CRS、V 指数、模仿条件打分",
      "沉淀到对标库并持续监控更新"
    ],
    easyMistakes: [
      "找大号爆款，却忽略自己是否能复制",
      "只写“找低粉爆款”，不定义低粉和爆款",
      "只分析已有账号，不建立持续更新机制",
      "只看播放量，不看信任和付费线索"
    ],
    explainPrompts: [
      "用开店选址的例子解释为什么对标要看四个标准。",
      "把 V 指数和低粉爆款讲给一个刚做账号的人听。",
      "解释为什么 Chat Bot 找对标容易发散，而 Agent 更适合。"
    ],
    flashcards: [
      {
        front: "找对标的四个标准是什么？",
        back: "低粉爆款、变现情况、模仿条件、匹配程度。"
      },
      {
        front: "内容运营的三层目标是什么？",
        back: "让人看见、让人信任、让人付钱。"
      },
      {
        front: "为什么要建立对标库？",
        back: "把一次性分析变成持续监控，让选题、风格和脚本有稳定来源。"
      }
    ],
    quiz: [
      {
        q: "为什么优先找低粉爆款？",
        options: ["因为大号不值得看", "因为它更能证明内容本身有复制价值", "因为粉丝少一定容易赚钱", "因为不用分析"],
        answer: 1,
        explain: "低粉仍能爆，说明内容机制可能有效，而不是只靠账号体量。"
      },
      {
        q: "“找 10 个对标账号”容易跑偏的主要原因是？",
        options: ["模型太强", "没有给清晰量化标准", "账号太多", "平台不能搜索"],
        answer: 1,
        explain: "缺少标准时，AI 会按自己的理解发散。"
      },
      {
        q: "对标库最理想的形态是？",
        options: ["一次性表格", "展示、存储、工作流持续联动", "只收藏链接", "只截图"],
        answer: 1,
        explain: "课程强调持续监控，而不是一次性找完。"
      }
    ],
    mission: {
      title: "建立一张迷你对标审计表",
      steps: [
        "写出你的账号领域和变现目标",
        "定义低粉、爆款、商业意图、匹配度标准",
        "找 3 个候选账号",
        "按四个标准打分并选择 1 个重点拆解"
      ],
      template: "账号领域：\n变现目标：\n低粉爆款定义：\n候选账号：\nCRS / V 指数 / 模仿条件 / 匹配度评分："
    }
  },
  {
    id: "lesson-4",
    order: "04",
    title: "用户运营业务增长",
    subtitle: "把 AI 放进真实业务流程",
    source: "3期_第4讲_用户运营业务增长.pdf",
    sourceHref: "../raw:原始资料层/ai学习课件/3期_第4讲_用户运营业务增长.pdf",
    pages: 17,
    feynmanGoal: "能讲清楚：AI 改造业务不是炫工具，而是从痛点流程里拆出可验证的小环节。",
    oneSentence: "用户运营增长要从用户洞察、方案策划、销售转化、私域、物料、数据和复盘里找可自动化的环节。",
    analogy: "像改造一条流水线：先看哪里堵、哪里重复、哪里容易错，再换一个小零件验证，而不是一上来重建工厂。",
    concepts: [
      "用户洞察",
      "方案策划",
      "销售转化",
      "私域运营",
      "数据分析",
      "复盘汇报",
      "工作流六步法",
      "UGC 自动回收",
      "小步验证",
      "MVP"
    ],
    learn: [
      {
        label: "业务七环节",
        text: "用户洞察、方案策划、销售转化、私域运营、海报物料、数据分析、复盘汇报，都可以找 AI 增效点。"
      },
      {
        label: "原提示词是起点",
        text: "不会写复杂提示词时，先用原提示词向 AI 说明你要做什么 Agent，让 AI 帮你一起定义问题。"
      },
      {
        label: "工作流六步",
        text: "提出需求、大胆假设、提出构想、小步验证、快速迭代、MVP 验证。"
      },
      {
        label: "UGC 自动回收",
        text: "案例把输入端和处理端分开，先判断好评截图或发帖内容是否合格，再做存储和通知。"
      }
    ],
    workflow: [
      "描述当前人工流程和具体痛点",
      "拆成输入端、处理端、输出端",
      "先选一个判断任务做小步验证",
      "定义合格标准，比如字数、关键词、图片要求",
      "跑通 MVP，再扩展到自动采集、存储、推送"
    ],
    easyMistakes: [
      "把拓词、找对标、抓内容、分析都塞进一个提示词",
      "只做漂亮网页报告，却不验证链接和数据真实性",
      "没有用 Markdown 结构化复杂提示词",
      "一上来做大系统，不先验证一个小判断"
    ],
    explainPrompts: [
      "用流水线改造的比喻解释工作流六步法。",
      "给运营新人讲清楚：为什么 UGC 自动化要分输入端和处理端。",
      "用一句话解释 MVP 验证为什么比一次性做完整系统更靠谱。"
    ],
    flashcards: [
      {
        front: "工作流六步法是什么？",
        back: "提出需求、大胆假设、提出构想、小步验证、快速迭代、MVP 验证。"
      },
      {
        front: "用户运营中哪些环节适合 AI 增效？",
        back: "洞察、策划、转化、私域、物料、数据、复盘等重复且有标准的环节。"
      },
      {
        front: "为什么提示词要用 Markdown？",
        back: "结构清晰，复杂任务的背景、规则、流程和输出要求更容易被模型遵循。"
      }
    ],
    quiz: [
      {
        q: "UGC 自动回收案例的第一步更应该是什么？",
        options: ["直接做完整系统", "梳理人工流程和痛点", "先设计海报", "先换模型"],
        answer: 1,
        explain: "业务改造先从真实流程和痛点开始。"
      },
      {
        q: "工作流六步法中最能降低试错成本的是？",
        options: ["小步验证", "一次性上线", "多写形容词", "隐藏标准"],
        answer: 0,
        explain: "小步验证能先证明一个关键环节可行，再继续扩展。"
      },
      {
        q: "复杂提示词为什么建议用 Markdown？",
        options: ["显得更长", "让结构、层级和规则更清晰", "替代业务判断", "保证永不出错"],
        answer: 1,
        explain: "Markdown 的层级能帮助模型理解复杂规则。"
      }
    ],
    mission: {
      title: "改造一个你手上的运营流程",
      steps: [
        "选一个重复、耗时、标准明确的运营任务",
        "写出现在人工怎么做",
        "标记输入、处理、输出三个部分",
        "挑一个最小判断点做 MVP"
      ],
      template: "当前流程：\n痛点：\n输入端：\n处理端：\n输出端：\n第一个 MVP 判断任务：\n合格标准："
    }
  },
  {
    id: "lesson-5",
    order: "05",
    title: "AI 军团和数字员工",
    subtitle: "从单点工具到脚本生产团队",
    source: "3期_第5讲_AI军团和数字员工.pdf",
    sourceHref: "../raw:原始资料层/ai学习课件/3期_第5讲_AI军团和数字员工.pdf",
    pages: 15,
    feynmanGoal: "能讲清楚：数字员工不是一个超级提示词，而是一组分工明确、能接力完成工作的智能体。",
    oneSentence: "AI 军团的价值在于把流程拆成多个可控节点，让不同智能体像团队一样协作。",
    analogy: "像组建内容小组：有人找素材，有人拆爆款，有人提观点，有人写脚本，有人复盘。不要让一个人从采购干到财务。",
    concepts: [
      "工作流",
      "数字员工",
      "AI 军团",
      "流程拆解",
      "专用智能体",
      "爆款脚本生产团队",
      "框架库",
      "选题库",
      "多维表",
      "系统意识"
    ],
    learn: [
      {
        label: "工作流不是工具列表",
        text: "工作流是任务之间的接力关系。工具只是节点，真正重要的是输入、处理、输出能不能连起来。"
      },
      {
        label: "数字员工设计心法",
        text: "先捋流程，再明确任务，识别可改造环节，针对环节做专用智能体，最后形成完整工作流。"
      },
      {
        label: "爆款脚本团队",
        text: "把逐字稿提取、爆款拆解、风格配置、对标选题、脚本生成拆成多张表和多个字段 AI。"
      },
      {
        label: "系统意识",
        text: "课程重点不是某个字段，而是从单点提示词升级到系统化生产。"
      }
    ],
    workflow: [
      "画出你现在人工完成任务的完整链路",
      "标出重复、标准明确、可被 AI 处理的节点",
      "给每个节点设计一个专用智能体或字段 AI",
      "用表格承接输入和中间结果",
      "把节点串成稳定的生产团队"
    ],
    easyMistakes: [
      "一个智能体干所有事，导致输出不可控",
      "只追求工具炫酷，没有定义输入和输出",
      "没有中间表沉淀结构化资产",
      "只做一次脚本，不建设框架库和选题库"
    ],
    explainPrompts: [
      "用内容小组分工解释 AI 军团和单个智能体的区别。",
      "给老板解释为什么多维表不是表格，而是数字员工的工作台。",
      "用一个实际任务说明如何从流程中拆出专用智能体。"
    ],
    flashcards: [
      {
        front: "数字员工设计的五步是什么？",
        back: "捋流程、明确任务、识别可改造环节、针对环节做专用智能体、形成完整工作流。"
      },
      {
        front: "为什么不要用一个智能体干全部任务？",
        back: "步骤太多会让结果不可控，拆成节点更容易评估、修正和复用。"
      },
      {
        front: "脚本生产团队的资产有哪些？",
        back: "逐字稿、风格配置、框架库、选题库、生成规则和复盘数据。"
      }
    ],
    quiz: [
      {
        q: "AI 军团和普通提示词最大的区别是？",
        options: ["名字更酷", "多个节点分工协作，能形成工作流", "一定要花更多钱", "不需要人判断"],
        answer: 1,
        explain: "AI 军团强调分工、接力和系统化生产。"
      },
      {
        q: "爆款脚本生产团队中，多维表的作用更接近什么？",
        options: ["临时备忘录", "流程工作台和结构化资产库", "图片素材库", "只给老板看的报表"],
        answer: 1,
        explain: "表格承接输入、中间结果和输出，是节点协作的工作台。"
      },
      {
        q: "课程说“胶水工”的痛点，指的是什么？",
        options: ["人还在重复搬运、复制、粘贴和衔接流程", "胶水质量不好", "文案太短", "账号粉丝太少"],
        answer: 0,
        explain: "数字员工要解决的是人反复做流程衔接和搬运的问题。"
      }
    ],
    mission: {
      title: "设计一个三人 AI 小队",
      steps: [
        "选一个你常做的任务",
        "拆成至少 3 个连续节点",
        "给每个节点命名一个数字员工",
        "写清每个员工的输入、处理、输出"
      ],
      template: "任务：\n节点 1 员工：输入 / 处理 / 输出\n节点 2 员工：输入 / 处理 / 输出\n节点 3 员工：输入 / 处理 / 输出\n最终交付物："
    }
  },
  {
    id: "lesson-6",
    order: "06",
    title: "人生增长系统",
    subtitle: "从点到线到面，把 AI 变成个人增长系统",
    source: "3期_第6讲_人生增长系统.pdf",
    sourceHref: "../raw:原始资料层/ai学习课件/3期_第6讲_人生增长系统.pdf",
    pages: 19,
    feynmanGoal: "能讲清楚：AI 学习最终不是学工具，而是重建自己的行动、反馈和迭代系统。",
    oneSentence: "AI 时代的核心竞争力，是用训练 AI 的方式训练自己，用持续行动和反馈把能力系统化。",
    analogy: "像训练一个模型：先有预训练打底，再用强化训练改变奖励机制，把失败当数据，持续微调自己。",
    concepts: [
      "认知破误",
      "熵增定律",
      "主体性",
      "行动缺失",
      "预训练",
      "强化训练",
      "失败数据化",
      "高速迭代",
      "微调",
      "OPC"
    ],
    learn: [
      {
        label: "从焦虑到系统",
        text: "很多人学 AI 更焦虑，不是因为工具少，而是缺少主体性、行动和反馈闭环。"
      },
      {
        label: "四层底层原因",
        text: "熵增让人自然滑向混乱，过时脚本限制行动，被动陷阱削弱主体性，行动缺失拉开差距。"
      },
      {
        label: "像训练 AI 一样训练自己",
        text: "预训练重构默认系统，强化训练重塑奖励机制，失败变成数据，高速迭代形成新能力。"
      },
      {
        label: "从岗位到角色",
        text: "不再只用岗位定义自己，而是围绕业务闭环、AI 深度嵌入和现金流能力重新定义角色。"
      }
    ],
    workflow: [
      "写下你当前最想提升的一个能力",
      "定义默认操作系统里有哪些旧脚本",
      "设计一个可重复的小行动和奖励机制",
      "把每次失败记录成可分析数据",
      "每周微调一次流程，形成个人增长闭环"
    ],
    easyMistakes: [
      "只收藏资料，不行动",
      "把失败当否定，而不是反馈数据",
      "只追岗位技能，不搭完整业务闭环",
      "把 AI 当外部工具，而不是嵌入全流程"
    ],
    explainPrompts: [
      "用训练模型的比喻解释个人成长为什么需要预训练、强化训练和微调。",
      "向朋友解释：为什么 AI 时代更需要主体性，而不是更被动。",
      "用一句话讲清楚失败为什么可以被看成数据。"
    ],
    flashcards: [
      {
        front: "AI 时代个人竞争力的核心是什么？",
        back: "持续行动、反馈迭代、AI 嵌入流程和完整业务闭环能力。"
      },
      {
        front: "把失败数据化是什么意思？",
        back: "不把失败当人格否定，而是记录条件、行为、结果和下一次调整。"
      },
      {
        front: "从岗位到角色意味着什么？",
        back: "不只按职位做事，而是围绕价值创造、系统协作和业务闭环定义自己。"
      }
    ],
    quiz: [
      {
        q: "课程里“像训练 AI 一样训练自己”首先对应什么？",
        options: ["预训练，重构默认操作系统", "只买工具", "等待灵感", "减少反馈"],
        answer: 0,
        explain: "预训练对应重构底层认知、习惯和默认反应。"
      },
      {
        q: "为什么很多人学 AI 反而更焦虑？",
        options: ["工具太少", "缺少主体性、行动和反馈闭环", "模型不会说中文", "课程太短"],
        answer: 1,
        explain: "课程强调问题不只在工具，而在人的行动系统。"
      },
      {
        q: "失败在增长系统里应该被看成什么？",
        options: ["停止信号", "数据和下一轮迭代素材", "证明自己不适合", "可以忽略的噪声"],
        answer: 1,
        explain: "失败提供反馈，是微调自己的输入。"
      }
    ],
    mission: {
      title: "搭一个 7 天个人微调循环",
      steps: [
        "选一个要训练的能力",
        "每天做一个 20 分钟最小行动",
        "记录输入、行为、结果和卡点",
        "第 7 天做一次微调复盘"
      ],
      template: "我要训练的能力：\n每日最小行动：\n奖励机制：\n失败记录格式：\n第 7 天微调结论："
    }
  }
];

window.FEYNMAN_STEPS = [
  {
    id: "learn",
    title: "抓核心",
    description: "先用一句话说出这一讲到底解决什么问题。"
  },
  {
    id: "teach",
    title: "讲白话",
    description: "不用术语，像教朋友一样解释。"
  },
  {
    id: "test",
    title: "做自测",
    description: "用题目暴露自己理解不稳的地方。"
  },
  {
    id: "gap",
    title: "补漏洞",
    description: "记录卡点，把模糊概念改成例子。"
  },
  {
    id: "apply",
    title: "做迁移",
    description: "把知识放进自己的真实任务。"
  }
];

window.COURSE_VERSION = "v2";

const V2_ENRICHMENTS = {
  "lesson-1": {
    subtitle: "AI 基础概念、提示词分层与协作底层",
    feynmanGoal: "能讲清 AI、LLM、Agent、AIGC、MCP、API、Vibe Coding 的关系，并能解释为什么提示词、上下文、知识库会决定输出质量。",
    oneSentence: "AI 是全集，大模型是大脑，智能体是行为形态；提示词、上下文、知识库和工具接口共同决定 AI 能不能把事做成。",
    concepts: [
      "AI",
      "LLM",
      "AIGC",
      "Agent",
      "MCP",
      "API",
      "Vibe Coding",
      "概率预测",
      "涌现性",
      "多模态",
      "元提示词",
      "系统提示词",
      "用户提示词"
    ],
    learn: [
      {
        label: "AI / LLM / Agent",
        text: "AI 是总范畴；LLM 是通过语言建模形成认知能力的大脑；Agent 是把大模型接上记忆、工具、目标规划和环境交互后的行为形态。"
      },
      {
        label: "大模型的概率本质",
        text: "LLM 并不是像人一样理解世界，它的核心目标是在给定上下文中最大化下一个词出现的概率。所谓思考，是大量统计模式在 Transformer 框架中涌现出来的副产物。"
      },
      {
        label: "MCP 与 API",
        text: "API 是软件之间交换数据和功能的通道；MCP 可以理解为 AI 应用连接外部工具和数据源的标准 USB-C 接口，让模型更安全统一地调用外部能力。"
      },
      {
        label: "Vibe Coding",
        text: "Vibe Coding 是先说清想法、目标和约束，再让 AI 写代码实现的编程方式。它不是不思考，而是把人从写语法转向定义问题和验收结果。"
      }
    ],
    frameworks: [
      {
        title: "AI 关系图",
        items: [
          "AI：智能体与智能系统的全集叫法",
          "LLM：AI 的一种实现形式，是语言建模形成的“大脑”",
          "Agent：LLM + 记忆系统 + 工具使用 + 目标规划 + 环境交互",
          "AIGC：AI 生成的文字、图片、视频、音频等内容"
        ]
      },
      {
        title: "提示词纵向分类",
        items: [
          "元提示词：让 AI 帮你生成提示词的提示词",
          "系统提示词：定义身份、专业方向、回答风格、工作原则、边界限制和总工作框架",
          "用户提示词：在系统角色之下，每一轮具体下达的任务"
        ]
      },
      {
        title: "训练方式类比人的学习",
        items: [
          "基座模型像天生底子",
          "书中学像预训练",
          "高人聊像后训练",
          "事上练像强化训练"
        ]
      }
    ],
    formulas: [
      {
        name: "Agent",
        value: "Agent = LLM + 记忆系统 + 工具使用 + 目标规划 + 环境交互"
      },
      {
        name: "大模型目标函数",
        value: "在定义了上下文的框架下，最大化下一个词出现的概率"
      },
      {
        name: "提示词分层",
        value: "元提示词生成方法，系统提示词建立总框架，用户提示词执行单次任务"
      }
    ],
    standards: [
      "能区分 AI、LLM、Agent、AIGC、API、MCP，而不是混用概念",
      "能说明为什么 AI 输出依赖上下文，而不是“凭空理解你”",
      "能把系统提示词和用户提示词分开写",
      "能用一个真实任务写出元提示词，要求 AI 帮你反向生成系统提示词"
    ],
    templates: [
      {
        title: "元提示词起手式",
        body: "我不会准确提问。请你先作为问题定义专家，通过追问帮我厘清目标、背景、约束、输出格式、评估标准和风险点，然后再帮我生成适合这个任务的系统提示词。"
      },
      {
        title: "系统提示词骨架",
        body: "你是谁 / 你解决什么问题 / 你的工作原则 / 输入信息有哪些 / 输出格式是什么 / 判断好坏的标准是什么 / 哪些事情不能做。"
      }
    ],
    explainPrompts: [
      "用 USB-C 接口的比喻解释 MCP 和 API 的区别。",
      "向一个没学过 AI 的朋友解释：为什么大模型不是在真正理解语言，而是在做高阶概率预测。",
      "用“天生底子、读书、高人聊天、事上练”的类比讲清 AI 三种训练方式。"
    ],
    quiz: [
      {
        q: "下面哪一个表达最接近 Agent 的课程定义？",
        options: ["会聊天的网页", "LLM + 记忆系统 + 工具使用 + 目标规划 + 环境交互", "单纯的图片生成器", "只负责保存文件的工具"],
        answer: 1,
        explain: "Agent 的关键是把大模型接入记忆、工具、目标和环境，形成可执行行为。"
      },
      {
        q: "MCP 更适合被理解成什么？",
        options: ["一篇提示词模板", "AI 应用连接外部工具和数据源的标准接口", "一种图片格式", "一个短视频平台"],
        answer: 1,
        explain: "MCP 是模型上下文协议，可类比 AI 工具连接的标准 USB-C 接口。"
      }
    ],
    flashcards: [
      {
        front: "LLM 的核心目标函数是什么？",
        back: "在给定上下文中，最大化下一个词出现的概率。"
      },
      {
        front: "元提示词、系统提示词、用户提示词如何分工？",
        back: "元提示词帮你生成方法；系统提示词定义长期角色和工作框架；用户提示词负责每次具体任务。"
      }
    ],
    mission: {
      title: "画出你的 AI 协作底层图",
      steps: [
        "选一个真实任务",
        "写出它需要哪个模型、哪些上下文、哪些知识库、哪些工具",
        "把元提示词、系统提示词、用户提示词分开写",
        "说明这个任务是否需要 Agent，而不是普通聊天"
      ],
      template: "任务：\n模型选择：\n上下文：\n知识库：\n工具/API/MCP：\n元提示词：\n系统提示词：\n用户提示词：\n是否需要 Agent："
    }
  },
  "lesson-2": {
    subtitle: "AI 写作、语料库、工程思维与质检",
    feynmanGoal: "能讲清为什么 AI 写作需要高质量一致语料、工程化拆解和可验证标准，而不是凭感觉让 AI 直接原创。",
    oneSentence: "AI 写作不是让模型凭空创造，而是用高质量一致语料做少样本学习，再用工程思维拆解、组装、质检和迭代。",
    concepts: [
      "少样本学习",
      "高质量语料",
      "语料一致性",
      "工程思维",
      "结构化写作",
      "模块化组装",
      "文案要素拆解",
      "数据质检",
      "专业反馈"
    ],
    learn: [
      {
        label: "语料决定上限",
        text: "AI 的本质是概率机器，不会凭空创造，只会在已有模式上模仿和组合。想让它写出好内容，必须喂给它好的标准样本。"
      },
      {
        label: "一致性比数量重要",
        text: "同样是卖货主播，同时喂李佳琦和罗永浩的风格，很容易得到四不像。质量、风格、输出类型要高度一致。"
      },
      {
        label: "工程思维",
        text: "工程思维以明确目标为起点，以现实约束为边界，以可验证结果为终点，把抽象需求转成具体、可用、稳定的产品方案。"
      },
      {
        label: "先反推再组装",
        text: "先让 AI 像工程师一样拆解对标爆款，再像施工队一样重新组合内容。指令颗粒度越细，概率计算越准。"
      }
    ],
    frameworks: [
      {
        title: "用不好 AI 写作的五个原因",
        items: [
          "模型能力不匹配，通用模型和推理模型选错",
          "没有高质量语料和案例，缺少低粉高互动爆款",
          "语料没有一致性，导致风格混乱",
          "没有工程思维，任务没有拆成模块",
          "不知道什么叫好，无法给出专业反馈和质检标准"
        ]
      },
      {
        title: "结构化写作本质",
        items: [
          "以读者理解效率为核心",
          "预设逻辑框架、层级关系和信息优先级",
          "先梳理思维结构，再组织文字内容",
          "把零散观点变成有序、易懂、有说服力的表达"
        ]
      }
    ],
    formulas: [
      {
        name: "AI 写作质量",
        value: "高质量一致语料 × 精细拆解 × 明确约束 × 负反馈迭代"
      },
      {
        name: "工程化仿写",
        value: "对标原文案 + 文风拆解报告 + 新主题 + 质检标准 = 可控仿写输出"
      }
    ],
    standards: [
      "语料样本必须来自同一输出类型、同一人群、同一商业目的",
      "拆解报告必须包含结构、情绪、心理模型、句式、节奏、转化动作",
      "生成结果必须能对照原样本评估，而不是只凭“差点意思”",
      "反馈必须具体到哪一段、哪一种句式、哪一个情绪强度"
    ],
    templates: [
      {
        title: "文案拆解 Agent 输入",
        body: "请拆解这篇对标文案：目标用户、使用场景、开头钩子、核心冲突、心理模型、情绪递进、句式节奏、转化动作、可复用模板、禁止模仿点。"
      },
      {
        title: "文案仿写智能体输入",
        body: "输入：对标原文案、文风拆解报告、我的新主题、目标用户、产品/服务、字数范围、平台场景。输出：仿写稿、结构对照表、质检评分和修改建议。"
      }
    ],
    explainPrompts: [
      "用“李佳琦和罗永浩不能混喂”的例子解释语料一致性。",
      "讲清楚为什么“差点意思”不是有效反馈，专业反馈应该怎么说。",
      "用工程施工的比喻解释“先拆解，再模块化组装”。"
    ],
    quiz: [
      {
        q: "为什么把风格差异很大的爆款文案一起喂给 AI 容易翻车？",
        options: ["样本太少一定不行", "语料输出类型和风格不一致，模型会组合成四不像", "AI 不会读取中文", "所有爆款都不能模仿"],
        answer: 1,
        explain: "课程强调语料的一致性。质量、风格和输出类型不一致，会让模型的概率分布混乱。"
      },
      {
        q: "工程思维写作的终点应该是什么？",
        options: ["写得像文学作品", "可验证、可复用、可稳定产出的结果", "越长越好", "多加形容词"],
        answer: 1,
        explain: "工程思维以可验证结果为终点。"
      }
    ],
    flashcards: [
      {
        front: "AI 写作为什么需要高质量语料？",
        back: "AI 依赖概率模仿和组合，输入样本质量决定输出上限。"
      },
      {
        front: "什么叫语料一致性？",
        back: "样本在输出类型、目标人群、内容风格和商业目的上高度一致。"
      }
    ],
    mission: {
      title: "搭一个一致语料小样本库",
      steps: [
        "找 3 条同一类型的低粉高互动内容",
        "确认它们目标用户和商业目标一致",
        "分别拆出结构、情绪、心理模型和转化动作",
        "用同一新主题做一次仿写和质检"
      ],
      template: "样本 1：\n样本 2：\n样本 3：\n一致性判断：\n共同结构：\n共同心理模型：\n新主题：\n仿写质检："
    }
  },
  "lesson-3": {
    subtitle: "内容本质、低粉爆款与像素级模仿",
    feynmanGoal: "能讲清内容为什么是主观价值反应，为什么爆款等于信息密度乘以适配翻译方式，以及如何按四个标准找对标。",
    oneSentence: "内容不是信息本身，而是能让特定人群停留、点赞、转发、付款的价值反应；AI 是把信息翻译成用户能感知的表达方式。",
    concepts: [
      "信息传递",
      "主观价值",
      "基本欲望反应",
      "精准降维",
      "翻译官",
      "信息密度",
      "适配翻译方式",
      "低粉高互动",
      "商业价值",
      "跨赛道借鉴"
    ],
    learn: [
      {
        label: "内容是价值反应",
        text: "文字、图片、视频、直播都是信息载体。信息本身不值钱，接收者基于感知能力和背景知识产生反应后，信息才有价值。"
      },
      {
        label: "内容运营是翻译",
        text: "运营不是硬碰观众认知，而是把同一信息翻译成目标人群能理解、愿意停留、愿意行动的形式。AI 不是写手，是翻译官。"
      },
      {
        label: "爆款公式",
        text: "爆款 = 信息密度 × 适配的翻译方式。信息要足够有价值，也要被目标用户用熟悉的语言和场景接住。"
      },
      {
        label: "低粉爆款指标",
        text: "优先看粉丝数小于 1 万，甚至小于 1000，但单篇点赞数超过粉丝数 3 倍以上的内容，因为它更可能靠信息本身爆。"
      }
    ],
    frameworks: [
      {
        title: "内容运营三层",
        items: [
          "让人看见：内容即流量，承载个人 IP、短视频、图文矩阵、直播、公众号",
          "让人信任：内容即转化，承载人设、销售话术、产品介绍、社群话术",
          "让人付费：内容即产品，承载课程、咨询、培训、资料和服务"
        ]
      },
      {
        title: "找对标四标准",
        items: [
          "低粉爆款：粉丝少但互动远超账号体量",
          "看变现：主页、置顶、评论区、橱窗、私域引流和广告植入",
          "看模仿条件：露脸、场景、设备、剧情、混剪成本",
          "看匹配程度：人群、赛道、产品和成交方式是否适合自己"
        ]
      }
    ],
    formulas: [
      {
        name: "爆款",
        value: "爆款 = 信息密度 × 适配的翻译方式"
      },
      {
        name: "低粉爆款初筛",
        value: "粉丝数 < 1w，优先 < 1000；单篇点赞数 > 粉丝数 × 3"
      },
      {
        name: "内容价值",
        value: "信息 × 接收者背景知识 × 欲望反应 × 行动成本"
      }
    ],
    standards: [
      "不要只看头部大号，头部流量可能来自 IP 积累",
      "必须看对方怎么赚钱，而不是只看播放和点赞",
      "不同赛道可以借打法，但要验证人群画像是否相似",
      "产品价格和成交方式决定前端流量获取方式，不能盲目照抄"
    ],
    templates: [
      {
        title: "对标账号审计表",
        body: "账号名 / 粉丝数 / 单篇互动 / 变现方式 / 露脸成本 / 场景成本 / 内容形式 / 人群匹配 / 赛道匹配 / 产品匹配 / 可模仿动作 / 不可模仿动作。"
      },
      {
        title: "跨赛道借鉴判断",
        body: "这个账号的人群是否和我相似？它解决的欲望是什么？表达结构能否迁移？它的成交方式是否适配我的产品价格？"
      }
    ],
    explainPrompts: [
      "用李佳琦直播间和 LOL 比赛的例子解释为什么内容价值是主观反应。",
      "向朋友解释：为什么 AI 不是写手，而是内容翻译官。",
      "用 9.9 虚拟资料和高客单咨询产品解释为什么不能照抄成交方式。"
    ],
    quiz: [
      {
        q: "为什么课程说“信息本身不值钱”？",
        options: ["所有信息都没用", "只有接收者产生反应和价值判断后，信息才有运营价值", "短视频不能传递信息", "AI 不能处理信息"],
        answer: 1,
        explain: "价值来自接收者的感知、背景知识和行动反应。"
      },
      {
        q: "低粉爆款的初筛指标更接近哪一项？",
        options: ["粉丝越多越好", "粉丝 < 1w，单篇点赞数 > 粉丝数 3 倍", "只看评论区吵不吵", "只看视频时长"],
        answer: 1,
        explain: "这个指标帮助判断内容是否靠信息本身获得传播。"
      }
    ],
    flashcards: [
      {
        front: "爆款公式是什么？",
        back: "爆款 = 信息密度 × 适配的翻译方式。"
      },
      {
        front: "内容运营到底在运营什么？",
        back: "运营目标人群对信息的感知、信任、欲望和行动反应。"
      }
    ],
    mission: {
      title: "做一次低粉爆款审计",
      steps: [
        "找 5 条低粉高互动内容",
        "按低粉、变现、模仿条件、匹配程度打分",
        "标出它的目标欲望和翻译方式",
        "选 1 条改写成你的账号选题"
      ],
      template: "候选内容：\n粉丝数：\n互动数：\n变现方式：\n模仿条件：\n人群/赛道/产品匹配：\n信息密度：\n翻译方式：\n我的改写选题："
    }
  },
  "lesson-4": {
    subtitle: "模型、提示词、上下文、知识库四大要素",
    feynmanGoal: "能诊断一个 AI 任务失败到底是模型错、提示词错、上下文错，还是知识库缺失。",
    oneSentence: "用好 AI 的核心不是单个神奇提示词，而是模型、提示词、上下文、知识库四个要素共同闭环。",
    concepts: [
      "问题定义",
      "模型选择",
      "通用模型",
      "推理模型",
      "上下文余额",
      "短时记忆",
      "专属记忆",
      "知识库",
      "不同任务不同对话框",
      "开卷考试"
    ],
    learn: [
      {
        label: "问题定义决定输出",
        text: "你的输入变量 X 决定 AI 的生成结果。像理发一样，“帮我修一下”和“上边剪 2-3 厘米、两边打薄、正装场景多”会得到完全不同的结果。"
      },
      {
        label: "模型差异巨大",
        text: "同样问题问豆包、DeepSeek、Gemini，答案差异会很大。通用模型有知识广度，推理模型更强调逻辑分析，两者趋势是融合。"
      },
      {
        label: "上下文是短时记忆",
        text: "上下文是当前对话框里的临时记忆，上下文越完整，AI 越容易理解任务并保持一致。"
      },
      {
        label: "知识库是专属记忆",
        text: "知识库是提前积累、可被调用、长期更新的资料库，决定 AI 是否真正懂你的专属场景。"
      }
    ],
    frameworks: [
      {
        title: "用好 AI 四大要素",
        items: [
          "模型：选对适合任务的模型和工具组合",
          "提示词：精准定义问题，持续迭代优化",
          "上下文：让 AI 理解当前任务的来龙去脉",
          "知识库：让 AI 掌握你的长期资料、业务场景和风格标准"
        ]
      },
      {
        title: "上下文 vs 知识库",
        items: [
          "上下文解决：当前对话里刚刚说了什么",
          "知识库解决：AI 额外掌握哪些和你有关的资料",
          "上下文决定 AI 是否理解这次任务",
          "知识库决定 AI 是否懂你的专属场景"
        ]
      }
    ],
    formulas: [
      {
        name: "好答案",
        value: "好答案不是问出来的，是聊出来的"
      },
      {
        name: "AI 任务质量",
        value: "输出质量 = 问题定义 × 模型选择 × 上下文完整度 × 知识库质量 × 迭代反馈"
      }
    ],
    standards: [
      "写小红书文案和写公众号长文，应该开不同对话框",
      "当前任务需要的背景、对象、限制和参考资料要一次性补齐",
      "闭卷考试容易错，开卷考试才靠谱：重要任务要接知识库",
      "不能只说“写得不好”，要指出目标和结果之间的差距"
    ],
    tools: [
      {
        scene: "写文案",
        tool: "Gemini",
        note: "适合文案生成、风格模仿和多版本输出"
      },
      {
        scene: "中长文/小说",
        tool: "Kimi",
        note: "适合长文本阅读和连续写作"
      },
      {
        scene: "免费作图",
        tool: "豆包 / 即梦",
        note: "适合快速做图和素材生成"
      },
      {
        scene: "论文和分析报告",
        tool: "GLM / 智谱清言",
        note: "适合分析、报告和结构化资料处理"
      },
      {
        scene: "PPT",
        tool: "Gemini",
        note: "适合大纲、页面文案和视觉方向生成"
      },
      {
        scene: "知识库",
        tool: "ima",
        note: "适合沉淀长期资料和任务上下文"
      },
      {
        scene: "提示词写法",
        tool: "Gemini 3 Pro / ChatGPT 5.5 Plus / Qwen3 Max",
        note: "适合生成、审查、迭代复杂提示词"
      }
    ],
    templates: [
      {
        title: "AI 失败诊断清单",
        body: "这次失败是问题没定义清楚？模型不适合？上下文缺失？知识库没接？语料不一致？反馈不具体？每次只改一个变量重新测试。"
      }
    ],
    explainPrompts: [
      "用理发的例子解释为什么问题定义决定 AI 输出。",
      "把上下文和知识库分别比作短时记忆和专属资料室，讲给新人听。",
      "解释为什么不同需求要开不同对话框。"
    ],
    quiz: [
      {
        q: "上下文和知识库的区别是什么？",
        options: ["完全一样", "上下文是当前对话短时记忆，知识库是长期专属资料", "知识库只用于画图", "上下文越少越好"],
        answer: 1,
        explain: "上下文解决当前任务理解，知识库解决长期专属场景。"
      },
      {
        q: "同样任务在不同模型上结果差异很大，第一步应该怎么做？",
        options: ["认为 AI 都不能用", "用同一标准样本横向测试模型", "把任务删掉", "只换字体"],
        answer: 1,
        explain: "课程强调模型差异巨大，要用样本测试，而不是凭感觉。"
      }
    ],
    flashcards: [
      {
        front: "用好 AI 的四大要素是什么？",
        back: "模型、提示词、上下文、知识库。"
      },
      {
        front: "为什么知识库像开卷考试？",
        back: "它让 AI 调用长期资料和专属场景，减少闭卷瞎猜。"
      }
    ],
    mission: {
      title: "诊断一次 AI 输出失败",
      steps: [
        "找一条你觉得 AI 输出差的结果",
        "判断问题来自模型、提示词、上下文还是知识库",
        "只改一个变量重新测试",
        "记录改动前后的差异"
      ],
      template: "失败任务：\n原提示词：\n使用模型：\n上下文：\n知识库：\n失败原因判断：\n只改一个变量：\n新结果差异："
    }
  },
  "lesson-5": {
    subtitle: "智能体军团、工作流与数字员工",
    feynmanGoal: "能从真实业务流程里拆出 Agent、工具、表格和知识库的分工，设计一个可跑起来的数字员工小队。",
    oneSentence: "智能体军团不是把所有需求塞给一个 AI，而是把流程拆成多个节点，让专用 Agent 接力完成。",
    concepts: [
      "Agent 狭义形态",
      "扣子空间",
      "Manus",
      "OpenClaw",
      "目标规划",
      "工具使用",
      "环境交互",
      "流程节点",
      "输入处理输出",
      "数字员工小队"
    ],
    learn: [
      {
        label: "广义与狭义 Agent",
        text: "广义 Agent 可以是智能机器人、车机系统、天猫精灵；狭义 Agent 更像扣子空间、Manus、OpenClaw 这类能围绕任务调用工具并执行流程的系统。"
      },
      {
        label: "单体智能体的边界",
        text: "一个智能体不该同时完成搜索、拆解、生成、质检、发布和复盘。任务越复杂，越要拆成多个节点。"
      },
      {
        label: "军团搭建逻辑",
        text: "先把人现在怎么干画出来，再把重复、标准明确、可由工具完成的环节改造成数字员工。"
      },
      {
        label: "知识库和表格是工作台",
        text: "知识库提供长期资料，多维表承接输入、中间结果和输出。Agent 只是执行节点，资产要沉淀在系统里。"
      }
    ],
    frameworks: [
      {
        title: "智能体军团搭建法",
        items: [
          "先定义业务终点：要产生内容、线索、订单还是复盘结论",
          "画出人工流程：每一步输入、动作、输出是什么",
          "拆出数字员工：搜索员、拆解员、仿写员、质检员、复盘员",
          "设计交接资产：链接、逐字稿、拆解报告、风格表、选题库、脚本稿",
          "用小闭环验证，再扩展为完整军团"
        ]
      }
    ],
    formulas: [
      {
        name: "数字员工",
        value: "清晰任务 + 稳定输入 + 专用提示词 + 可调用工具 + 可检查输出"
      },
      {
        name: "军团工作流",
        value: "找对标 → 提取逐字稿 → 拆解报告 → 提炼主题观点 → 仿写脚本 → 质检复盘"
      }
    ],
    standards: [
      "每个 Agent 只负责一个相对稳定的任务",
      "每个节点必须有输入、处理、输出和验收标准",
      "中间结果必须能沉淀，不要只留在聊天框",
      "先做 MVP，不要第一版就追求全自动"
    ],
    templates: [
      {
        title: "数字员工说明书",
        body: "员工名称：\n负责节点：\n输入材料：\n调用工具：\n处理步骤：\n输出格式：\n合格标准：\n失败时如何反馈："
      },
      {
        title: "脚本生产团队角色",
        body: "对标搜索员 / 逐字稿提取员 / 爆款拆解员 / 观点提炼员 / 脚本仿写员 / 质检复盘员。每个角色只做自己的节点。"
      }
    ],
    explainPrompts: [
      "解释为什么数字员工小队比一个超级智能体更稳定。",
      "用一家内容公司的岗位分工，讲清 Agent 军团如何接力。",
      "向同事解释为什么中间结果要放进表格和知识库。"
    ],
    quiz: [
      {
        q: "一个数字员工节点必须说清楚什么？",
        options: ["只要名字酷", "输入、处理、输出和验收标准", "只要模型最贵", "只要能聊天"],
        answer: 1,
        explain: "节点清晰，工作流才可控。"
      },
      {
        q: "为什么不要把所有任务塞进一个智能体？",
        options: ["会显得不高级", "任务过多会导致结果不可控、难质检、难复用", "智能体不能写字", "多开页面更好看"],
        answer: 1,
        explain: "复杂任务要拆成可检查节点。"
      }
    ],
    flashcards: [
      {
        front: "Agent 的狭义例子有哪些？",
        back: "扣子空间、Manus、OpenClaw 等能围绕任务调用工具并执行流程的系统。"
      },
      {
        front: "数字员工节点的四件事是什么？",
        back: "输入、处理、输出、验收标准。"
      }
    ],
    mission: {
      title: "搭一支内容生产 AI 军团",
      steps: [
        "选一个内容生产目标",
        "拆出至少 5 个节点",
        "给每个节点写数字员工说明书",
        "定义每个节点沉淀到哪里"
      ],
      template: "业务终点：\n节点 1：输入/处理/输出/验收/沉淀位置\n节点 2：输入/处理/输出/验收/沉淀位置\n节点 3：输入/处理/输出/验收/沉淀位置\n节点 4：输入/处理/输出/验收/沉淀位置\n节点 5：输入/处理/输出/验收/沉淀位置"
    }
  },
  "lesson-6": {
    subtitle: "用训练 AI 的方式训练自己",
    feynmanGoal: "能把 AI 的预训练、微调、强化训练迁移到个人成长，设计自己的学习和行动闭环。",
    oneSentence: "人的成长也可以像训练 AI：先建立底层知识，再用反馈修正，再在真实工作里强化出稳定动作。",
    concepts: [
      "基座模式",
      "书中学",
      "高人聊",
      "事上练",
      "后训练",
      "强化训练",
      "奖励机制",
      "行动闭环",
      "失败样本",
      "自我微调"
    ],
    learn: [
      {
        label: "预训练对应书中学",
        text: "读书、听课、看案例是在给自己建立底层语料和认知结构，但只学资料还不会自动变成能力。"
      },
      {
        label: "后训练对应高人聊",
        text: "高质量反馈、高手点拨、对标拆解，能帮你校准判断标准，让你知道什么叫好。"
      },
      {
        label: "强化训练对应事上练",
        text: "真正让能力稳定的是在实际工作中不断使用，围绕理想结果设计动作、反馈和奖励。"
      },
      {
        label: "失败是训练样本",
        text: "失败不是自我否定，而是告诉你当前模型在哪个场景下预测错了。记录失败，才能微调自己。"
      }
    ],
    frameworks: [
      {
        title: "人的 AI 式训练法",
        items: [
          "基座模式：你的天赋、经历和默认反应",
          "预训练：系统学习基础概念和优秀案例",
          "后训练：接受高手反馈，校准判断标准",
          "强化训练：在真实工作中反复行动，达成理想结果",
          "微调：根据失败样本修改下一轮行为"
        ]
      }
    ],
    formulas: [
      {
        name: "个人成长闭环",
        value: "学习输入 → 真实行动 → 结果反馈 → 失败样本 → 策略微调 → 再行动"
      },
      {
        name: "能力形成",
        value: "底层语料 × 判断标准 × 行动频率 × 反馈质量"
      }
    ],
    standards: [
      "不能只收藏资料，要把资料变成一个真实动作",
      "每次行动必须记录输入、动作、结果和卡点",
      "失败要改写成数据，不要改写成人格否定",
      "每周至少做一次自我微调，更新自己的下一步动作"
    ],
    templates: [
      {
        title: "个人微调日志",
        body: "本周训练能力：\n学习输入：\n真实行动：\n结果：\n失败样本：\n我原来的默认反应：\n下一轮微调动作："
      }
    ],
    explainPrompts: [
      "把“书中学、高人聊、事上练”讲成 AI 训练流程。",
      "向朋友解释为什么只学课不做任务，就像模型只有预训练没有强化训练。",
      "用一次失败经历说明如何把失败改写成训练样本。"
    ],
    quiz: [
      {
        q: "在人的学习里，“事上练”最接近 AI 的哪种训练？",
        options: ["预训练", "强化训练", "随机采样", "压缩文件"],
        answer: 1,
        explain: "事上练是在真实反馈中反复调整动作，最接近强化训练。"
      },
      {
        q: "只收藏 AI 资料但不行动，最大问题是什么？",
        options: ["资料太少", "只有输入，没有真实行动和反馈闭环", "文件名不好看", "模型太新"],
        answer: 1,
        explain: "能力来自行动和反馈，不是资料堆积。"
      }
    ],
    flashcards: [
      {
        front: "书中学、高人聊、事上练分别对应什么？",
        back: "书中学像预训练，高人聊像后训练，事上练像强化训练。"
      },
      {
        front: "个人微调要记录什么？",
        back: "输入、行动、结果、失败样本和下一轮调整。"
      }
    ],
    mission: {
      title: "做一份个人 AI 式训练计划",
      steps: [
        "选一个 30 天要训练的能力",
        "定义预训练资料、高手反馈来源、真实行动场景",
        "设计每日动作和奖励机制",
        "设置每周微调复盘"
      ],
      template: "30 天训练能力：\n预训练资料：\n后训练反馈来源：\n真实行动场景：\n每日动作：\n奖励机制：\n失败样本记录：\n每周微调时间："
    }
  }
};

function mergeUnique(base, extra) {
  return Array.from(new Set([...(base || []), ...(extra || [])]));
}

function appendObjects(base, extra) {
  return [...(base || []), ...(extra || [])];
}

window.COURSE_DATA = window.COURSE_DATA.map((lesson) => {
  const extra = V2_ENRICHMENTS[lesson.id];
  if (!extra) return lesson;

  return {
    ...lesson,
    ...extra,
    concepts: mergeUnique(lesson.concepts, extra.concepts),
    learn: appendObjects(lesson.learn, extra.learn),
    easyMistakes: mergeUnique(lesson.easyMistakes, extra.easyMistakes),
    explainPrompts: mergeUnique(lesson.explainPrompts, extra.explainPrompts),
    flashcards: appendObjects(lesson.flashcards, extra.flashcards),
    quiz: appendObjects(lesson.quiz, extra.quiz),
    workflow: extra.workflow || lesson.workflow,
    mission: extra.mission || lesson.mission
  };
});

</script>
    <script>
(function () {
  const data = window.COURSE_DATA || [];
  const steps = window.FEYNMAN_STEPS || [];
  const storageKey = `ai-feynman-course-progress-${window.COURSE_VERSION || "v2"}`;

  const state = {
    activeId: data[0] ? data[0].id : "",
    activeTab: "learn",
    search: "",
    flashIndex: 0,
    flashBack: false,
    teachFeedback: null
  };

  let progress = loadProgress();

  const els = {
    lessonList: document.getElementById("lesson-list"),
    content: document.getElementById("lesson-content"),
    search: document.getElementById("course-search"),
    metricLessons: document.getElementById("metric-lessons"),
    metricSteps: document.getElementById("metric-steps"),
    metricConfidence: document.getElementById("metric-confidence")
  };

  function loadProgress() {
    try {
      return JSON.parse(localStorage.getItem(storageKey)) || {};
    } catch (error) {
      return {};
    }
  }

  function saveProgress() {
    localStorage.setItem(storageKey, JSON.stringify(progress));
  }

  function defaultProgress() {
    return {
      steps: {},
      confidence: 0,
      teachBack: "",
      quiz: {},
      gaps: [],
      missionDone: [],
      missionAnswer: "",
      updatedAt: ""
    };
  }

  function getProgress(lessonId) {
    if (!progress[lessonId]) {
      progress[lessonId] = defaultProgress();
    }
    return progress[lessonId];
  }

  function touch(lessonId) {
    getProgress(lessonId).updatedAt = new Date().toISOString();
    saveProgress();
  }

  function escapeHtml(value) {
    return String(value)
      .replaceAll("&", "&amp;")
      .replaceAll("<", "&lt;")
      .replaceAll(">", "&gt;")
      .replaceAll('"', "&quot;")
      .replaceAll("'", "&#039;");
  }

  function activeLesson() {
    return data.find((lesson) => lesson.id === state.activeId) || data[0];
  }

  function lessonStepCount(lessonId) {
    const lessonProgress = getProgress(lessonId);
    return steps.filter((step) => lessonProgress.steps[step.id]).length;
  }

  function isLessonComplete(lessonId) {
    return lessonStepCount(lessonId) === steps.length;
  }

  function setStep(lessonId, stepId, done) {
    getProgress(lessonId).steps[stepId] = done;
    touch(lessonId);
  }

  function render() {
    renderMetrics();
    renderLessonList();
    renderLesson();
  }

  function renderMetrics() {
    const completedLessons = data.filter((lesson) => isLessonComplete(lesson.id)).length;
    const doneSteps = data.reduce((sum, lesson) => sum + lessonStepCount(lesson.id), 0);
    const confidenceValues = data
      .map((lesson) => Number(getProgress(lesson.id).confidence || 0))
      .filter((value) => value > 0);
    const avgConfidence = confidenceValues.length
      ? Math.round(confidenceValues.reduce((sum, value) => sum + value, 0) / confidenceValues.length)
      : 0;

    els.metricLessons.textContent = `${completedLessons}/${data.length}`;
    els.metricSteps.textContent = `${doneSteps}/${data.length * steps.length}`;
    els.metricConfidence.textContent = `${avgConfidence}`;
  }

  function filteredLessons() {
    const term = state.search.trim().toLowerCase();
    if (!term) return data;
    return data.filter((lesson) => {
      const searchable = [
        lesson.order,
        lesson.title,
        lesson.subtitle,
        lesson.source,
        lesson.oneSentence,
        (lesson.concepts || []).join(" "),
        (lesson.frameworks || []).map((item) => `${item.title} ${item.items.join(" ")}`).join(" "),
        (lesson.formulas || []).map((item) => `${item.name} ${item.value}`).join(" "),
        (lesson.standards || []).join(" "),
        (lesson.tools || []).map((item) => `${item.scene} ${item.tool} ${item.note}`).join(" ")
      ].join(" ").toLowerCase();
      return searchable.includes(term);
    });
  }

  function renderLessonList() {
    const lessons = filteredLessons();
    if (!lessons.length) {
      els.lessonList.innerHTML = `<div class="empty-state">没有匹配的课程。</div>`;
      return;
    }

    els.lessonList.innerHTML = lessons.map((lesson) => {
      const done = lessonStepCount(lesson.id);
      const percent = Math.round((done / steps.length) * 100);
      const active = lesson.id === state.activeId ? " active" : "";
      return `
        <button class="lesson-button${active}" type="button" data-lesson-id="${lesson.id}">
          <span class="lesson-number">${lesson.order}</span>
          <span>
            <span class="lesson-title">${escapeHtml(lesson.title)}</span>
            <span class="lesson-meta">${escapeHtml(lesson.subtitle)} · ${done}/${steps.length}</span>
          </span>
          <span class="lesson-progress-bar" aria-hidden="true"><span style="width: ${percent}%"></span></span>
        </button>
      `;
    }).join("");
  }

  function renderLesson() {
    const lesson = activeLesson();
    if (!lesson) return;
    const lessonProgress = getProgress(lesson.id);
    const tabs = [
      ["learn", "学"],
      ["teach", "讲"],
      ["test", "测"],
      ["apply", "练"],
      ["review", "复盘"]
    ];

    els.content.innerHTML = `
      <article>
        <header class="lesson-header glass-card">
          <div class="lesson-header-main">
            <div>
              <p class="eyebrow">${lesson.order} · ${escapeHtml(lesson.subtitle)} · ${lesson.pages} 页</p>
              <h2>${escapeHtml(lesson.title)}</h2>
              <p>${escapeHtml(lesson.feynmanGoal)}</p>
            </div>
            <a class="source-link" href="${escapeHtml(lesson.sourceHref)}" target="_blank" rel="noreferrer">原课件</a>
          </div>
          <div class="step-row">
            ${steps.map((step) => `
              <button class="step-button ${lessonProgress.steps[step.id] ? "done" : ""}" type="button" data-step="${step.id}">
                <strong>${escapeHtml(step.title)}</strong>
                <span>${escapeHtml(step.description)}</span>
              </button>
            `).join("")}
          </div>
        </header>

        <nav class="tabs" aria-label="学习视图">
          ${tabs.map(([id, label]) => `
            <button class="tab-button ${state.activeTab === id ? "active" : ""}" type="button" data-tab="${id}">${label}</button>
          `).join("")}
        </nav>

        ${renderActiveTab(lesson, lessonProgress)}
      </article>
    `;
  }

  function renderActiveTab(lesson, lessonProgress) {
    if (state.activeTab === "teach") return renderTeach(lesson, lessonProgress);
    if (state.activeTab === "test") return renderQuiz(lesson, lessonProgress);
    if (state.activeTab === "apply") return renderMission(lesson, lessonProgress);
    if (state.activeTab === "review") return renderReview(lesson, lessonProgress);
    return renderOverview(lesson);
  }

  function renderOverview(lesson) {
    return `
      ${renderV2Summary(lesson)}
      <div class="section-grid">
        <section class="lesson-section glass-card">
          <h3>一句话</h3>
          <p>${escapeHtml(lesson.oneSentence)}</p>
        </section>
        <section class="lesson-section glass-card">
          <h3>生活类比</h3>
          <p>${escapeHtml(lesson.analogy)}</p>
        </section>
        <section class="lesson-section glass-card">
          <h3>关键词</h3>
          <div class="concept-grid">
            ${(lesson.concepts || []).map((concept) => `<span class="concept-chip">${escapeHtml(concept)}</span>`).join("")}
          </div>
        </section>
        <section class="lesson-section glass-card">
          <h3>常见误区</h3>
          <ul>${(lesson.easyMistakes || []).map((item) => `<li>${escapeHtml(item)}</li>`).join("")}</ul>
        </section>
      </div>

      <section class="lesson-section glass-card block-section">
        <h3>关键理解</h3>
        <div class="learn-grid">
          ${(lesson.learn || []).map((item) => `
            <div class="learn-item">
              <strong>${escapeHtml(item.label)}</strong>
              <p>${escapeHtml(item.text)}</p>
            </div>
          `).join("")}
        </div>
      </section>

      <section class="lesson-section glass-card block-section">
        <h3>行动链路</h3>
        <ol>${(lesson.workflow || []).map((item) => `<li>${escapeHtml(item)}</li>`).join("")}</ol>
      </section>
    `;
  }

  function renderV2Summary(lesson) {
    const sections = [
      renderFrameworks(lesson),
      renderFormulas(lesson),
      renderStandards(lesson),
      renderTools(lesson),
      renderTemplates(lesson)
    ].filter(Boolean);

    if (!sections.length) return "";

    return `
      <section class="lesson-section glass-card v2-section">
        <div class="section-heading-row">
          <div>
            <p class="eyebrow">第二版新增</p>
            <h3>课程总分深度框架</h3>
          </div>
          <span class="version-pill">V2</span>
        </div>
        <div class="v2-stack">${sections.join("")}</div>
      </section>
    `;
  }

  function renderFrameworks(lesson) {
    if (!lesson.frameworks || !lesson.frameworks.length) return "";
    return `
      <div class="deep-block">
        <h4>知识框架</h4>
        <div class="deep-grid">
          ${lesson.frameworks.map((framework) => `
            <div class="deep-card">
              <strong>${escapeHtml(framework.title)}</strong>
              <ul>${framework.items.map((item) => `<li>${escapeHtml(item)}</li>`).join("")}</ul>
            </div>
          `).join("")}
        </div>
      </div>
    `;
  }

  function renderFormulas(lesson) {
    if (!lesson.formulas || !lesson.formulas.length) return "";
    return `
      <div class="deep-block">
        <h4>公式与模型</h4>
        <div class="formula-grid">
          ${lesson.formulas.map((formula) => `
            <div class="formula-card">
              <span>${escapeHtml(formula.name)}</span>
              <strong>${escapeHtml(formula.value)}</strong>
            </div>
          `).join("")}
        </div>
      </div>
    `;
  }

  function renderStandards(lesson) {
    if (!lesson.standards || !lesson.standards.length) return "";
    return `
      <div class="deep-block">
        <h4>判断标准</h4>
        <div class="standard-list">
          ${lesson.standards.map((standard) => `
            <div class="standard-item">
              <span aria-hidden="true">✓</span>
              <p>${escapeHtml(standard)}</p>
            </div>
          `).join("")}
        </div>
      </div>
    `;
  }

  function renderTools(lesson) {
    if (!lesson.tools || !lesson.tools.length) return "";
    return `
      <div class="deep-block">
        <h4>工具搭配</h4>
        <div class="tool-table">
          ${lesson.tools.map((tool) => `
            <div class="tool-row">
              <strong>${escapeHtml(tool.scene)}</strong>
              <span>${escapeHtml(tool.tool)}</span>
              <p>${escapeHtml(tool.note)}</p>
            </div>
          `).join("")}
        </div>
      </div>
    `;
  }

  function renderTemplates(lesson) {
    if (!lesson.templates || !lesson.templates.length) return "";
    return `
      <div class="deep-block">
        <h4>可复用模板</h4>
        <div class="template-grid">
          ${lesson.templates.map((template) => `
            <div class="template-card">
              <strong>${escapeHtml(template.title)}</strong>
              <pre>${escapeHtml(template.body)}</pre>
            </div>
          `).join("")}
        </div>
      </div>
    `;
  }

  function renderTeach(lesson, lessonProgress) {
    const feedback = state.teachFeedback ? renderTeachFeedback(state.teachFeedback) : "";
    return `
      <div class="teach-layout">
        <section class="lesson-section glass-card">
          <h3>白话解释</h3>
          <textarea id="teach-input" placeholder="把这一讲讲给一个没学过 AI 的朋友听。先讲问题，再讲类比，再举一个自己的例子。">${escapeHtml(lessonProgress.teachBack || "")}</textarea>
          <div class="control-row">
            <button class="primary-button" type="button" data-check-teach>检查解释</button>
            <button class="secondary-button" type="button" data-save-teach>保存</button>
          </div>
          <div id="teach-feedback">${feedback}</div>
        </section>
        <section class="lesson-section glass-card">
          <h3>解释题</h3>
          <div class="prompt-list">
            ${(lesson.explainPrompts || []).map((prompt) => `<div class="prompt-card">${escapeHtml(prompt)}</div>`).join("")}
          </div>
        </section>
      </div>
    `;
  }

  function renderTeachFeedback(feedback) {
    const items = feedback.messages.map((item) => `<li>${escapeHtml(item)}</li>`).join("");
    return `
      <div class="feedback-box ${feedback.score >= 70 ? "ok" : ""}">
        <strong>解释得分：${feedback.score}</strong>
        <ul>${items}</ul>
      </div>
    `;
  }

  function renderQuiz(lesson, lessonProgress) {
    return `
      <div class="quiz-stack">
        ${(lesson.quiz || []).map((question, index) => {
          const saved = lessonProgress.quiz[index];
          return `
            <section class="quiz-item glass-card">
              <strong>${index + 1}. ${escapeHtml(question.q)}</strong>
              <fieldset>
                ${question.options.map((option, optionIndex) => {
                  const checked = saved && saved.selected === optionIndex ? "checked" : "";
                  const marked = saved
                    ? optionIndex === question.answer
                      ? " correct"
                      : saved.selected === optionIndex
                        ? " wrong"
                        : ""
                    : "";
                  return `
                    <label class="quiz-option${marked}">
                      <input type="radio" name="quiz-${index}" value="${optionIndex}" ${checked}>
                      <span>${escapeHtml(option)}</span>
                    </label>
                  `;
                }).join("")}
              </fieldset>
              <button class="primary-button compact" type="button" data-quiz-submit="${index}">提交</button>
              ${saved ? `<p class="quiz-feedback">${saved.correct ? "答对。" : "再想想。"}${escapeHtml(question.explain)}</p>` : ""}
            </section>
          `;
        }).join("")}
      </div>
    `;
  }

  function renderMission(lesson, lessonProgress) {
    const done = new Set(lessonProgress.missionDone || []);
    return `
      <div class="section-grid">
        <section class="lesson-section glass-card">
          <h3>${escapeHtml(lesson.mission.title)}</h3>
          <div class="mission-checklist">
            ${lesson.mission.steps.map((step, index) => `
              <label>
                <input type="checkbox" data-mission-step="${index}" ${done.has(index) ? "checked" : ""}>
                <span>${escapeHtml(step)}</span>
              </label>
            `).join("")}
          </div>
        </section>
        <section class="lesson-section glass-card">
          <h3>迁移输出</h3>
          <textarea id="mission-output" placeholder="把模板改成你自己的真实任务。">${escapeHtml(lessonProgress.missionAnswer || "")}</textarea>
          <div class="control-row">
            <button class="secondary-button" type="button" data-insert-template>填入模板</button>
            <button class="primary-button" type="button" data-save-mission>保存练习</button>
          </div>
        </section>
      </div>
    `;
  }

  function renderReview(lesson, lessonProgress) {
    const card = lesson.flashcards[state.flashIndex % lesson.flashcards.length];
    return `
      <div class="section-grid">
        <section class="lesson-section glass-card">
          <h3>掌握度</h3>
          <div class="confidence-wrap">
            <label for="confidence-range">当前分数：<strong id="confidence-value">${lessonProgress.confidence || 0}</strong></label>
            <input id="confidence-range" type="range" min="0" max="100" value="${lessonProgress.confidence || 0}">
          </div>
          <div class="control-row">
            <button class="secondary-button" type="button" data-step="gap">标记已补漏洞</button>
          </div>
        </section>

        <section class="lesson-section glass-card">
          <h3>记忆卡片</h3>
          <div class="flashcard" data-flash-toggle role="button" tabindex="0">
            ${state.flashBack ? `<p>${escapeHtml(card.back)}</p>` : `<strong>${escapeHtml(card.front)}</strong>`}
          </div>
          <div class="flash-controls">
            <button class="secondary-button" type="button" data-flash-prev>上一张</button>
            <button class="secondary-button" type="button" data-flash-toggle>翻面</button>
            <button class="secondary-button" type="button" data-flash-next>下一张</button>
          </div>
        </section>
      </div>

      <section class="lesson-section glass-card block-section">
        <h3>卡点记录</h3>
        <textarea id="gap-input" class="note-input" placeholder="写下仍然讲不清、做不稳、容易混淆的地方。"></textarea>
        <div class="control-row">
          <button class="primary-button" type="button" data-save-gap>保存卡点</button>
        </div>
        <div class="gap-list">
          ${lessonProgress.gaps.length
            ? lessonProgress.gaps.map((gap, index) => `
              <div class="gap-item">
                <p>${escapeHtml(gap.text)}</p>
                <button class="icon-button" type="button" data-remove-gap="${index}" aria-label="删除卡点" title="删除">×</button>
              </div>
            `).join("")
            : `<div class="empty-state">暂无卡点记录。</div>`}
        </div>
      </section>
    `;
  }

  function evaluateTeachBack(text, lesson) {
    const trimmed = text.trim();
    const matched = (lesson.concepts || []).filter((concept) => trimmed.includes(concept));
    const hasExample = /比如|例如|举个|就像|像/.test(trimmed);
    const hasCause = /因为|所以|因此|本质|关键/.test(trimmed);
    const hasOwnScene = /我|用户|朋友|同事|账号|业务|文案|运营|任务/.test(trimmed);
    let score = 0;
    const messages = [];

    if (trimmed.length >= 80) {
      score += 25;
      messages.push("长度足够，已经不是只背概念。");
    } else {
      messages.push("解释还偏短，建议补上问题背景和一个具体例子。");
    }

    score += Math.min(25, matched.length * 6);
    if (matched.length >= 3) {
      messages.push(`已覆盖关键词：${matched.slice(0, 5).join("、")}。`);
    } else {
      const missing = (lesson.concepts || []).filter((concept) => !matched.includes(concept)).slice(0, 4);
      messages.push(`关键词偏少，可补：${missing.join("、")}。`);
    }

    if (hasExample) {
      score += 20;
      messages.push("有类比或例子，符合费曼解释法。");
    } else {
      messages.push("加一个“比如”或“就像”的例子，会更容易讲给外行听。");
    }

    if (hasCause) {
      score += 15;
      messages.push("解释里有因果或本质判断。");
    } else {
      messages.push("补一句“为什么它重要”，避免只罗列概念。");
    }

    if (hasOwnScene) {
      score += 15;
      messages.push("已经连接到真实场景。");
    } else {
      messages.push("把它放到你的账号、业务或工作任务里再讲一遍。");
    }

    return {
      score: Math.min(score, 100),
      messages
    };
  }

  function currentTextValue(id) {
    const el = document.getElementById(id);
    return el ? el.value : "";
  }

  function updateTeachBackFromInput() {
    const lesson = activeLesson();
    const input = document.getElementById("teach-input");
    if (!lesson || !input) return;
    getProgress(lesson.id).teachBack = input.value;
    touch(lesson.id);
  }

  function updateMissionFromInput() {
    const lesson = activeLesson();
    const input = document.getElementById("mission-output");
    if (!lesson || !input) return;
    getProgress(lesson.id).missionAnswer = input.value;
    touch(lesson.id);
  }

  function selectNextLesson() {
    const currentIndex = data.findIndex((lesson) => lesson.id === state.activeId);
    const nextIncomplete = data.find((lesson, index) => index > currentIndex && !isLessonComplete(lesson.id));
    const next = nextIncomplete || data[(currentIndex + 1) % data.length];
    state.activeId = next.id;
    state.activeTab = "learn";
    state.flashIndex = 0;
    state.flashBack = false;
    state.teachFeedback = null;
    render();
  }

  function exportProgress() {
    const lines = ["# AI 学习课件费曼学习记录", ""];
    data.forEach((lesson) => {
      const p = getProgress(lesson.id);
      lines.push(`## ${lesson.order} ${lesson.title}`);
      lines.push(`- 掌握度：${p.confidence || 0}`);
      lines.push(`- 完成节点：${steps.filter((step) => p.steps[step.id]).map((step) => step.title).join("、") || "暂无"}`);
      if (p.teachBack) {
        lines.push("");
        lines.push("### 白话解释");
        lines.push(p.teachBack);
      }
      if (p.gaps.length) {
        lines.push("");
        lines.push("### 卡点");
        p.gaps.forEach((gap) => lines.push(`- ${gap.text}`));
      }
      if (p.missionAnswer) {
        lines.push("");
        lines.push("### 迁移练习");
        lines.push(p.missionAnswer);
      }
      lines.push("");
    });

    const blob = new Blob([lines.join("\n")], { type: "text/markdown;charset=utf-8" });
    const url = URL.createObjectURL(blob);
    const link = document.createElement("a");
    link.href = url;
    link.download = "AI学习课件_费曼学习记录.md";
    document.body.appendChild(link);
    link.click();
    link.remove();
    URL.revokeObjectURL(url);
  }

  document.addEventListener("click", (event) => {
    const lessonButton = event.target.closest("[data-lesson-id]");
    if (lessonButton) {
      state.activeId = lessonButton.dataset.lessonId;
      state.activeTab = "learn";
      state.flashIndex = 0;
      state.flashBack = false;
      state.teachFeedback = null;
      render();
      return;
    }

    const tabButton = event.target.closest("[data-tab]");
    if (tabButton) {
      updateTeachBackFromInput();
      updateMissionFromInput();
      state.activeTab = tabButton.dataset.tab;
      state.teachFeedback = null;
      render();
      return;
    }

    const stepButton = event.target.closest("[data-step]");
    if (stepButton) {
      const lesson = activeLesson();
      const stepId = stepButton.dataset.step;
      const p = getProgress(lesson.id);
      setStep(lesson.id, stepId, !p.steps[stepId]);
      render();
      return;
    }

    if (event.target.closest("[data-check-teach]")) {
      const lesson = activeLesson();
      const text = currentTextValue("teach-input");
      getProgress(lesson.id).teachBack = text;
      state.teachFeedback = evaluateTeachBack(text, lesson);
      if (state.teachFeedback.score >= 70) {
        setStep(lesson.id, "teach", true);
      } else {
        touch(lesson.id);
      }
      render();
      return;
    }

    if (event.target.closest("[data-save-teach]")) {
      updateTeachBackFromInput();
      state.teachFeedback = {
        score: 60,
        messages: ["已保存。继续补类比、例子和真实场景后再检查。"]
      };
      render();
      return;
    }

    const quizButton = event.target.closest("[data-quiz-submit]");
    if (quizButton) {
      const lesson = activeLesson();
      const questionIndex = Number(quizButton.dataset.quizSubmit);
      const selected = document.querySelector(`input[name="quiz-${questionIndex}"]:checked`);
      if (!selected) return;
      const selectedIndex = Number(selected.value);
      const question = lesson.quiz[questionIndex];
      const p = getProgress(lesson.id);
      p.quiz[questionIndex] = {
        selected: selectedIndex,
        correct: selectedIndex === question.answer
      };
      const allCorrect = lesson.quiz.every((_, index) => p.quiz[index] && p.quiz[index].correct);
      if (allCorrect) p.steps.test = true;
      touch(lesson.id);
      render();
      return;
    }

    if (event.target.closest("[data-insert-template]")) {
      const lesson = activeLesson();
      const input = document.getElementById("mission-output");
      if (input) {
        input.value = lesson.mission.template;
        getProgress(lesson.id).missionAnswer = input.value;
        touch(lesson.id);
      }
      return;
    }

    if (event.target.closest("[data-save-mission]")) {
      const lesson = activeLesson();
      updateMissionFromInput();
      const p = getProgress(lesson.id);
      if ((p.missionDone || []).length === lesson.mission.steps.length && (p.missionAnswer || "").trim().length >= 30) {
        p.steps.apply = true;
      }
      touch(lesson.id);
      render();
      return;
    }

    if (event.target.closest("[data-save-gap]")) {
      const lesson = activeLesson();
      const input = document.getElementById("gap-input");
      const text = input ? input.value.trim() : "";
      if (!text) return;
      const p = getProgress(lesson.id);
      p.gaps.unshift({ text, at: new Date().toISOString() });
      p.steps.gap = true;
      touch(lesson.id);
      render();
      return;
    }

    const removeGapButton = event.target.closest("[data-remove-gap]");
    if (removeGapButton) {
      const lesson = activeLesson();
      const index = Number(removeGapButton.dataset.removeGap);
      const p = getProgress(lesson.id);
      p.gaps.splice(index, 1);
      touch(lesson.id);
      render();
      return;
    }

    if (event.target.closest("[data-flash-prev]")) {
      const lesson = activeLesson();
      state.flashIndex = (state.flashIndex - 1 + lesson.flashcards.length) % lesson.flashcards.length;
      state.flashBack = false;
      render();
      return;
    }

    if (event.target.closest("[data-flash-next]")) {
      const lesson = activeLesson();
      state.flashIndex = (state.flashIndex + 1) % lesson.flashcards.length;
      state.flashBack = false;
      render();
      return;
    }

    if (event.target.closest("[data-flash-toggle]")) {
      state.flashBack = !state.flashBack;
      render();
      return;
    }

    if (event.target.closest("[data-export]")) {
      updateTeachBackFromInput();
      updateMissionFromInput();
      exportProgress();
      return;
    }

    if (event.target.closest("[data-reset]")) {
      const ok = window.confirm("确定重置全部学习进度吗？");
      if (!ok) return;
      progress = {};
      saveProgress();
      state.teachFeedback = null;
      render();
      return;
    }

    if (event.target.closest("[data-next]")) {
      selectNextLesson();
    }
  });

  document.addEventListener("change", (event) => {
    const missionStep = event.target.closest("[data-mission-step]");
    if (missionStep) {
      const lesson = activeLesson();
      const index = Number(missionStep.dataset.missionStep);
      const p = getProgress(lesson.id);
      const done = new Set(p.missionDone || []);
      if (missionStep.checked) {
        done.add(index);
      } else {
        done.delete(index);
      }
      p.missionDone = Array.from(done).sort((a, b) => a - b);
      if (p.missionDone.length === lesson.mission.steps.length && (p.missionAnswer || "").trim().length >= 30) {
        p.steps.apply = true;
      }
      touch(lesson.id);
      render();
    }
  });

  document.addEventListener("input", (event) => {
    if (event.target === els.search) {
      state.search = event.target.value;
      renderLessonList();
      return;
    }

    if (event.target.id === "teach-input") {
      updateTeachBackFromInput();
      return;
    }

    if (event.target.id === "mission-output") {
      updateMissionFromInput();
      return;
    }

    if (event.target.id === "confidence-range") {
      const lesson = activeLesson();
      const p = getProgress(lesson.id);
      p.confidence = Number(event.target.value);
      if (p.confidence >= 75) p.steps.learn = true;
      document.getElementById("confidence-value").textContent = String(p.confidence);
      touch(lesson.id);
      renderMetrics();
    }
  });

  document.addEventListener("keydown", (event) => {
    const target = event.target.closest("[data-flash-toggle]");
    if (!target) return;
    if (event.key === "Enter" || event.key === " ") {
      event.preventDefault();
      state.flashBack = !state.flashBack;
      render();
    }
  });

  render();
})();

</script>
  </body>
</html>
