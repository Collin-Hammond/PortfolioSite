<template>
  <div :class="['site', { dark }]">
    <div class="page">

      <!-- HEADER -->
      <header class="header">
        <div class="profile">
        
          <img v-if="photoSrc" :src="photoSrc" alt="Collin Hammond" class="avatar-img" />
          <div v-else class="avatar-placeholder">CH</div>

          <div class="profile-text">
            <h1 class="name">Collin Hammond</h1>
            <p class="title">Computer Science · Kennesaw State University</p>
            <p class="location">Kennesaw, GA · Expected May 2027</p>
          </div>
        </div>
        <button class="theme-toggle" @click="dark = !dark" :aria-label="dark ? 'Light mode' : 'Dark mode'">
          <span v-if="dark">☀︎</span>
          <span v-else>☾</span>
        </button>
      </header>

      <div class="divider" />

      <!-- BIO -->
      <section class="bio">
        <p>
          CS student maintaining a <strong>3.94 GPA</strong> and a 5-semester streak on the President's List.
          I care about writing clean code and understanding the systems it runs on — from the OS level up.
          Outside of academics I've done hands-on tech work, structured cabling, and volunteer coaching for
          students with special needs.
        </p>
        <div class="skills-strip">
          <span class="skill-pill" v-for="s in skills" :key="s">{{ s }}</span>
        </div>
      </section>

      <div class="divider" />

      <!-- EXPERIENCE -->
      <section class="block">
        <p class="block-title">Experience</p>
        <div class="entry" v-for="job in jobs" :key="job.role">
          <div class="entry-header">
            <div>
              <p class="entry-name">{{ job.company }}</p>
              <p class="entry-role">{{ job.role }}</p>
            </div>
            <div class="entry-meta">
              <span class="entry-date">{{ job.date }}</span>
              <span class="entry-loc">{{ job.location }}</span>
            </div>
          </div>
          <ul class="entry-bullets">
            <li v-for="b in job.bullets" :key="b">{{ b }}</li>
          </ul>
        </div>
      </section>

      <div class="divider" />

      <!-- EDUCATION -->
      <section class="block">
        <p class="block-title">Education</p>
        <div class="entry">
          <div class="entry-header">
            <div>
              <p class="entry-name">Kennesaw State University</p>
              <p class="entry-role">B.S. Computer Science</p>
            </div>
            <div class="entry-meta">
              <span class="entry-date">Expected May 2027</span>
              <span class="entry-loc">Kennesaw, GA</span>
            </div>
          </div>
          <ul class="entry-bullets">
            <li>GPA: 3.94 · President's List — 6 semesters</li>
            <li>Coursework: Data Structures, Database Systems, Operating Systems, Discrete Math, Linear Algebra, Calculus</li>
          </ul>
        </div>
      </section>

      <div class="divider" />

      <!-- AWARDS -->
      <section class="block">
        <p class="block-title">Awards</p>
        <div class="award-list">
          <div class="award-row" v-for="a in awards" :key="a.title">
            <span class="award-dot" />
            <div>
              <p class="award-name">{{ a.title }}</p>
              <p class="award-desc">{{ a.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <div class="divider" />

      <!-- LEADERSHIP -->
      <section class="block">
        <p class="block-title">Leadership</p>
        <div class="entry" v-for="l in leadership" :key="l.title">
          <div class="entry-header">
            <div>
              <p class="entry-name">{{ l.org }}</p>
              <p class="entry-role">{{ l.title }}</p>
            </div>
            <div class="entry-meta">
              <span class="entry-date">{{ l.date }}</span>
            </div>
          </div>
          <ul class="entry-bullets">
            <li>{{ l.desc }}</li>
          </ul>
        </div>
      </section>

      <div class="divider" />

      <!-- CONTACT -->
      <footer class="contact">
        <p class="block-title">Contact</p>
        <div class="contact-links">
          <a href="mailto:collinhammond@me.com" class="link">collinhammond@me.com</a>
          <a href="https://github.com/Collin-Hammond" target="_blank" class="link">GitHub ↗</a>
          <a href="https://www.linkedin.com/in/collin-hammond-0073a034b" target="_blank" class="link">LinkedIn ↗</a>
        </div>
        <p class="footer-note">© 2026 Collin Hammond · Built with Nuxt</p>
      </footer>

    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Dark mode on by default
const dark = ref(true)


const photoSrc = '/avatar.jpeg'

const skills = ['Java', 'C', 'C#', 'SQL', 'Git', 'OOP', 'Data Structures', 'Multithreading', 'Linux', 'macOS', 'Windows']

const jobs = [
  {
    role: 'Computer & Device Repair Specialist',
    company: 'uBreakiFix',
    location: 'Kennesaw, GA',
    date: 'Jul 2025 – Present',
    bullets: [
      'Diagnose and repair hardware and software issues across iOS, Android, Windows, and macOS.',
      'Resolve 20+ device issues weekly while maintaining high customer satisfaction.',
      'Translate complex technical problems into clear explanations for non-technical customers.',
    ]
  },
  {
    role: 'Structured Cabling Technician',
    company: 'NetPlanner Systems Inc.',
    location: 'Kennesaw, GA',
    date: 'Summer 2024 – Jul 2025',
    bullets: [
      'Installed and configured structured cable systems in commercial environments.',
      'Diagnosed and resolved on-site connectivity issues.',
      'Maintained compliance with safety and regulatory standards.',
    ]
  },
  {
    role: 'Line Cook / Food Prep',
    company: "Henry's Louisiana Grill",
    location: 'Acworth, GA',
    date: 'Sep 2023 – Jul 2025',
    bullets: [
      'Operated efficiently in high-pressure, team-based kitchen environments.',
      'Maintained accuracy and consistency in high-volume order fulfillment.',
    ]
  },
]

const awards = [
  { title: 'University of Georgia — Certificate of Merit', desc: 'Selected based on GPA, academic rigor, and commitment to excellence.' },
  { title: "Governor's Honors Nominee — Mathematics", desc: "Nominated for the Governor's Honors Program for exceptional aptitude in Mathematics." },
  { title: 'North Paulding Baseball — Coaches Choice Award', desc: 'Recognized for outstanding dedication, sportsmanship, and leadership.' },
]

const leadership = [
  {
    title: 'Varsity Baseball Player',
    org: 'North Paulding High School',
    date: 'Jan 2021 – May 2023',
    desc: 'Competed at the varsity level while balancing a rigorous academic schedule. Demonstrated leadership through peer mentorship and consistent team contributions.'
  },
  {
    title: 'Volunteer Coach',
    org: 'Horizon Baseball League',
    date: 'Jan 2021 – May 2023',
    desc: 'Organized inclusive baseball games for students with special needs. Partnered one-on-one with a player to provide guidance, encouragement, and support.'
  },
]
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&display=swap');

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }

.site {
  /* Light mode */
  --bg:        #ffffff;
  --bg-subtle: #f5f5f5;
  --text:      #111111;
  --text-2:    #555555;
  --text-3:    #999999;
  --border:    #e4e4e4;
  --accent:    #2563eb;
  --pill-bg:   #f0f0f0;
  --pill-text: #444444;

  background: var(--bg);
  color: var(--text);
  font-family: 'Inter', system-ui, sans-serif;
  font-size: 15px;
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
  min-height: 100vh;
  transition: background 0.25s, color 0.25s;
}

/* Dark mode — slate blue-grey, not pitch black */
.site.dark {
  --bg:        #1c2033;
  --bg-subtle: #242840;
  --text:      #e8eaf0;
  --text-2:    #9da3b8;
  --text-3:    #5c6280;
  --border:    #2e3350;
  --accent:    #7b9fff;
  --pill-bg:   #242840;
  --pill-text: #b0b8d4;
}

.page {
  max-width: 720px;
  margin: 0 auto;
  padding: 3.5rem 2rem 5rem;
}

/* HEADER */
.header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1rem;
  margin-bottom: 2rem;
}
.profile { display: flex; align-items: center; gap: 1.25rem; }

