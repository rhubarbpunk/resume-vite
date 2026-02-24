<template>
  <div class="page">
    <header class="hero">
      <div class="hero__card">
        <div class="hero__top">
          <div>
            <p class="badge">Resume • Vite + Vue</p>
            <h1 class="title">Пушин</h1>
            <img 
  src="https://i.pinimg.com/474x/86/ca/a8/86caa84f802a94a115fbe04eeb06e6b7.jpg"
  alt="Пушин"
  class="avatar"
/>
            <p class="subtitle">Студент • Frontend (Vue) • Казахстан</p>
          </div>

          <div class="hero__actions">
            <a class="btn btn--ghost" href="https://github.com/rhubarbpunk" target="_blank" rel="noreferrer">
              GitHub
            </a>
            <a class="btn" href="mailto:example@mail.com">Написать</a>
          </div>
        </div>

        <p class="about">
          Делаю аккуратные интерфейсы
          
        </p>

        <div class="chips">
          <span class="chip">Vue 3</span>
          <span class="chip">Vite</span>
          <span class="chip">HTML/CSS</span>
          <span class="chip">JavaScript</span>
          <span class="chip">Git/GitHub</span>
        </div>
      </div>
    </header>

    <main class="grid">
      <section class="card">
        <h2 class="h2">Навыки</h2>
        <ul class="list">
          <li><b>Frontend:</b> Vue 3, компоненты, props/events, списки, фильтры</li>
          <li><b>Верстка:</b> адаптив, сетки (flex/grid), аккуратная типографика</li>
          <li><b>Инструменты:</b> Vite, npm, Git, GitHub Pages</li>
        </ul>
      </section>

      <section class="card">
        <h2 class="h2">Проекты</h2>

        <div class="project">
          <div class="project__row">
            <div>
              <h3 class="h3">Знаки зодиака — инфо-карты</h3>
              <p class="muted">Фильтр, поиск, раскрытие карточек, лайки. Vue + стилизация.</p>
            </div>
            <a class="link" href="https://github.com/rhubarbpunk/vue-github-project" target="_blank" rel="noreferrer">
              код →
            </a>
          </div>
          <div class="meta">
            <span class="pill">Vue</span>
            <span class="pill">UI</span>
            <span class="pill">components</span>
          </div>
        </div>

        <div class="project">
          <div class="project__row">
            <div>
              <h3 class="h3">Сайт-резюме</h3>
              <p class="muted">Одностраничник на Vite</p>
            </div>
            <span class="muted">вы сейчас тут </span>
          </div>
          <div class="meta">
            <span class="pill">Vite</span>
            <span class="pill">SPA</span>
          </div>
        </div>
      </section>

      <section class="card">
        <h2 class="h2">Образование</h2>
        <p><b>Колледж</b> • 3 курс</p>
        <p class="muted">Направление: программирование / веб-дизайн</p>
      </section>

      <section class="card">
        <h2 class="h2">Контакты</h2>
        <div class="contacts">
          <div class="contact">
            <span class="k">Email</span>
            <a class="v" href="mailto:example@mail.com">example@mail.com</a>
          </div>
          <div class="contact">
            <span class="k">GitHub</span>
            <a class="v" href="https://github.com/rhubarbpunk" target="_blank" rel="noreferrer">
              github.com/rhubarbpunk
            </a>
          </div>
          <div class="contact">
            <span class="k">Страна</span>
            <span class="v">Казахстан</span>
          </div>
        </div>

        <p class="small muted" style="margin-top: 14px">
          
        </p>
      </section>
    </main>

    <footer class="footer">
      <span class="muted">Сделано на Vite + Vue • 2026</span>
    </footer>
  </div>
</template>

<style>
:root {
  --bg0: #050b10;
  --bg1: #08141c;
  --card: rgba(255, 255, 255, 0.06);
  --card2: rgba(255, 255, 255, 0.08);
  --line: rgba(255, 255, 255, 0.10);
  --text: rgba(255, 255, 255, 0.92);
  --muted: rgba(255, 255, 255, 0.65);
  --accent: #00b4ff;
}

* { box-sizing: border-box; }
body {
  margin: 0;
  background: #050b10;
  color: var(--text);
  font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
}

.page {
  min-height: 100vh;
  
    width: 100%;
}