.avatar-img {
  width: 150px; height: 150px;
  border-radius: 50%;
  object-fit: cover;
  border: 2px solid var(--border);
  flex-shrink: 0;
}
.avatar-placeholder {
  width: 150px; height: 150px;
  border-radius: 50%;
  background: var(--bg-subtle);
  color: var(--accent);
  font-weight: 600; font-size: 0.9rem;
  display: flex; align-items: center; justify-content: center;
  border: 2px solid var(--border);
  flex-shrink: 0;
}

.name { font-size: 1.25rem; font-weight: 600; color: var(--text); letter-spacing: -0.01em; }
.title { font-size: 0.85rem; color: var(--accent); font-weight: 400; margin-top: 0.15rem; }
.location { font-size: 0.78rem; color: var(--text-3); margin-top: 0.15rem; }

.theme-toggle {
  background: var(--bg-subtle);
  border: 1px solid var(--border);
  color: var(--text-3);
  width: 34px; height: 34px;
  border-radius: 8px;
  cursor: pointer; font-size: 1rem;
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
  transition: border-color 0.2s, color 0.2s;
}
.theme-toggle:hover { border-color: var(--accent); color: var(--accent); }

/* DIVIDER */
.divider { height: 1px; background: var(--border); margin: 2rem 0; }