.hero {
  padding: 56px 18px 24px;
}

.hero__card {
  max-width: 980px;
  margin: 0 auto;
  border: 1px solid var(--line);
  background: linear-gradient(180deg, rgba(255,255,255,0.07), rgba(255,255,255,0.04));
  border-radius: 18px;
  padding: 22px;
  box-shadow: 0 20px 60px rgba(0,0,0,0.35);
  text-align: left;
}

.hero__top {
  display: flex;
  gap: 16px;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
}

.badge {
  display: inline-block;
  padding: 6px 10px;
  border: 1px solid rgba(0,180,255,0.35);
  background: rgba(0,180,255,0.08);
  border-radius: 999px;
  font-size: 12px;
  letter-spacing: 0.3px;
  color: rgba(220, 248, 255, 0.95);
  margin: 0 0 10px;
}

.title {
  font-size: 40px;
  line-height: 1.05;
  margin: 0 0 6px;
}

.subtitle {
  margin: 0;
  color: var(--muted);
}

.hero__actions {
  display: flex;
  gap: 10px;
  align-items: center;
}

.btn {
  text-decoration: none;
  color: #001018;
  background: rgba(0, 180, 255, 0.95);
  padding: 10px 12px;
  border-radius: 12px;
  font-weight: 700;
  border: 1px solid rgba(0,180,255,0.25);
  transition: transform 0.12s ease, filter 0.12s ease;
}
.btn:hover { transform: translateY(-1px); filter: brightness(1.05); }
.btn--ghost {
  background: transparent;
  color: rgba(220, 248, 255, 0.95);
  border: 1px solid rgba(255,255,255,0.14);
}

.about {
  margin: 14px 0 14px;
  color: rgba(255,255,255,0.78);
  line-height: 1.6;
  max-width: 720px;
}

.chips { display: flex; flex-wrap: wrap; gap: 8px; }
.chip {
  padding: 7px 10px;
  border-radius: 999px;
  border: 1px solid rgba(255,255,255,0.12);
  background: rgba(255,255,255,0.04);
  color: rgba(255,255,255,0.78);
  font-size: 13px;
}

.grid {
  max-width: 1100px;
  margin: 0 auto;
  padding: 20px 18px 40px;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(420px, 1fr));
  gap: 18px;
}

.card {
  border: 1px solid var(--line);
  background: var(--card);
  border-radius: 16px;
  padding: 16px;
  transition: transform 0.15s ease;
}

.card:hover {
  transform: translateY(-3px);
}


.h2 { margin: 0 0 10px; font-size: 18px; }
.h3 { margin: 0; font-size: 16px; }

.muted { color: var(--muted); }
.small { font-size: 13px; }

.list { margin: 0; padding-left: 18px; color: rgba(255,255,255,0.78); }
.list li { margin: 8px 0; }

.project {
  padding: 12px;
  border-radius: 14px;
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.10);
  margin-top: 10px;
}
.project__row {
  display: flex;
  justify-content: space-between;
  gap: 16px;
  align-items: flex-start;
  flex-wrap: wrap;
}
.link {
  color: rgba(0,180,255,0.95);
  text-decoration: none;
  font-weight: 700;
  white-space: nowrap;
}
.link:hover { text-decoration: underline; }

.meta { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 10px; }
.pill {
  font-size: 12px;
  padding: 6px 10px;
  border-radius: 999px;
  border: 1px solid rgba(0,180,255,0.25);
  background: rgba(0,180,255,0.08);
  color: rgba(220,248,255,0.92);
}

.contacts { display: grid; gap: 10px; margin-top: 8px; }
.contact { display: flex; justify-content: space-between; gap: 10px; }
.k { color: rgba(255,255,255,0.62); }
.v { color: rgba(255,255,255,0.88); text-decoration: none; }
a.v:hover { text-decoration: underline; }

.footer {
  max-width: 980px;
  margin: 0 auto;
  padding: 0 18px 24px;
  text-align: center;
}

@media (max-width: 860px) {
  .grid { grid-template-columns: 1fr; }
  .title { font-size: 34px; }
}
.avatar {
  width: 150px;
  height: 150px;
  object-fit: cover;
  border-radius: 50%;
  border: 3px solid rgba(0,180,255,0.6);
}
</style>