/* BIO */
.bio p { font-size: 0.9rem; color: var(--text-2); line-height: 1.8; }
.bio strong { color: var(--text); font-weight: 500; }

.skills-strip { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-top: 1.1rem; }
.skill-pill {
  background: var(--pill-bg);
  color: var(--pill-text);
  font-size: 0.72rem; font-weight: 500;
  padding: 0.22rem 0.6rem;
  border-radius: 999px;
  border: 1px solid var(--border);
}

/* BLOCKS */
.block { display: flex; flex-direction: column; gap: 2rem; }
.block-title {
  font-size: 0.68rem; font-weight: 600;
  letter-spacing: 0.13em; text-transform: uppercase;
  color: var(--text-3); margin-bottom: -0.75rem;
}

/* ENTRIES */
.entry { display: flex; flex-direction: column; gap: 0.55rem; }
.entry-header {
  display: flex; justify-content: space-between;
  align-items: flex-start; gap: 1rem; flex-wrap: wrap;
}
.entry-name { font-size: 0.95rem; font-weight: 600; color: var(--text); }
.entry-role { font-size: 0.85rem; color: var(--accent); font-weight: 400; margin-top: 0.1rem; }
.entry-meta { text-align: right; display: flex; flex-direction: column; gap: 0.1rem; flex-shrink: 0; }
.entry-date { font-size: 0.76rem; color: var(--text-3); white-space: nowrap; }
.entry-loc { font-size: 0.76rem; color: var(--text-3); }

.entry-bullets { list-style: none; padding: 0; display: flex; flex-direction: column; gap: 0.35rem; }
.entry-bullets li {
  font-size: 0.865rem; color: var(--text-2);
  line-height: 1.65; padding-left: 1rem; position: relative;
}
.entry-bullets li::before { content: '·'; position: absolute; left: 0; color: var(--accent); font-weight: 700; }

/* AWARDS */
.award-list { display: flex; flex-direction: column; gap: 0.9rem; }
.award-row { display: flex; align-items: flex-start; gap: 0.75rem; }
.award-dot {
  width: 6px; height: 6px; border-radius: 50%;
  background: var(--accent); margin-top: 0.42rem; flex-shrink: 0;
}
.award-name { font-size: 0.875rem; font-weight: 500; color: var(--text); }
.award-desc { font-size: 0.81rem; color: var(--text-2); margin-top: 0.1rem; line-height: 1.6; }

/* CONTACT */
.contact { display: flex; flex-direction: column; gap: 0.9rem; }
.contact-links { display: flex; gap: 1.25rem; flex-wrap: wrap; }
.link { font-size: 0.875rem; color: var(--accent); text-decoration: none; border-bottom: 1px solid transparent; transition: border-color 0.2s; }
.link:hover { border-color: var(--accent); }
.footer-note { font-size: 0.73rem; color: var(--text-3); margin-top: 0.25rem; }

/* RESPONSIVE */
@media (max-width: 540px) {
  .page { padding: 2rem 1.25rem 4rem; }
  .entry-header { flex-direction: column; }
  .entry-meta { text-align: left; }
}
</style>
