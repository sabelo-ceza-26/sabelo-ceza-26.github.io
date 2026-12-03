<style>
/* ---------- White page background ---------- */
html,
body,
.markdown-body {
  background: #ffffff !important;
  color-scheme: light !important;
}

.markdown-body {
  color: #1f2937;
}

/* ---------- CV hero ---------- */
/* Hide the GitHub Pages theme's duplicate site title; the hero below carries the name. */
.markdown-body > h1:first-child {
  display: none;
}

.cv-hero {
  text-align: left;
  padding: 2.5rem 1rem 1.5rem;
}

h2#quick-navigation {
  margin: 2.5rem 0 1rem;
  padding-bottom: 0 !important;
  border-bottom: 0 !important;
  text-align: center;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 5px;
  text-transform: uppercase;
  color: #94a3b8;
}

.cv-avatar {
  display: block;
  width: 160px;
  height: 160px;
  margin: 0 0 1.5rem;
  border-radius: 50%;
  object-fit: cover;
  border: 4px solid #ffffff;
  box-shadow: 0 24px 50px -24px rgba(15, 23, 42, 0.55);
}

.cv-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 20px;
  border-radius: 999px;
  background: linear-gradient(135deg, rgba(66, 185, 131, 0.16) 0%, rgba(82, 125, 122, 0.16) 100%);
  border: 1px solid rgba(66, 185, 131, 0.6);
  color: #0f766e;
  font-weight: 700;
  letter-spacing: 5px;
  text-transform: uppercase;
  font-size: 11px;
}

.cv-name {
  margin: 1.2rem 0 0.4rem;
  font-size: 46px;
  font-weight: 800;
  letter-spacing: -1.2px;
  color: #0f172a;
  line-height: 1.1;
}

.cv-tagline {
  margin: 0 0 1.4rem;
  color: #475569;
  font-size: 16px;
  font-weight: 500;
}

.cv-hero-meta {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-start;
  gap: 10px;
}

.cv-hero-pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  border-radius: 999px;
  background: linear-gradient(135deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e2e8f0;
  color: #334155;
  font-size: 13px;
  font-weight: 600;
  box-shadow: 0 12px 30px -24px rgba(15, 23, 42, 0.9);
}

.cv-hero-pill svg {
  width: 15px;
  height: 15px;
  color: #0f766e;
}

.cv-hero-pill-label {
  margin-right: 6px;
  color: #94a3b8;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 1.5px;
  text-transform: uppercase;
}

/* ---------- Section headings ---------- */
.cv-section {
  margin: 3rem 0;
}

.cv-section-head {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 1.4rem;
}

.cv-section-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  width: 46px;
  height: 46px;
  border-radius: 14px;
  background: linear-gradient(135deg, #42b983 0%, #527d7a 100%);
  color: #ffffff;
  box-shadow: 0 20px 40px -22px rgba(66, 185, 131, 0.9);
}

.cv-section-icon svg {
  width: 22px;
  height: 22px;
}

.cv-section-kicker {
  display: block;
  margin-bottom: 2px;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 4px;
  text-transform: uppercase;
  color: #94a3b8;
}

.cv-section-title {
  margin: 0;
  font-size: 24px;
  font-weight: 800;
  line-height: 1.2;
  color: #0f172a;
}

.cv-name,
.cv-section-title,
.cv-role,
.cv-edu-title,
.cv-ref-name,
.cv-video-title,
.wil-card-title {
  border-bottom: 0 !important;
  padding-bottom: 0 !important;
}

.cv-section-note {
  margin: -0.6rem 0 1.4rem;
  color: #64748b;
  font-size: 14px;
}

/* ---------- Cards ---------- */
.cv-card {
  position: relative;
  padding: 28px 32px;
  border-radius: 20px;
  background: radial-gradient(circle at top left, rgba(66, 185, 131, 0.1), transparent 45%), linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e5e7eb;
  box-shadow: 0 40px 70px -55px rgba(15, 23, 42, 0.9);
  transition: transform 0.3s ease, box-shadow 0.3s ease, border-color 0.3s ease;
}

.cv-card:hover {
  transform: translateY(-4px);
  border-color: rgba(66, 185, 131, 0.7);
  box-shadow: 0 45px 75px -50px rgba(66, 185, 131, 0.45);
}

.cv-card + .cv-card {
  margin-top: 18px;
}

.cv-card-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 16px;
  margin-bottom: 18px;
}

.cv-role {
  margin: 0;
  font-size: 20px;
  font-weight: 700;
  color: #0f172a;
}

.cv-org {
  margin: 4px 0 0;
  font-size: 14px;
  font-weight: 600;
  color: #0f766e;
}

.cv-date-pill {
  display: inline-flex;
  align-items: center;
  padding: 6px 14px;
  border-radius: 999px;
  background: rgba(66, 185, 131, 0.12);
  border: 1px solid rgba(66, 185, 131, 0.35);
  color: #0f766e;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.5px;
  white-space: nowrap;
}

.cv-summary {
  margin: 0;
  color: #475569;
  font-size: 16px;
  line-height: 1.9;
}

.cv-summary strong {
  color: #0f172a;
}

.cv-list {
  list-style: none;
  margin: 0;
  padding: 0;
}

.cv-list li {
  position: relative;
  margin: 0 0 10px;
  padding-left: 24px;
  color: #475569;
  font-size: 15px;
  line-height: 1.8;
}

.cv-list li:last-child {
  margin-bottom: 0;
}

.cv-list li::before {
  content: "";
  position: absolute;
  top: 0.72em;
  left: 2px;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: linear-gradient(135deg, #42b983 0%, #527d7a 100%);
  box-shadow: 0 0 0 3px rgba(66, 185, 131, 0.14);
}

/* ---------- Contact ---------- */
.cv-contact-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 14px;
}

.cv-contact {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 16px 18px;
  border-radius: 16px;
  text-decoration: none !important;
  background: linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e2e8f0;
  box-shadow: 0 24px 50px -40px rgba(15, 23, 42, 0.8);
  transition: all 0.25s ease;
}

.cv-contact:hover {
  transform: translateY(-3px);
  border-color: rgba(66, 185, 131, 0.8);
  box-shadow: 0 30px 60px -35px rgba(66, 185, 131, 0.5);
}

.cv-contact-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  width: 38px;
  height: 38px;
  border-radius: 12px;
  background: rgba(66, 185, 131, 0.12);
  color: #0f766e;
}

.cv-contact-icon svg {
  width: 18px;
  height: 18px;
}

.cv-contact-label {
  display: block;
  margin-bottom: 2px;
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: #94a3b8;
}

.cv-contact-value {
  display: block;
  color: #1e293b;
  font-size: 14px;
  font-weight: 600;
  word-break: break-word;
}

/* ---------- Education ---------- */
.cv-edu-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 18px;
}

.cv-edu {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 24px;
  border-radius: 18px;
  background: linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e5e7eb;
  box-shadow: 0 30px 60px -50px rgba(15, 23, 42, 0.9);
  transition: all 0.25s ease;
}

.cv-edu:hover {
  transform: translateY(-4px);
  border-color: rgba(66, 185, 131, 0.7);
  box-shadow: 0 40px 70px -45px rgba(66, 185, 131, 0.4);
}

.cv-edu-type {
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: #0f766e;
}

.cv-edu-title {
  margin: 0;
  font-size: 17px;
  font-weight: 700;
  line-height: 1.4;
  color: #0f172a;
}

.cv-edu-org {
  margin: 0;
  color: #475569;
  font-size: 14px;
  font-weight: 600;
}

.cv-edu .cv-date-pill {
  align-self: flex-start;
  margin-top: 8px;
}

/* ---------- Tags ---------- */
.cv-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 18px;
}

.cv-tag {
  padding: 6px 14px;
  border-radius: 999px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  color: #334155;
  font-size: 12px;
  font-weight: 600;
}

/* ---------- Projects grid ---------- */
.cv-projects-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 26px;
  margin: 2.5rem 0;
}

@media (max-width: 860px) {
  .cv-projects-grid {
    grid-template-columns: 1fr;
  }
}

/* Keep the metadata pills compact inside the narrower project cards. */
.cv-projects-grid .wil-card-meta {
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
}

.cv-projects-grid .wil-card-content {
  padding: 26px;
}

.cv-projects-grid .wil-card-title {
  font-size: 22px;
}

/* ---------- Skills ---------- */
.cv-skill-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 18px;
}

.cv-skill {
  padding: 24px;
  border-radius: 18px;
  background: linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e5e7eb;
  box-shadow: 0 30px 60px -50px rgba(15, 23, 42, 0.9);
  transition: all 0.25s ease;
}

.cv-skill:hover {
  transform: translateY(-4px);
  border-color: rgba(66, 185, 131, 0.7);
  box-shadow: 0 40px 70px -45px rgba(66, 185, 131, 0.4);
}

.cv-skill-head {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 14px;
}

.cv-skill-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: linear-gradient(135deg, #42b983 0%, #527d7a 100%);
}

.cv-skill-label {
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: #0f766e;
}

.cv-skill-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.cv-skill-badges img {
  height: 26px;
  width: auto;
}

/* ---------- References ---------- */
.cv-ref-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 18px;
}

.cv-ref {
  padding: 24px;
  border-radius: 18px;
  background: linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e5e7eb;
  box-shadow: 0 30px 60px -50px rgba(15, 23, 42, 0.9);
}

.cv-ref-name {
  margin: 0 0 2px;
  font-size: 17px;
  font-weight: 700;
  color: #0f172a;
}

.cv-ref-role {
  margin: 0 0 14px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: #0f766e;
}

.cv-ref-details {
  margin-top: 4px;
}

.cv-ref-details summary {
  cursor: pointer;
  color: #0f766e;
  font-size: 13px;
  font-weight: 700;
}

.cv-ref-details[open] summary {
  margin-bottom: 10px;
}

.cv-ref-links {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.cv-ref-link {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  color: #475569 !important;
  font-size: 14px;
  font-weight: 600;
  text-decoration: none !important;
}

.cv-ref-link:hover {
  color: #0f766e !important;
}

.cv-ref-link svg {
  width: 15px;
  height: 15px;
  color: #0f766e;
}

/* ---------- Video ---------- */
.cv-video-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 22px;
  padding: 28px 32px;
  border-radius: 20px;
  background: radial-gradient(circle at top left, rgba(66, 185, 131, 0.14), transparent 50%), linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e5e7eb;
  box-shadow: 0 40px 70px -55px rgba(15, 23, 42, 0.9);
}

.cv-video-left {
  display: flex;
  align-items: center;
  gap: 18px;
}

.cv-play {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  width: 52px;
  height: 52px;
  border-radius: 50%;
  background: linear-gradient(135deg, #42b983 0%, #527d7a 100%);
  color: #ffffff;
  box-shadow: 0 24px 50px -24px rgba(66, 185, 131, 0.95);
}

.cv-play svg {
  width: 22px;
  height: 22px;
}

.cv-video-title {
  margin: 0 0 4px;
  font-size: 17px;
  font-weight: 700;
  color: #0f172a;
}

.cv-video-text {
  margin: 0;
  color: #64748b;
  font-size: 14px;
}

.cv-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 11px 22px;
  border-radius: 999px;
  background: linear-gradient(135deg, #42b983 0%, #527d7a 100%);
  color: #ffffff !important;
  font-size: 13px;
  font-weight: 700;
  text-decoration: none !important;
  box-shadow: 0 24px 50px -24px rgba(66, 185, 131, 0.95);
  transition: all 0.25s ease;
}

.cv-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 30px 60px -22px rgba(66, 185, 131, 0.9);
}

.cv-btn svg {
  width: 16px;
  height: 16px;
}

/* ---------- Reflection tables ---------- */
.cv-table {
  display: table;
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}

.cv-table th {
  padding: 12px 14px;
  border: 0;
  background: rgba(66, 185, 131, 0.1);
  color: #0f766e;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
  text-align: left;
  text-transform: uppercase;
}

.cv-table td {
  padding: 12px 14px;
  border: 0;
  border-top: 1px solid #eef2f7;
  color: #475569;
  line-height: 1.75;
  vertical-align: top;
}

.cv-table td:first-child {
  color: #1e293b;
  font-weight: 700;
  white-space: nowrap;
}

/* ---------- Responsive ---------- */
@media (max-width: 640px) {
  .cv-name {
    font-size: 32px;
  }

  .cv-avatar {
    width: 128px;
    height: 128px;
  }

  .cv-card,
  .cv-video-card {
    padding: 22px;
  }

  .cv-table td:first-child {
    white-space: normal;
  }
}
</style>

<div class="cv-hero" id="top">
  <img class="cv-avatar" src="./assets/sabelo-ceza.jpg" alt="Portrait of Sabelo Ceza">
  <h1 class="cv-name">Sabelo Ceza</h1>
  <p class="cv-tagline">Applications Development Student · Intern Developer</p>
  <div class="cv-hero-meta">
    <span class="cv-hero-pill">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M4.26 10.147a60.436 60.436 0 00-.491 6.347A48.627 48.627 0 0112 20.904a48.627 48.627 0 018.232-4.41 60.46 60.46 0 00-.491-6.347m-15.482 0a50.57 50.57 0 00-2.658-.813A59.905 59.905 0 0112 3.493a59.902 59.902 0 0110.399 5.84c-.896.248-1.783.52-2.658.814m-15.482 0A50.697 50.697 0 0112 13.489a50.702 50.702 0 017.74-3.342M6.75 15a.75.75 0 100-1.5.75.75 0 000 1.5zm0 0v-3.675A55.378 55.378 0 0112 8.443m-7.007 11.55A5.981 5.981 0 006.75 15.75v-1.5"/></svg>
      <span><span class="cv-hero-pill-label">Studying at</span>CPUT</span>
    </span>
    <span class="cv-hero-pill">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M20.25 14.15v4.25c0 1.094-.787 2.036-1.872 2.18-2.087.277-4.216.42-6.378.42s-4.291-.143-6.378-.42c-1.085-.144-1.872-1.086-1.872-2.18v-4.25m16.5 0a2.18 2.18 0 00.75-1.661V8.706c0-1.081-.768-2.015-1.837-2.175a48.114 48.114 0 00-3.413-.387m4.5 8.006c-.194.165-.42.295-.673.38A23.978 23.978 0 0112 15.75c-2.648 0-5.195-.429-7.577-1.22a2.016 2.016 0 01-.673-.38m0 0A2.18 2.18 0 013 12.489V8.706c0-1.081.768-2.015 1.837-2.175a48.111 48.111 0 013.413-.387m7.5 0V5.25A2.25 2.25 0 0013.5 3h-3a2.25 2.25 0 00-2.25 2.25v.894m7.5 0a48.667 48.667 0 00-7.5 0M12 12.75h.008v.008H12v-.008z"/></svg>
      <span><span class="cv-hero-pill-label">Interning at</span>Full Stack</span>
    </span>
  </div>
</div>
 
## Quick Navigation

<style>
.nav-container {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin: 1.5rem 0 2rem;
}

.nav-row {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
}

.nav-pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 18px;
  border-radius: 999px;
  text-decoration: none !important;
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 0.2px;
  background: linear-gradient(135deg, #ffffff 0%, #f8fafc 100%);
  color: #1e293b !important;
  border: 1px solid #e2e8f0;
  box-shadow: 0 2px 8px rgba(15, 23, 42, 0.04), inset 0 1px 0 rgba(255, 255, 255, 0.8);
  transition: all 0.25s ease;
  position: relative;
  overflow: hidden;
}

.nav-pill::before {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(66, 185, 131, 0.12) 0%, rgba(82, 125, 122, 0.12) 100%);
  opacity: 0;
  transition: opacity 0.25s ease;
}

.nav-pill span,
.nav-pill svg {
  position: relative;
  z-index: 1;
}

.nav-pill:hover {
  transform: translateY(-3px);
  border-color: rgba(66, 185, 131, 0.8);
  color: #0f766e !important;
  box-shadow: 0 10px 30px rgba(66, 185, 131, 0.18);
}

.nav-pill:hover::before {
  opacity: 1;
}

.nav-pill:active {
  transform: translateY(-1px);
}

.nav-pill svg {
  width: 16px;
  height: 16px;
}
</style>

<div class="nav-container">
  <div class="nav-row">
    <a class="nav-pill" href="#career-summary">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.501 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z"/></svg>
      <span>Career Summary</span>
    </a>
    <a class="nav-pill" href="#contact-details">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M21.75 6.75v10.5a2.25 2.25 0 01-2.25 2.25h-15a2.25 2.25 0 01-2.25-2.25V6.75m19.5 0A2.25 2.25 0 0019.5 4.5h-15a2.25 2.25 0 00-2.25 2.25m19.5 0v.243a2.25 2.25 0 01-1.07 1.916l-7.5 4.615a2.25 2.25 0 01-2.36 0L3.32 8.91a2.25 2.25 0 01-1.07-1.916V6.75"/></svg>
      <span>Contact Details</span>
    </a>
    <a class="nav-pill" href="#work-experience">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M20.25 14.15v4.25c0 1.094-.787 2.036-1.872 2.18-2.087.277-4.216.42-6.378.42s-4.291-.143-6.378-.42c-1.085-.144-1.872-1.086-1.872-2.18v-4.25m16.5 0a2.18 2.18 0 00.75-1.661V8.706c0-1.081-.768-2.015-1.837-2.175a48.114 48.114 0 00-3.413-.387m4.5 8.006c-.194.165-.42.295-.673.38A23.978 23.978 0 0112 15.75c-2.648 0-5.195-.429-7.577-1.22a2.016 2.016 0 01-.673-.38m0 0A2.18 2.18 0 013 12.489V8.706c0-1.081.768-2.015 1.837-2.175a48.111 48.111 0 013.413-.387m7.5 0V5.25A2.25 2.25 0 0013.5 3h-3a2.25 2.25 0 00-2.25 2.25v.894m7.5 0a48.667 48.667 0 00-7.5 0M12 12.75h.008v.008H12v-.008z"/></svg>
      <span>Work Experience</span>
    </a>
    <a class="nav-pill" href="#education">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M4.26 10.147a60.436 60.436 0 00-.491 6.347A48.627 48.627 0 0112 20.904a48.627 48.627 0 018.232-4.41 60.46 60.46 0 00-.491-6.347m-15.482 0a50.57 50.57 0 00-2.658-.813A59.905 59.905 0 0112 3.493a59.902 59.902 0 0110.399 5.84c-.896.248-1.783.52-2.658.814m-15.482 0A50.697 50.697 0 0112 13.489a50.702 50.702 0 017.74-3.342M6.75 15a.75.75 0 100-1.5.75.75 0 000 1.5zm0 0v-3.675A55.378 55.378 0 0112 8.443m-7.007 11.55A5.981 5.981 0 006.75 15.75v-1.5"/></svg>
      <span>Education</span>
    </a>
  </div>
  <div class="nav-row">
    <a class="nav-pill" href="#projects">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 9.776c.112-.017.227-.026.344-.026h15.812c.117 0 .232.009.344.026m-16.5 0a2.25 2.25 0 00-1.883 2.542l.857 6a2.25 2.25 0 002.227 1.932H19.05a2.25 2.25 0 002.227-1.932l.857-6a2.25 2.25 0 00-1.883-2.542m-16.5 0V6A2.25 2.25 0 016 3.75h3.879a1.5 1.5 0 011.06.44l2.122 2.12a1.5 1.5 0 001.06.44H18A2.25 2.25 0 0120.25 6v3.776"/></svg>
      <span>Projects</span>
    </a>
    <a class="nav-pill" href="#technical-skills">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M11.42 15.17L17.25 21A2.652 2.652 0 0021 17.25l-5.877-5.877M11.42 15.17l2.496-3.03c.317-.384.74-.626 1.208-.766M11.42 15.17l-4.655 5.653a2.548 2.548 0 11-3.586-3.586l6.837-5.63m5.108-.233c.55-.164 1.163-.188 1.743-.14a4.5 4.5 0 004.486-6.336l-3.276 3.277a3.004 3.004 0 01-2.25-2.25l3.276-3.276a4.5 4.5 0 00-6.336 4.486c.091 1.076-.071 2.264-.904 2.95l-.102.085m-1.745 1.437L5.909 7.5H4.5L2.25 3.75l1.5-1.5L7.5 4.5v1.409l4.26 4.26m-1.745 1.437l1.745-1.437m6.615 8.206L15.75 15.75M4.867 19.125h.008v.008h-.008v-.008z"/></svg>
      <span>Technical Skills</span>
    </a>
    <a class="nav-pill" href="#references">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M18 18.72a9.094 9.094 0 003.741-.479 3 3 0 00-4.682-2.72m.94 3.198l.001.031c0 .225-.012.447-.037.666A11.944 11.944 0 0112 21c-2.17 0-4.207-.576-5.963-1.584A6.062 6.062 0 016 18.719m12 0a5.971 5.971 0 00-.941-3.197m0 0A5.995 5.995 0 0012 12.75a5.995 5.995 0 00-5.058 2.772m0 0a3 3 0 00-4.681 2.72 8.986 8.986 0 003.74.477m.94-3.197a5.971 5.971 0 00-.94 3.197M15 6.75a3 3 0 11-6 0 3 3 0 016 0zm6 3a2.25 2.25 0 11-4.5 0 2.25 2.25 0 014.5 0zm-13.5 0a2.25 2.25 0 11-4.5 0 2.25 2.25 0 014.5 0z"/></svg>
      <span>References</span>
    </a>
    <a class="nav-pill" href="#mock-interview-video">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15.91 11.672a.375.375 0 010 .656l-5.603 3.113a.375.375 0 01-.557-.328V8.887c0-.286.307-.466.557-.327l5.603 3.112z"/></svg>
      <span>Mock Interview Video</span>
    </a>
    <a class="nav-pill" href="#wil-portfolio">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25"/></svg>
      <span>Work Integrated Learning Portfolio</span>
    </a>
  </div>
</div>
 
<a name="career-summary"></a>

<div class="cv-section">
  <div class="cv-section-head">
    <div class="cv-section-icon">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.501 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z"/></svg>
    </div>
    <div>
      <h2 class="cv-section-title">Career Summary</h2>
    </div>
  </div>
  <div class="cv-card">
    <p class="cv-summary">I am a <strong>3rd-year Applications Development student at the Cape Peninsula University of Technology (CPUT)</strong> with a strong interest in software development, UX design, database design, and building user-friendly digital solutions that solve real-world problems. I am also gaining practical industry experience as an <strong>Intern Developer at Full Stack</strong>.</p>
    <p class="cv-summary" style="margin-top: 14px;">Working at the company has helped me understand how software is developed in a professional team, from fixing bugs and implementing features to connecting applications with other business systems. I am eager to continue learning, improve my technical skills, and apply my knowledge to real-world projects. I enjoy working with others, taking on new challenges, and contributing to the development of useful and reliable software.</p>
  </div>
</div>
 
 
<a name="contact-details"></a>

<div class="cv-section">
  <div class="cv-section-head">
    <div class="cv-section-icon">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M21.75 6.75v10.5a2.25 2.25 0 01-2.25 2.25h-15a2.25 2.25 0 01-2.25-2.25V6.75m19.5 0A2.25 2.25 0 0019.5 4.5h-15a2.25 2.25 0 00-2.25 2.25m19.5 0v.243a2.25 2.25 0 01-1.07 1.916l-7.5 4.615a2.25 2.25 0 01-2.36 0L3.32 8.91a2.25 2.25 0 01-1.07-1.916V6.75"/></svg>
    </div>
    <div>
      <h2 class="cv-section-title">Contact Details</h2>
    </div>
  </div>
  <div class="cv-contact-grid">
    <a class="cv-contact" href="mailto:220094489@mycput.ac.za">
      <span class="cv-contact-icon">
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M21.75 6.75v10.5a2.25 2.25 0 01-2.25 2.25h-15a2.25 2.25 0 01-2.25-2.25V6.75m19.5 0A2.25 2.25 0 0019.5 4.5h-15a2.25 2.25 0 00-2.25 2.25m19.5 0v.243a2.25 2.25 0 01-1.07 1.916l-7.5 4.615a2.25 2.25 0 01-2.36 0L3.32 8.91a2.25 2.25 0 01-1.07-1.916V6.75"/></svg>
      </span>
      <span>
        <span class="cv-contact-label">Email</span>
        <span class="cv-contact-value">220094489@mycput.ac.za</span>
      </span>
    </a>
    <a class="cv-contact" href="https://www.linkedin.com/in/sabelo-ceza-240b831b6" target="_blank" rel="noopener">
      <span class="cv-contact-icon">
        <svg xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 24 24"><path d="M20.45 20.45h-3.55v-5.57c0-1.33-.02-3.04-1.85-3.04-1.85 0-2.14 1.45-2.14 2.94v5.67H9.35V9h3.41v1.56h.05c.48-.9 1.64-1.85 3.37-1.85 3.6 0 4.27 2.37 4.27 5.46v6.28zM5.34 7.43a2.06 2.06 0 110-4.12 2.06 2.06 0 010 4.12zM7.12 20.45H3.56V9h3.56v11.45z"/></svg>
      </span>
      <span>
        <span class="cv-contact-label">LinkedIn</span>
        <span class="cv-contact-value">Sabelo Ceza</span>
      </span>
    </a>
    <a class="cv-contact" href="https://github.com/sabelo-ceza-26" target="_blank" rel="noopener">
      <span class="cv-contact-icon">
        <svg xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 24 24"><path d="M12 .5C5.73.5.5 5.73.5 12c0 5.08 3.29 9.39 7.86 10.91.58.11.79-.25.79-.56v-2.17c-3.2.7-3.87-1.36-3.87-1.36-.53-1.33-1.29-1.69-1.29-1.69-1.05-.72.08-.71.08-.71 1.16.08 1.77 1.19 1.77 1.19 1.03 1.77 2.7 1.26 3.36.96.1-.75.4-1.26.73-1.55-2.55-.29-5.24-1.28-5.24-5.68 0-1.26.45-2.29 1.19-3.1-.12-.29-.52-1.46.11-3.05 0 0 .97-.31 3.18 1.18a11 11 0 015.79 0c2.2-1.49 3.17-1.18 3.17-1.18.63 1.59.23 2.76.11 3.05.74.81 1.19 1.84 1.19 3.1 0 4.41-2.69 5.38-5.25 5.67.41.36.78 1.06.78 2.14v3.17c0 .31.21.67.8.56A11.51 11.51 0 0023.5 12C23.5 5.73 18.27.5 12 .5z"/></svg>
      </span>
      <span>
        <span class="cv-contact-label">GitHub</span>
        <span class="cv-contact-value">sabelo-ceza-26</span>
      </span>
    </a>
    <a class="cv-contact" href="tel:0739820683">
      <span class="cv-contact-icon">
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 002.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 01-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 00-1.091-.852H4.5A2.25 2.25 0 002.25 4.5v2.25z"/></svg>
      </span>
      <span>
        <span class="cv-contact-label">Phone</span>
        <span class="cv-contact-value">073 982 0683</span>
      </span>
    </a>
    <a class="cv-contact" href="https://www.google.com/maps/search/?api=1&amp;query=Goodwood%2C%20Cape%20Town%2C%207460" target="_blank" rel="noopener">
      <span class="cv-contact-icon">
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M15 10.5a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M19.5 10.5c0 7.142-7.5 11.25-7.5 11.25S4.5 17.642 4.5 10.5a7.5 7.5 0 1115 0z"/></svg>
      </span>
      <span>
        <span class="cv-contact-label">Location</span>
        <span class="cv-contact-value">Goodwood, Cape Town</span>
      </span>
    </a>
  </div>
</div>
 
<a name="work-experience"></a>

<div class="cv-section">
  <div class="cv-section-head">
    <div class="cv-section-icon">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M20.25 14.15v4.25c0 1.094-.787 2.036-1.872 2.18-2.087.277-4.216.42-6.378.42s-4.291-.143-6.378-.42c-1.085-.144-1.872-1.086-1.872-2.18v-4.25m16.5 0a2.18 2.18 0 00.75-1.661V8.706c0-1.081-.768-2.015-1.837-2.175a48.114 48.114 0 00-3.413-.387m4.5 8.006c-.194.165-.42.295-.673.38A23.978 23.978 0 0112 15.75c-2.648 0-5.195-.429-7.577-1.22a2.016 2.016 0 01-.673-.38m0 0A2.18 2.18 0 013 12.489V8.706c0-1.081.768-2.015 1.837-2.175a48.111 48.111 0 013.413-.387m7.5 0V5.25A2.25 2.25 0 0013.5 3h-3a2.25 2.25 0 00-2.25 2.25v.894m7.5 0a48.667 48.667 0 00-7.5 0M12 12.75h.008v.008H12v-.008z"/></svg>
    </div>
    <div>
      <span class="cv-section-kicker">Professional experience</span>
      <h2 class="cv-section-title">Work Experience</h2>
    </div>
  </div>

  <article class="cv-card">
    <div class="cv-card-head">
      <div>
        <h3 class="cv-role">Intern Developer</h3>
        <p class="cv-org">Full Stack</p>
      </div>
      <span class="cv-date-pill">17 September 2026 – Present</span>
    </div>
    <ul class="cv-list">
      <li>Developing a bilingual (Afrikaans/English) Progressive Web App using .NET 9 and Blazor WebAssembly</li>
      <li>Connecting the app to other business systems and building features from start to finish</li>
      <li>Working in an agile team, using Kanban to plan and track tasks</li>
    </ul>
  </article>

  <article class="cv-card">
    <div class="cv-card-head">
      <div>
        <h3 class="cv-role">Optical Dispenser</h3>
        <p class="cv-org">Aayuni Optical</p>
      </div>
      <span class="cv-date-pill">Mar 2022 – Dec 2023</span>
    </div>
    <ul class="cv-list">
      <li>Provided friendly customer service and helped patients choose suitable eyewear based on their needs and prescriptions</li>
      <li>Worked effectively with team members to ensure daily operations ran smoothly</li>
    </ul>
  </article>
</div>
 
 
 
<a name="education"></a>

<div class="cv-section">
  <div class="cv-section-head">
    <div class="cv-section-icon">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M4.26 10.147a60.436 60.436 0 00-.491 6.347A48.627 48.627 0 0112 20.904a48.627 48.627 0 018.232-4.41 60.46 60.46 0 00-.491-6.347m-15.482 0a50.57 50.57 0 00-2.658-.813A59.905 59.905 0 0112 3.493a59.902 59.902 0 0110.399 5.84c-.896.248-1.783.52-2.658.814m-15.482 0A50.697 50.697 0 0112 13.489a50.702 50.702 0 017.74-3.342M6.75 15a.75.75 0 100-1.5.75.75 0 000 1.5zm0 0v-3.675A55.378 55.378 0 0112 8.443m-7.007 11.55A5.981 5.981 0 006.75 15.75v-1.5"/></svg>
    </div>
    <div>
      <span class="cv-section-kicker">Academic background</span>
      <h2 class="cv-section-title">Education</h2>
    </div>
  </div>
  <div class="cv-edu-grid">
    <article class="cv-edu">
      <span class="cv-edu-type">Diploma · Current</span>
      <h3 class="cv-edu-title">Diploma in ICT in Applications Development</h3>
      <p class="cv-edu-org">Cape Peninsula University of Technology (CPUT)</p>
      <span class="cv-date-pill">2024 – Present</span>
    </article>
    <article class="cv-edu">
      <span class="cv-edu-type">Programme</span>
      <h3 class="cv-edu-title">App Development Programme</h3>
      <p class="cv-edu-org">FNB App Academy</p>
      <span class="cv-date-pill">May 2025 – July 2025</span>
    </article>
    <article class="cv-edu">
      <span class="cv-edu-type">Diploma</span>
      <h3 class="cv-edu-title">Diploma in Opticianry</h3>
      <p class="cv-edu-org">Cape Peninsula University of Technology (CPUT)</p>
      <span class="cv-date-pill">2020 – 2022</span>
    </article>
    <article class="cv-edu">
      <span class="cv-edu-type">National Senior Certificate</span>
      <h3 class="cv-edu-title">Grade 12</h3>
      <p class="cv-edu-org">Hector Petersen High School</p>
      <span class="cv-date-pill">2013 – 2017</span>
    </article>
  </div>
</div>
 
 
<a name="projects"></a>

<div class="cv-section">
  <div class="cv-section-head">
    <div class="cv-section-icon">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 9.776c.112-.017.227-.026.344-.026h15.812c.117 0 .232.009.344.026m-16.5 0a2.25 2.25 0 00-1.883 2.542l.857 6a2.25 2.25 0 002.227 1.932H19.05a2.25 2.25 0 002.227-1.932l.857-6a2.25 2.25 0 00-1.883-2.542m-16.5 0V6A2.25 2.25 0 016 3.75h3.879a1.5 1.5 0 011.06.44l2.122 2.12a1.5 1.5 0 001.06.44H18A2.25 2.25 0 0120.25 6v3.776"/></svg>
    </div>
    <div>
      <span class="cv-section-kicker">Selected work · 2026</span>
      <h2 class="cv-section-title">Projects</h2>
    </div>
  </div>
  <p class="cv-section-note">January 2026 – Present</p>

  <div class="cv-projects-grid">
  <article class="wil-card" id="project-atkv">
      <div class="wil-card-content">
        <div class="wil-card-header">
          <div class="wil-card-title-group">
            <span class="wil-card-subtitle">Industry Placement</span>
            <h2 class="wil-card-title">📱 ATKV Mobile Application</h2>
            <p class="wil-card-lead">Afrikaans Taal- en Kultuurvereniging</p>
          </div>
          <div class="wil-card-index">01</div>
        </div>
        <div class="wil-card-meta">
          <div class="wil-meta-pill">
            <span class="wil-meta-label">Project Type</span>
            <span class="wil-meta-value">Industry Placement</span>
          </div>
          <div class="wil-meta-pill">
            <span class="wil-meta-label">Company</span>
            <span class="wil-meta-value">Full Stack</span>
          </div>
          <div class="wil-meta-pill">
            <span class="wil-meta-label">Status</span>
            <span class="wil-meta-value">Ongoing</span>
          </div>
        </div>
        <ul class="cv-list">
          <li>Developing a bilingual (Afrikaans and English) application using .NET 9 and Blazor WebAssembly.</li>
          <li>Bringing member profiles, digital wallets, rewards, news, and booking services together in one place.</li>
          <li>Connecting the app to other business systems.</li>
          <li>Developing features and improving the user experience.</li>
        </ul>
        <div class="cv-tags">
          <span class="cv-tag">.NET 9</span>
          <span class="cv-tag">Blazor WebAssembly</span>
          <span class="cv-tag">Azure</span>
        </div>
      </div>
    </article>

  <article class="wil-card" id="project-laundry">
      <div class="wil-card-content">
        <div class="wil-card-header">
          <div class="wil-card-title-group">
            <span class="wil-card-subtitle">Academic Project</span>
            <h2 class="wil-card-title">🧺 Laundry Pickup Pro</h2>
            <p class="wil-card-lead">Laundry Collection &amp; Delivery</p>
          </div>
          <div class="wil-card-index">02</div>
        </div>
        <div class="wil-card-meta">
          <div class="wil-meta-pill">
            <span class="wil-meta-label">Areas</span>
            <span class="wil-meta-value">Maitland · Observatory · Woodstock</span>
          </div>
          <div class="wil-meta-pill">
            <span class="wil-meta-label">Stack</span>
            <span class="wil-meta-value">React · TypeScript</span>
          </div>
        </div>
        <ul class="cv-list">
          <li>Working on a team project to make laundry collection and delivery easier for customers in Maitland, Observatory, and Woodstock.</li>
          <li>Planned the database and security with <strong>Supabase</strong></li>
          <li>Designed wireframes and a prototype, and built customer screens with order tracking and live location</li>
          <li>Managed tasks on a Trello board and set up VS Code and GitHub for the team</li>
        </ul>
        <div class="cv-tags">
          <span class="cv-tag">React</span>
          <span class="cv-tag">TypeScript</span>
          <span class="cv-tag">Supabase</span>
          <span class="cv-tag">Trello</span>
          <span class="cv-tag">Figma</span>
          <span class="cv-tag">VS Code</span>
        </div>
        <a class="wil-doc-link" href="https://laundry-pickup-pro.vercel.app/" target="_blank" rel="noopener">
          <span>Live Site</span>
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M13.5 6H5.25A2.25 2.25 0 003 8.25v10.5A2.25 2.25 0 005.25 21h10.5A2.25 2.25 0 0018 18.75V10.5m-10.5 6L21 3m0 0h-5.25M21 3v5.25"/></svg>
        </a>
      </div>
    </article>

  <article class="wil-card" id="project-campus">
      <div class="wil-card-content">
        <div class="wil-card-header">
          <div class="wil-card-title-group">
            <span class="wil-card-subtitle">Academic Project</span>
            <h2 class="wil-card-title">🛒 Campus Marketplace</h2>
            <p class="wil-card-lead">Student &amp; Vendor Marketplace</p>
          </div>
          <div class="wil-card-index">03</div>
        </div>
        <div class="wil-card-meta">
          <div class="wil-meta-pill">
            <span class="wil-meta-label">Status</span>
            <span class="wil-meta-value">Done</span>
          </div>
          <div class="wil-meta-pill">
            <span class="wil-meta-label">Platform</span>
            <span class="wil-meta-value">Mobile</span>
          </div>
          <div class="wil-meta-pill">
            <span class="wil-meta-label">Stack</span>
            <span class="wil-meta-value">React Native</span>
          </div>
        </div>
        <ul class="cv-list">
          <li>Developing a marketplace app with <strong>React Native</strong> and <strong>TypeScript</strong> for students and local vendors to buy and sell products</li>
          <li>Built product listings, search, and secure user authentication</li>
        </ul>
        <div class="cv-tags">
          <span class="cv-tag">React Native</span>
          <span class="cv-tag">TypeScript</span>
        </div>
      </div>
    </article>

  <article class="wil-card" id="project-clinic">
      <div class="wil-card-content">
        <div class="wil-card-header">
          <div class="wil-card-title-group">
            <span class="wil-card-subtitle">Academic Project</span>
            <h2 class="wil-card-title">🏥 ClinicConnect</h2>
            <p class="wil-card-lead">Clinic Appointment Booking</p>
          </div>
          <div class="wil-card-index">04</div>
        </div>
        <div class="wil-card-meta">
          <div class="wil-meta-pill">
            <span class="wil-meta-label">Status</span>
            <span class="wil-meta-value">Ongoing</span>
          </div>
          <div class="wil-meta-pill">
            <span class="wil-meta-label">Platform</span>
            <span class="wil-meta-value">Mobile</span>
          </div>
          <div class="wil-meta-pill">
            <span class="wil-meta-label">Stack</span>
            <span class="wil-meta-value">React · TypeScript · Supabase</span>
          </div>
        </div>
        <ul class="cv-list">
          <li>Developing an online clinic appointment booking application with <strong>React</strong> and <strong>TypeScript</strong></li>
          <li>Implemented <strong>Supabase</strong> for secure user authentication and real-time data storage</li>
          <li>Created different dashboards for users (patients, doctors, nurses, admin)</li>
          <li>Used object-oriented programming principles to keep the code clean, reusable, and easy to maintain</li>
        </ul>
        <div class="cv-tags">
          <span class="cv-tag">React</span>
          <span class="cv-tag">TypeScript</span>
          <span class="cv-tag">Supabase</span>
        </div>
      </div>
    </article>
  </div>
</div>
 
 
 
<a name="technical-skills"></a>

<div class="cv-section">
  <div class="cv-section-head">
    <div class="cv-section-icon">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M11.42 15.17L17.25 21A2.652 2.652 0 0021 17.25l-5.877-5.877M11.42 15.17l2.496-3.03c.317-.384.74-.626 1.208-.766M11.42 15.17l-4.655 5.653a2.548 2.548 0 11-3.586-3.586l6.837-5.63m5.108-.233c.55-.164 1.163-.188 1.743-.14a4.5 4.5 0 004.486-6.336l-3.276 3.277a3.004 3.004 0 01-2.25-2.25l3.276-3.276a4.5 4.5 0 00-6.336 4.486c.091 1.076-.071 2.264-.904 2.95l-.102.085m-1.745 1.437L5.909 7.5H4.5L2.25 3.75l1.5-1.5L7.5 4.5v1.409l4.26 4.26m-1.745 1.437l1.745-1.437m6.615 8.206L15.75 15.75M4.867 19.125h.008v.008h-.008v-.008z"/></svg>
    </div>
    <div>
      <span class="cv-section-kicker">Toolbox</span>
      <h2 class="cv-section-title">Technical Skills</h2>
    </div>
  </div>
  <div class="cv-skill-grid">
    <article class="cv-skill">
      <div class="cv-skill-head">
        <span class="cv-skill-dot"></span>
        <span class="cv-skill-label">Core Skills</span>
      </div>
      <div class="cv-skill-badges">
        <img src="https://img.shields.io/badge/Troubleshooting-8A2BE2?style=for-the-badge" alt="Troubleshooting">
        <img src="https://img.shields.io/badge/Problem--Solving-FF6F61?style=for-the-badge" alt="Problem Solving">
      </div>
    </article>
    <article class="cv-skill">
      <div class="cv-skill-head">
        <span class="cv-skill-dot"></span>
        <span class="cv-skill-label">Languages</span>
      </div>
      <div class="cv-skill-badges">
        <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&amp;logo=html5&amp;logoColor=white" alt="HTML5">
        <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&amp;logo=css3&amp;logoColor=white" alt="CSS3">
        <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white" alt="Java">
        <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&amp;logo=javascript&amp;logoColor=black" alt="JavaScript">
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript">
        <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python">
        <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&amp;logo=php&amp;logoColor=white" alt="PHP">
        <img src="https://img.shields.io/badge/SQL_(MySQL)-4479A1?style=for-the-badge&amp;logo=mysql&amp;logoColor=white" alt="SQL (MySQL)">
      </div>
    </article>
    <article class="cv-skill">
      <div class="cv-skill-head">
        <span class="cv-skill-dot"></span>
        <span class="cv-skill-label">IDEs &amp; Tools</span>
      </div>
      <div class="cv-skill-badges">
        <img src="https://img.shields.io/badge/IntelliJ_IDEA-000000?style=for-the-badge&amp;logo=intellijidea&amp;logoColor=white" alt="IntelliJ IDEA">
        <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&amp;logo=figma&amp;logoColor=white" alt="Figma">
        <img src="https://img.shields.io/badge/NetBeans-1B6AC6?style=for-the-badge&amp;logo=apachenetbeanside&amp;logoColor=white" alt="NetBeans">
        <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&amp;logo=visualstudiocode&amp;logoColor=white" alt="VS Code">
        <img src="https://img.shields.io/badge/PyCharm-000000?style=for-the-badge&amp;logo=pycharm&amp;logoColor=white" alt="PyCharm">
        <img src="https://img.shields.io/badge/Thonny-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Thonny">
        <img src="https://img.shields.io/badge/MySQL_Workbench-4479A1?style=for-the-badge&amp;logo=mysql&amp;logoColor=white" alt="MySQL Workbench">
        <img src="https://img.shields.io/badge/Canva-00C4CC?style=for-the-badge&amp;logo=canva&amp;logoColor=white" alt="Canva">
        <img src="https://img.shields.io/badge/XAMPP-FB7A24?style=for-the-badge&amp;logo=xampp&amp;logoColor=white" alt="XAMPP">
      </div>
    </article>
    <article class="cv-skill">
      <div class="cv-skill-head">
        <span class="cv-skill-dot"></span>
        <span class="cv-skill-label">Frameworks &amp; Platforms</span>
      </div>
      <div class="cv-skill-badges">
        <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&amp;logo=react&amp;logoColor=61DAFB" alt="React">
        <img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&amp;logo=react&amp;logoColor=61DAFB" alt="React Native">
        <img src="https://img.shields.io/badge/Blazor-512BD4?style=for-the-badge&amp;logo=blazor&amp;logoColor=white" alt="Blazor">
        <img src="https://img.shields.io/badge/.NET_9-512BD4?style=for-the-badge&amp;logo=dotnet&amp;logoColor=white" alt=".NET 9">
        <img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&amp;logo=laravel&amp;logoColor=white" alt="Laravel">
        <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot">
        <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&amp;logo=firebase&amp;logoColor=black" alt="Firebase">
        <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&amp;logo=supabase&amp;logoColor=white" alt="Supabase">
      </div>
    </article>
  </div>
</div>
 
 
<a name="references"></a>

<div class="cv-section">
  <div class="cv-section-head">
    <div class="cv-section-icon">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M18 18.72a9.094 9.094 0 003.741-.479 3 3 0 00-4.682-2.72m.94 3.198l.001.031c0 .225-.012.447-.037.666A11.944 11.944 0 0112 21c-2.17 0-4.207-.576-5.963-1.584A6.062 6.062 0 016 18.719m12 0a5.971 5.971 0 00-.941-3.197m0 0A5.995 5.995 0 0012 12.75a5.995 5.995 0 00-5.058 2.772m0 0a3 3 0 00-4.681 2.72 8.986 8.986 0 003.74.477m.94-3.197a5.971 5.971 0 00-.94 3.197M15 6.75a3 3 0 11-6 0 3 3 0 016 0zm6 3a2.25 2.25 0 11-4.5 0 2.25 2.25 0 014.5 0zm-13.5 0a2.25 2.25 0 11-4.5 0 2.25 2.25 0 014.5 0z"/></svg>
    </div>
    <div>
      <span class="cv-section-kicker">People in my corner</span>
      <h2 class="cv-section-title">References</h2>
    </div>
  </div>
  <p class="cv-section-note">People who can provide further information about my academic progress and professional experience.</p>
  <div class="cv-ref-grid">
    <article class="cv-ref">
      <h3 class="cv-ref-name">Mandisa Msongelwa</h3>
      <p class="cv-ref-role">ICT Mentor</p>
      <details class="cv-ref-details">
        <summary>Contact details</summary>
        <div class="cv-ref-links">
        <a class="cv-ref-link" href="tel:0786912208">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 002.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 01-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 00-1.091-.852H4.5A2.25 2.25 0 002.25 4.5v2.25z"/></svg>
          <span>078 691 2208</span>
        </a>
        </div>
      </details>
    </article>
    <article class="cv-ref">
      <h3 class="cv-ref-name">Mrs Rebecca Bure</h3>
      <p class="cv-ref-role">CPUT Lecturer</p>
      <details class="cv-ref-details">
        <summary>Contact details</summary>
        <div class="cv-ref-links">
        <a class="cv-ref-link" href="tel:0747054403">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 002.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 01-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 00-1.091-.852H4.5A2.25 2.25 0 002.25 4.5v2.25z"/></svg>
          <span>074 705 4403</span>
        </a>
        <a class="cv-ref-link" href="mailto:burer@cput.ac.za">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M21.75 6.75v10.5a2.25 2.25 0 01-2.25 2.25h-15a2.25 2.25 0 01-2.25-2.25V6.75m19.5 0A2.25 2.25 0 0019.5 4.5h-15a2.25 2.25 0 00-2.25 2.25m19.5 0v.243a2.25 2.25 0 01-1.07 1.916l-7.5 4.615a2.25 2.25 0 01-2.36 0L3.32 8.91a2.25 2.25 0 01-1.07-1.916V6.75"/></svg>
          <span>burer@cput.ac.za</span>
        </a>
        </div>
      </details>
    </article>
  </div>
</div>

 
 
<a name="mock-interview-video"></a>

<div class="cv-section">
  <div class="cv-section-head">
    <div class="cv-section-icon">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15.91 11.672a.375.375 0 010 .656l-5.603 3.113a.375.375 0 01-.557-.328V8.887c0-.286.307-.466.557-.327l5.603 3.112z"/></svg>
    </div>
    <div>
      <span class="cv-section-kicker">Watch</span>
      <h2 class="cv-section-title">Mock Interview Video</h2>
    </div>
  </div>
  <div class="cv-video-card">
    <div class="cv-video-left">
      <span class="cv-play">
        <svg xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
      </span>
      <div>
        <p class="cv-video-title">Interview</p>
        <p class="cv-video-text">A recorded mock interview.</p>
      </div>
    </div>
    <a class="cv-btn" href="assets/Mock_Interview_Vide.mp4">
      <span>Watch the video</span>
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3"/></svg>
    </a>
  </div>
</div>

---
 
<a name="reflections"></a>

<div class="cv-section">
  <div class="cv-section-head">
    <div class="cv-section-icon">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 18v-5.25m0 0a6.01 6.01 0 001.5-.189m-1.5.189a6.01 6.01 0 01-1.5-.189m3.75 7.478a12.06 12.06 0 01-4.5 0m3.75 2.383a14.406 14.406 0 01-3 0M14.25 18v-.192c0-.983.658-1.823 1.508-2.316a7.5 7.5 0 10-7.517 0c.85.493 1.509 1.333 1.509 2.316V18"/></svg>
    </div>
    <div>
      <h2 class="cv-section-title">Reflections</h2>
    </div>
  </div>

  <a name="reflection-markdown"></a>
  <article class="cv-card">
    <h3 class="cv-role" style="margin-bottom: 14px;">Reflection on Coding Using Markdown</h3>
    <table class="cv-table">
      <thead>
        <tr><th>Element</th><th>Reflection</th></tr>
      </thead>
      <tbody>
        <tr><td>Situation</td><td>For this assignment, I was given a task to create a portfolio and code my CV using the Markdown language.</td></tr>
        <tr><td>Task</td><td>My goal was to figure out how the language works and create a CV that looked clean and professional using Markdown syntax.</td></tr>
        <tr><td>Action</td><td>I spent time watching tutorial videos, doing some research, and asking for help from people who understood Markdown better than I did. After getting all the information, I used what I learned to code the CV and create a well-organised portfolio.</td></tr>
        <tr><td>Result</td><td>I managed to completely code my CV using the Markdown language and produced a well-organised portfolio. Finishing this task successfully helped me feel more confident in learning Markdown and using it to create something clear and well organised, even though I did not know it before.</td></tr>
      </tbody>
    </table>
  </article>

  <a name="reflection-interview"></a>
  <article class="cv-card" style="margin-top: 18px;">
    <h3 class="cv-role" style="margin-bottom: 14px;">Reflection on Mock Video Interview</h3>
    <table class="cv-table">
      <thead>
        <tr><th>Element</th><th>Reflection</th></tr>
      </thead>
      <tbody>
        <tr><td>Situation</td><td>I was tasked to make a mock interview video where I had to answer a few interview questions. The purpose of this video was to train me for real job interviews.</td></tr>
        <tr><td>Task</td><td>I had to produce a professional mock video where I had to speak clearly and with confidence while answering the questions using the STAR method.</td></tr>
        <tr><td>Action</td><td>I took some time to understand the questions clearly and practise my answers before recording the video. As I kept going, I started to feel more comfortable talking to the camera. I took time getting the task done because while recording I was considering all the aspects I was told to consider, like being audible, having no background noise, and maintaining eye contact.</td></tr>
        <tr><td>Result</td><td>I successfully finished the task with all the questions answered, and the experience gave me a glimpse of how real interviews will be. I produced a professional mock video interview.</td></tr>
      </tbody>
    </table>
  </article>

  <a name="reflection-github"></a>
  <article class="cv-card" style="margin-top: 18px;">
    <h3 class="cv-role" style="margin-bottom: 14px;">Reflection on GitHub Pages</h3>
    <table class="cv-table">
      <thead>
        <tr><th>Element</th><th>Reflection</th></tr>
      </thead>
      <tbody>
        <tr><td>Situation</td><td>I was given a task to publish my portfolio using GitHub Pages so that it could be viewed online.</td></tr>
        <tr><td>Task</td><td>My goal was to understand how GitHub Pages works and publish my portfolio as required for the assignment.</td></tr>
        <tr><td>Action</td><td>I followed the study guide step by step and tested the live website to check that it displayed correctly.</td></tr>
        <tr><td>Result</td><td>I successfully published my portfolio using GitHub Pages. Seeing my work online gave me confidence that I could publish a website.</td></tr>
      </tbody>
    </table>
  </article>
</div>
 
<a name="wil-portfolio"></a>

<style>
.wil-header {
  text-align: center;
  margin: 2.5rem 0 1.5rem;
}

.wil-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 20px;
  border-radius: 999px;
  background: linear-gradient(135deg, rgba(66, 185, 131, 0.16) 0%, rgba(82, 125, 122, 0.16) 100%);
  border: 1px solid rgba(66, 185, 131, 0.6);
  color: #0f766e;
  font-weight: 700;
  letter-spacing: 5px;
  text-transform: uppercase;
  font-size: 11px;
}

.wil-intro {
  max-width: 900px;
  margin: 0 auto 2.8rem;
  text-align: left;
  color: #475569;
  line-height: 1.9;
  font-size: 15px;
}

.wil-intro p {
  margin: 0 0 1.1rem;
}

.wil-intro p:last-child {
  margin-bottom: 0;
}

.wil-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  align-items: start;
  gap: 26px;
  margin: 2.5rem 0;
}

@media (max-width: 640px) {
  .wil-grid {
    grid-template-columns: 1fr;
  }
}

.wil-card {
  position: relative;
  border-radius: 20px;
  overflow: hidden;
  background: radial-gradient(circle at top, rgba(66, 185, 131, 0.14), transparent 55%), linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e5e7eb;
  box-shadow: 0 40px 70px -50px rgba(15, 23, 42, 0.9);
  transition: transform 0.3s ease, box-shadow 0.3s ease, border-color 0.3s ease;
}

.wil-card:hover {
  transform: translateY(-8px);
  border-color: rgba(66, 185, 131, 0.85);
  box-shadow: 0 50px 80px -45px rgba(66, 185, 131, 0.38);
}

.wil-card-content {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 18px;
  padding: 32px;
}

.wil-card-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 18px;
}

.wil-card-title-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.wil-card-subtitle {
  text-transform: uppercase;
  letter-spacing: 7px;
  font-size: 10px;
  color: #94a3b8;
}

.wil-card-title {
  margin: 0;
  font-size: 26px;
  font-weight: 700;
  color: #0f172a;
}

.wil-card-lead {
  margin: 0;
  color: #475569;
  font-weight: 600;
}

.wil-card-index {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  width: 48px;
  height: 48px;
  border-radius: 14px;
  background: linear-gradient(135deg, #42b983 0%, #527d7a 100%);
  color: #ffffff;
  font-size: 15px;
  font-weight: 800;
  letter-spacing: 1px;
  box-shadow: 0 24px 50px -24px rgba(66, 185, 131, 0.95);
}

.wil-card-meta {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 12px;
}

.wil-meta-pill {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 12px 18px;
  border-radius: 14px;
  background: rgba(248, 250, 252, 0.95);
  border: 1px solid rgba(226, 232, 240, 0.9);
}

.wil-meta-label {
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: 5px;
  color: #94a3b8;
}

.wil-meta-value {
  font-weight: 600;
  color: #1e293b;
}

.wil-card-text {
  margin: 0;
  color: #475569;
  line-height: 1.95;
}

.wil-docs-header {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 700;
  color: #0f172a;
}

.wil-docs-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 12px;
}

.wil-doc-link {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 12px 20px;
  border-radius: 999px;
  text-decoration: none !important;
  background: linear-gradient(135deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e2e8f0;
  color: #1e293b !important;
  font-weight: 600;
  box-shadow: 0 16px 40px -30px rgba(15, 23, 42, 0.9);
  transition: all 0.25s ease;
}

.wil-doc-link:hover {
  transform: translateX(6px);
  border-color: rgba(66, 185, 131, 0.9);
  color: #0f766e !important;
  box-shadow: 0 24px 60px -28px rgba(66, 185, 131, 0.4);
}

.wil-doc-link svg {
  width: 18px;
  height: 18px;
}

/* ---------- Flat white surfaces ---------- */
/* Keep every large surface plain white; colour stays in the icons, borders and text. */
body,
html,
.markdown-body,
.cv-hero-pill,
.cv-eyebrow,
.cv-card,
.cv-contact,
.cv-contact-icon,
.cv-date-pill,
.cv-edu,
.cv-skill,
.cv-ref,
.cv-video-card,
.cv-table th,
.nav-pill,
.wil-card,
.wil-badge,
.wil-meta-pill,
.wil-doc-link {
  background: #ffffff;
}

.cv-table th {
  border-bottom: 1px solid #e5e7eb;
}

/* Remove the tinted hover wash so pills stay white on hover. */
.nav-pill::before {
  display: none;
}

/* ---------- White page background ---------- */
html,
body,
.markdown-body {
  background: #ffffff !important;
  color-scheme: light !important;
}

.markdown-body {
  color: #1f2937;
}

.charter-card {
  position: relative;
  border-radius: 18px;
  overflow: hidden;
  background: radial-gradient(circle at top, rgba(66, 185, 131, 0.14), transparent 55%), linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e5e7eb;
  box-shadow: 0 40px 70px -50px rgba(15, 23, 42, 0.9);
  margin: 2rem 0;
}

.charter-card-content {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 32px;
}

.charter-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 18px;
}

.charter-title-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.charter-subtitle {
  text-transform: uppercase;
  letter-spacing: 7px;
  font-size: 10px;
  color: #94a3b8;
}

h1.charter-title,
h2.charter-title {
  margin: 0;
  padding-bottom: 0;
  border-bottom: 0;
  font-size: 24px;
  font-weight: 700;
  color: #0f172a;
}

h1.charter-title-lg {
  font-size: 30px;
}

.markdown-body .charter-table {
  display: table;
}

.charter-index {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  width: 48px;
  height: 48px;
  border-radius: 14px;
  background: linear-gradient(135deg, #42b983 0%, #527d7a 100%);
  color: #ffffff;
  font-size: 15px;
  font-weight: 800;
  letter-spacing: 1px;
  box-shadow: 0 24px 50px -24px rgba(66, 185, 131, 0.95);
}

.charter-body {
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.charter-body p {
  margin: 0 0 0.9rem;
}

.charter-body p:last-child {
  margin-bottom: 0;
}

.charter-body ul {
  margin: 0 0 0.9rem;
  padding-left: 1.2rem;
}

.charter-body li {
  margin-bottom: 0.4rem;
}

.charter-body strong {
  color: #1e293b;
}

.charter-body h3 {
  margin: 1.2rem 0 0.6rem;
  font-size: 16px;
  font-weight: 700;
  color: #0f172a;
}

.charter-table {
  width: 100%;
  margin: 0.6rem 0 1rem;
  border-collapse: separate;
  border-spacing: 0;
  border-radius: 14px;
  overflow: hidden;
  border: 1px solid #e2e8f0;
  background: #ffffff;
  font-size: 14px;
}

.charter-table thead th {
  text-align: left;
  padding: 12px 18px;
  background: linear-gradient(90deg, rgba(66, 185, 131, 0.12) 0%, rgba(248, 250, 252, 1) 100%);
  color: #0f766e;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 10px;
}

.charter-table tbody td {
  padding: 14px 18px;
  color: #475569;
  line-height: 1.75;
  vertical-align: top;
  border-top: 1px solid #f1f5f9;
}

.charter-table tbody td:first-child {
  font-weight: 700;
  color: #1e293b;
}

.charter-doc-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 20px;
  margin: 2rem 0;
  padding: 26px 32px;
  border-radius: 18px;
  border: 1px solid #e5e7eb;
  background: #ffffff;
  box-shadow: 0 40px 70px -50px rgba(15, 23, 42, 0.9);
}

.charter-doc-info {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.charter-doc-label {
  text-transform: uppercase;
  letter-spacing: 7px;
  font-size: 10px;
  color: #94a3b8;
}

.charter-doc-text {
  margin: 0;
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.charter-doc-link {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  padding: 12px 20px;
  border-radius: 999px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  color: #1e293b !important;
  font-weight: 600;
  text-decoration: none !important;
  box-shadow: 0 16px 40px -30px rgba(15, 23, 42, 0.9);
  transition: all 0.25s ease;
}

.charter-doc-link:hover {
  border-color: rgba(66, 185, 131, 0.9);
  color: #0f766e !important;
  box-shadow: 0 24px 60px -28px rgba(66, 185, 131, 0.4);
}

.charter-doc-link svg {
  width: 18px;
  height: 18px;
}

@media (max-width: 640px) {
  .charter-card-content {
    padding: 22px;
  }

  .charter-title {
    font-size: 20px;
  }

  .charter-doc-card {
    padding: 22px;
  }
}

.reflection-card {
  position: relative;
  border-radius: 18px;
  overflow: hidden;
  background: radial-gradient(circle at top, rgba(66, 185, 131, 0.14), transparent 55%), linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e5e7eb;
  box-shadow: 0 40px 70px -50px rgba(15, 23, 42, 0.9);
  margin: 2rem 0;
}

.reflection-card-content {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 32px;
}

.reflection-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 18px;
}

.reflection-title-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.reflection-subtitle {
  text-transform: uppercase;
  letter-spacing: 7px;
  font-size: 10px;
  color: #94a3b8;
}

.reflection-title {
  font-size: 26px;
  font-weight: 700;
  color: #0f172a;
}

.reflection-index {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  border-radius: 14px;
  background: linear-gradient(135deg, #42b983 0%, #527d7a 100%);
  color: #ffffff;
  box-shadow: 0 24px 50px -24px rgba(66, 185, 131, 0.95);
}

.reflection-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  border-radius: 14px;
  overflow: hidden;
  border: 1px solid #e2e8f0;
  background: #ffffff;
}

.reflection-table thead th {
  text-align: left;
  padding: 14px 22px;
  background: linear-gradient(90deg, rgba(66, 185, 131, 0.12) 0%, rgba(248, 250, 252, 1) 100%);
  color: #0f766e;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 6px;
  font-size: 10px;
}

.reflection-table tbody tr:not(:last-child) td {
  border-bottom: 1px solid #f1f5f9;
}

.reflection-table tbody td {
  padding: 18px 22px;
  color: #475569;
  line-height: 1.9;
  vertical-align: top;
}

.reflection-table tbody td:first-child {
  width: 140px;
  font-weight: 700;
  color: #1e293b;
}

/* ---------- White page background ---------- */
html,
body,
.markdown-body {
  background: #ffffff !important;
  color-scheme: light !important;
}

.markdown-body {
  color: #1f2937;
}

.charter-card {
  position: relative;
  border-radius: 18px;
  overflow: hidden;
  background: radial-gradient(circle at top, rgba(66, 185, 131, 0.14), transparent 55%), linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e5e7eb;
  box-shadow: 0 40px 70px -50px rgba(15, 23, 42, 0.9);
  margin: 2rem 0;
}

.charter-card-content {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 32px;
}

.charter-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 18px;
}

.charter-title-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.charter-subtitle {
  text-transform: uppercase;
  letter-spacing: 7px;
  font-size: 10px;
  color: #94a3b8;
}

h1.charter-title,
h2.charter-title {
  margin: 0;
  padding-bottom: 0;
  border-bottom: 0;
  font-size: 24px;
  font-weight: 700;
  line-height: 1.25;
  color: #0f172a;
}

h1.charter-title-lg {
  font-size: 30px;
}

.charter-index {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  width: 48px;
  height: 48px;
  border-radius: 14px;
  background: linear-gradient(135deg, #42b983 0%, #527d7a 100%);
  color: #ffffff;
  font-size: 15px;
  font-weight: 800;
  letter-spacing: 1px;
  box-shadow: 0 24px 50px -24px rgba(66, 185, 131, 0.95);
}

.charter-body {
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.charter-body > :first-child {
  margin-top: 0;
}

.charter-body > :last-child {
  margin-bottom: 0;
}

.charter-body p {
  margin: 0 0 0.9rem;
}

.charter-body p:last-child {
  margin-bottom: 0;
}

.charter-body ul,
.charter-body ol {
  margin: 0 0 0.9rem;
  padding-left: 1.2rem;
}

.charter-body li {
  margin-bottom: 0.4rem;
}

.charter-body li:last-child {
  margin-bottom: 0;
}

.charter-body strong {
  color: #1e293b;
}

.charter-body em {
  color: #0f766e;
  font-style: italic;
}

.charter-body a {
  color: #0f766e;
  font-weight: 600;
  text-decoration: none;
}

.charter-body a:hover {
  text-decoration: underline;
}

.charter-body h3 {
  margin: 1.2rem 0 0.6rem;
  font-size: 16px;
  font-weight: 700;
  color: #0f172a;
}

.charter-note {
  margin: 0 0 1rem;
  color: #64748b;
  font-size: 14px;
}

.charter-day + .charter-day {
  margin-top: 1.6rem;
  padding-top: 1.6rem;
  border-top: 1px solid #eef2f7;
}

.charter-day h3:first-child {
  margin-top: 0;
}

.charter-tasks {
  list-style: none;
  margin: 0.4rem 0 0.9rem;
  padding-left: 0;
}

.charter-tasks li {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 14px;
  margin: 0;
  padding: 8px 0;
  border-bottom: 1px dashed #eef2f7;
}

.charter-tasks li:last-child {
  border-bottom: 0;
}

.charter-owner {
  flex: 0 0 auto;
  padding: 2px 10px;
  border-radius: 999px;
  background: rgba(66, 185, 131, 0.1);
  border: 1px solid rgba(66, 185, 131, 0.25);
  color: #0f766e;
  font-size: 11px;
  font-weight: 700;
  white-space: nowrap;
}

.charter-cell-list {
  list-style: none;
  margin: 0;
  padding-left: 0;
}

.charter-cell-list li {
  position: relative;
  margin: 0 0 4px;
  padding-left: 14px;
}

.charter-cell-list li:last-child {
  margin-bottom: 0;
}

.charter-cell-list li::before {
  content: "";
  position: absolute;
  top: 0.7em;
  left: 0;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #42b983;
}

.charter-table-wrap {
  margin: 0.6rem 0 1rem;
  overflow-x: auto;
  border: 1px solid #e2e8f0;
  border-radius: 14px;
  background: #ffffff;
}

.charter-table {
  display: table;
  width: 100%;
  min-width: 860px;
  margin: 0;
  border: 0;
  border-collapse: collapse;
  font-size: 14px;
}

.charter-table thead th {
  padding: 12px 18px;
  border: 0;
  background: linear-gradient(90deg, rgba(66, 185, 131, 0.12) 0%, rgba(248, 250, 252, 1) 100%);
  color: #0f766e;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 2px;
  text-align: left;
  text-transform: uppercase;
  white-space: nowrap;
}

.charter-table tbody td {
  padding: 14px 18px;
  border: 0;
  border-top: 1px solid #f1f5f9;
  color: #475569;
  line-height: 1.75;
  vertical-align: top;
}

.charter-table tbody td:first-child {
  color: #1e293b;
  font-weight: 700;
  white-space: nowrap;
}

.charter-doc-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 20px;
  margin: 2rem 0;
  padding: 26px 32px;
  border-radius: 18px;
  border: 1px solid #e5e7eb;
  background: #ffffff;
  box-shadow: 0 40px 70px -50px rgba(15, 23, 42, 0.9);
}

.charter-doc-info {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.charter-doc-label {
  text-transform: uppercase;
  letter-spacing: 7px;
  font-size: 10px;
  color: #94a3b8;
}

.charter-doc-text {
  margin: 0;
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.charter-doc-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 12px;
  margin: 0.6rem 0 1rem;
}

.charter-doc-link {
  display: inline-flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 20px;
  border-radius: 999px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  color: #1e293b !important;
  font-weight: 600;
  text-decoration: none !important;
  box-shadow: 0 16px 40px -30px rgba(15, 23, 42, 0.9);
  transition: all 0.25s ease;
}

.charter-doc-link:hover {
  border-color: rgba(66, 185, 131, 0.9);
  color: #0f766e !important;
  box-shadow: 0 24px 60px -28px rgba(66, 185, 131, 0.4);
}

.charter-doc-link svg {
  width: 18px;
  height: 18px;
}

@media (max-width: 640px) {
  .charter-card-content {
    padding: 22px;
  }

  .charter-title {
    font-size: 20px;
  }

  h1.charter-title-lg {
    font-size: 24px;
  }

  .charter-table {
    min-width: 760px;
  }

  .charter-tasks li {
    flex-direction: column;
    gap: 4px;
  }

  .charter-owner {
    align-self: flex-start;
  }

  .charter-doc-card {
    padding: 22px;
  }
}

/* ---------- White page background ---------- */
html,
body,
.markdown-body {
  background: #ffffff !important;
  color-scheme: light !important;
}

.markdown-body {
  color: #1f2937;
}

.charter-card {
  position: relative;
  border-radius: 18px;
  overflow: hidden;
  background: radial-gradient(circle at top, rgba(66, 185, 131, 0.14), transparent 55%), linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e5e7eb;
  box-shadow: 0 40px 70px -50px rgba(15, 23, 42, 0.9);
  margin: 2rem 0;
}

.charter-card-content {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 32px;
}

.charter-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 18px;
}

.charter-title-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.charter-subtitle {
  text-transform: uppercase;
  letter-spacing: 7px;
  font-size: 10px;
  color: #94a3b8;
}

h1.charter-title,
h2.charter-title {
  margin: 0;
  padding-bottom: 0;
  border-bottom: 0;
  font-size: 24px;
  font-weight: 700;
  line-height: 1.25;
  color: #0f172a;
}

h1.charter-title-lg {
  font-size: 30px;
}

.charter-index {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  width: 48px;
  height: 48px;
  border-radius: 14px;
  background: linear-gradient(135deg, #42b983 0%, #527d7a 100%);
  color: #ffffff;
  font-size: 15px;
  font-weight: 800;
  letter-spacing: 1px;
  box-shadow: 0 24px 50px -24px rgba(66, 185, 131, 0.95);
}

.charter-body {
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.charter-body > :first-child {
  margin-top: 0;
}

.charter-body > :last-child {
  margin-bottom: 0;
}

.charter-body p {
  margin: 0 0 0.9rem;
}

.charter-body p:last-child {
  margin-bottom: 0;
}

.charter-body ul,
.charter-body ol {
  margin: 0 0 0.9rem;
  padding-left: 1.2rem;
}

.charter-body li {
  margin-bottom: 0.4rem;
}

.charter-body li:last-child {
  margin-bottom: 0;
}

.charter-body strong {
  color: #1e293b;
}

.charter-body em {
  color: #0f766e;
  font-style: italic;
}

.charter-body a {
  color: #0f766e;
  font-weight: 600;
  text-decoration: none;
}

.charter-body a:hover {
  text-decoration: underline;
}

.charter-body h3 {
  margin: 1.2rem 0 0.6rem;
  font-size: 16px;
  font-weight: 700;
  color: #0f172a;
}

.charter-note {
  margin: 0 0 1rem;
  color: #64748b;
  font-size: 14px;
}

.charter-day + .charter-day {
  margin-top: 1.6rem;
  padding-top: 1.6rem;
  border-top: 1px solid #eef2f7;
}

.charter-day h3:first-child {
  margin-top: 0;
}

.charter-tasks {
  list-style: none;
  margin: 0.4rem 0 0.9rem;
  padding-left: 0;
}

.charter-tasks li {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 14px;
  margin: 0;
  padding: 8px 0;
  border-bottom: 1px dashed #eef2f7;
}

.charter-tasks li:last-child {
  border-bottom: 0;
}

.charter-owner {
  flex: 0 0 auto;
  padding: 2px 10px;
  border-radius: 999px;
  background: rgba(66, 185, 131, 0.1);
  border: 1px solid rgba(66, 185, 131, 0.25);
  color: #0f766e;
  font-size: 11px;
  font-weight: 700;
  white-space: nowrap;
}

.bug-state {
  display: inline-block;
  padding: 2px 10px;
  border-radius: 999px;
  font-size: 11px;
  font-weight: 700;
  white-space: nowrap;
}

.bug-state-qa {
  background: rgba(66, 185, 131, 0.1);
  border: 1px solid rgba(66, 185, 131, 0.25);
  color: #0f766e;
}

.bug-state-dev {
  background: rgba(245, 158, 11, 0.1);
  border: 1px solid rgba(245, 158, 11, 0.3);
  color: #b45309;
}

.bug-state-new {
  background: rgba(148, 163, 184, 0.12);
  border: 1px solid rgba(148, 163, 184, 0.3);
  color: #475569;
}

.charter-cell-list {
  list-style: none;
  margin: 0;
  padding-left: 0;
}

.charter-cell-list li {
  position: relative;
  margin: 0 0 4px;
  padding-left: 14px;
}

.charter-cell-list li:last-child {
  margin-bottom: 0;
}

.charter-cell-list li::before {
  content: "";
  position: absolute;
  top: 0.7em;
  left: 0;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #42b983;
}

.charter-table-wrap {
  margin: 0.6rem 0 1rem;
  overflow-x: auto;
  border: 1px solid #e2e8f0;
  border-radius: 14px;
  background: #ffffff;
}

.charter-table {
  display: table;
  width: 100%;
  min-width: 860px;
  margin: 0;
  border: 0;
  border-collapse: collapse;
  font-size: 14px;
}

.charter-table thead th {
  padding: 12px 18px;
  border: 0;
  background: linear-gradient(90deg, rgba(66, 185, 131, 0.12) 0%, rgba(248, 250, 252, 1) 100%);
  color: #0f766e;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 2px;
  text-align: left;
  text-transform: uppercase;
  white-space: nowrap;
}

.charter-table tbody td {
  padding: 14px 18px;
  border: 0;
  border-top: 1px solid #f1f5f9;
  color: #475569;
  line-height: 1.75;
  vertical-align: top;
}

.charter-table tbody td:first-child {
  color: #1e293b;
  font-weight: 700;
  white-space: nowrap;
}

.charter-doc-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 20px;
  margin: 2rem 0;
  padding: 26px 32px;
  border-radius: 18px;
  border: 1px solid #e5e7eb;
  background: #ffffff;
  box-shadow: 0 40px 70px -50px rgba(15, 23, 42, 0.9);
}

.charter-doc-info {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.charter-doc-label {
  text-transform: uppercase;
  letter-spacing: 7px;
  font-size: 10px;
  color: #94a3b8;
}

.charter-doc-text {
  margin: 0;
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.charter-doc-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 12px;
  margin: 0.6rem 0 1rem;
}

.charter-doc-link {
  display: inline-flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 20px;
  border-radius: 999px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  color: #1e293b !important;
  font-weight: 600;
  text-decoration: none !important;
  box-shadow: 0 16px 40px -30px rgba(15, 23, 42, 0.9);
  transition: all 0.25s ease;
}

.charter-doc-link:hover {
  border-color: rgba(66, 185, 131, 0.9);
  color: #0f766e !important;
  box-shadow: 0 24px 60px -28px rgba(66, 185, 131, 0.4);
}

.charter-doc-link svg {
  width: 18px;
  height: 18px;
}

@media (max-width: 640px) {
  .charter-card-content {
    padding: 22px;
  }

  .charter-title {
    font-size: 20px;
  }

  h1.charter-title-lg {
    font-size: 24px;
  }

  .charter-table {
    min-width: 760px;
  }

  .charter-tasks li {
    flex-direction: column;
    gap: 4px;
  }

  .charter-owner {
    align-self: flex-start;
  }

  .charter-doc-card {
    padding: 22px;
  }
}

.wil-inline-docs {
  margin: 3rem 0 1rem;
}

.wil-inline-heading {
  max-width: 900px;
  margin: 0 auto 2rem;
  padding: 1.2rem 1.5rem;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  background: #ffffff;
  color: #475569;
  line-height: 1.8;
}

.wil-inline-heading strong {
  color: #0f172a;
}

.wil-doc-section {
  margin: 2.5rem 0;
  padding: 1.5rem;
  border: 1px solid #e2e8f0;
  border-radius: 20px;
  background: #ffffff;
}

.wil-doc-section-label {
  display: inline-flex;
  align-items: center;
  padding: 6px 16px;
  margin-bottom: 1rem;
  border-radius: 999px;
  background: #ffffff;
  border: 1px solid rgba(66, 185, 131, 0.45);
  color: #0f766e;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 2px;
  text-transform: uppercase;
}

.wil-project-title {
  margin: 3.5rem 0 1rem;
  padding-bottom: 0.6rem;
  border-bottom: 1px solid #e2e8f0;
  font-size: 22px;
  font-weight: 800;
  color: #0f172a;
}

.wil-pdf-card {
  margin: 1.5rem 0;
  padding: 1.25rem;
  border: 1px solid #e2e8f0;
  border-radius: 18px;
  background: #ffffff;
}

.wil-pdf-head {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  margin-bottom: 1rem;
}

.wil-pdf-title {
  margin: 0;
  font-size: 16px;
  font-weight: 800;
  color: #0f172a;
}

.wil-pdf-pages {
  color: #0f766e;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 1.5px;
  text-transform: uppercase;
}

.wil-pdf-scroll {
  max-height: min(70vh, 700px);
  overflow-y: auto;
  overflow-x: hidden;
  padding: 12px;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  scrollbar-color: rgba(15, 118, 110, 0.5) #eef2f7;
  scrollbar-width: thin;
}

.wil-pdf-scroll::-webkit-scrollbar {
  width: 10px;
}

.wil-pdf-scroll::-webkit-scrollbar-track {
  background: #eef2f7;
}

.wil-pdf-scroll::-webkit-scrollbar-thumb {
  background: rgba(15, 118, 110, 0.45);
  border-radius: 999px;
}

.wil-pdf-page {
  display: block;
  width: 100%;
  height: auto;
  margin: 0 auto 12px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
}

.wil-pdf-page:last-child {
  margin-bottom: 0;
}

@media (max-width: 640px) {
  .wil-doc-section,
  .wil-pdf-card {
    padding: 0.9rem;
  }
}
</style>

<div class="wil-header">
  <div class="wil-badge">
    <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25"/></svg>
    <span>Work Integrated Learning Portfolio · 2026</span>
  </div>
</div>

<div class="wil-intro">
  <p>
    This <strong>Work Integrated Learning Portfolio</strong> documents my progress and practical experience during my Work Integrated Learning journey in 2026. It brings together the two projects that have shaped my growth as a developer: my industry placement at <strong>Full Stack</strong>, where I work on the <strong>ATKV</strong> bilingual mobile application, and the <strong>Laundry Pickup Pro</strong> entrepreneurial project, which I helped plan and build with my team.
  </p>
</div>

<div class="wil-grid">
<article class="wil-card" id="atkv">
    <div class="wil-card-content">
      <div class="wil-card-header">
        <div class="wil-card-title-group">
          <span class="wil-card-subtitle">Industry Placement</span>
          <h2 class="wil-card-title">01 · ATKV</h2>
          <p class="wil-card-lead">Afrikaanse Taal- en Kultuurvereniging</p>
        </div>
        <div class="wil-card-index">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M20.25 14.15v4.25c0 1.094-.787 2.036-1.872 2.18-2.087.277-4.216.42-6.378.42s-4.291-.143-6.378-.42c-1.085-.144-1.872-1.086-1.872-2.18v-4.25m16.5 0a2.18 2.18 0 00.75-1.661V8.706c0-1.081-.768-2.015-1.837-2.175a48.114 48.114 0 00-3.413-.387m4.5 8.006c-.194.165-.42.295-.673.38A23.978 23.978 0 0112 15.75c-2.648 0-5.195-.429-7.577-1.22a2.016 2.016 0 01-.673-.38m0 0A2.18 2.18 0 013 12.489V8.706c0-1.081.768-2.015 1.837-2.175a48.111 48.111 0 013.413-.387m7.5 0V5.25A2.25 2.25 0 0013.5 3h-3a2.25 2.25 0 00-2.25 2.25v.894m7.5 0a48.667 48.667 0 00-7.5 0M12 12.75h.008v.008H12v-.008z"/></svg>
        </div>
      </div>
      <div class="wil-card-meta">
        <div class="wil-meta-pill">
          <span class="wil-meta-label">Company</span>
          <span class="wil-meta-value">Full Stack</span>
        </div>
        <div class="wil-meta-pill">
          <span class="wil-meta-label">Location</span>
          <span class="wil-meta-value">Century City</span>
        </div>
        <div class="wil-meta-pill">
          <span class="wil-meta-label">Duration</span>
          <span class="wil-meta-value">17 September 2026 – Current</span>
        </div>
      </div>
      <p class="wil-card-text">
        The ATKV project forms part of my industry placement at Full Stack. I work with the team to develop and improve the application, connecting it to existing ATKV systems whilst gaining valuable hands-on experience in professional software development.
      </p>
    </div>
  </article>

<article class="wil-card" id="laundry">
    <div class="wil-card-content">
      <div class="wil-card-header">
        <div class="wil-card-title-group">
          <span class="wil-card-subtitle">Entrepreneurial WIL Project</span>
          <h2 class="wil-card-title">02 · Laundry Pickup Pro</h2>
          <p class="wil-card-lead">Smart Laundry Collection &amp; Delivery</p>
        </div>
        <div class="wil-card-index">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M9.568 3H5.25A2.25 2.25 0 003 5.25v4.318c0 .597.237 1.17.659 1.591l9.581 9.581c.699.699 1.78.872 2.607.33a18.095 18.095 0 005.223-5.223c.542-.827.369-1.908-.33-2.607L11.16 3.66A2.25 2.25 0 009.568 3z"/><path stroke-linecap="round" stroke-linejoin="round" d="M6 6h.008v.008H6V6z"/></svg>
        </div>
      </div>
      <div class="wil-card-meta">
        <div class="wil-meta-pill">
          <span class="wil-meta-label">Duration</span>
          <span class="wil-meta-value">1 July 2026 – 16 September 2026</span>
        </div>
      </div>
      <p class="wil-card-text">
        Laundry Pickup Pro was developed to make laundry collection and delivery easier for customers in <strong>Maitland</strong>, <strong>Observatory</strong> and <strong>Woodstock</strong>. I planned the database, designed wireframes, and worked with the team to deliver a practical, user-focused solution.
      </p>
    </div>
  </article>
</div>

<div class="wil-inline-docs">
  <div class="wil-inline-heading"><strong>Everything is shown on this page.</strong> All project documents and PDF pages are included below. Scroll down to read them without opening any links.</div>

<h3 class="wil-project-title">ATKV · All Documents and PDFs</h3>

<section class="wil-doc-section" id="atkv-01-agile-team-charter">
  <span class="wil-doc-section-label">ATKV · 01 · Agile Team Charter</span>
<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h1 class="charter-title charter-title-lg">Team Agile Charter ATKV</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19.128a9.38 9.38 0 002.625.372 9.337 9.337 0 004.121-.952 4.125 4.125 0 00-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 018.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0111.964-3.07M12 6.375a3.375 3.375 0 11-6.75 0 3.375 3.375 0 016.75 0zm8.25 2.25a2.625 2.625 0 11-5.25 0 2.625 2.625 0 015.25 0z"/></svg>
      </div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">1. Team Purpose &amp; Vision</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
      <p><strong>Team mission:</strong></p>
      <p>ATKV members use many separate systems for their details, payments, bookings, news and support. We are building one mobile app, in Afrikaans and English, that puts all of this in one place for ATKV members.</p>
      <p><strong>Success definition:</strong></p>
      <p>We will be successful when our final product is:</p>
      <ul>
        <li>Members can use one app to manage their profile, wallets, bookings and support requests.</li>
        <li>We deliver each phase on time and the Product Owner accepts it.</li>
        <li>The app is live in the app stores.</li>
      </ul>
      <p><strong>Product / Service:</strong></p>
      <p>A mobile app (web app that works like a phone app) for ATKV members, with:</p>
      <ul>
        <li>Member profile</li>
        <li>Two wallets: a normal wallet and a Tjieng Rewards wallet</li>
        <li>NFC armband payments at resorts</li>
        <li>News feeds for resorts, branches and culture projects</li>
        <li>Bookings and indemnity forms</li>
        <li>Support through Freshdesk</li>
      </ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">2. Team Members &amp; Roles</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
      <table class="charter-table">
        <thead>
          <tr>
            <th>Name</th>
            <th>Role</th>
            <th>Key Responsibilities</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Luke Jackson</td>
            <td>Product Owner</td>
            <td>Decides what we build first; speaks for ATKV; accepts finished work.</td>
          </tr>
          <tr>
            <td>Scott Kitsoff</td>
            <td>Agile Lead</td>
            <td>Runs the team meetings; helps remove blockers; keeps work moving.</td>
          </tr>
          <tr>
            <td>Sabelo Ceza</td>
            <td>Intern Developer</td>
            <td>The main responsibility is to build the application and connect it to the other ATKV systems and also make sure the code works perfectly.</td>
          </tr>
          <tr>
            <td>Kate Henry</td>
            <td>Developer</td>
            <td>The main responsibility is to build the application and connect it to the other ATKV systems and also make sure the code works perfectly.</td>
          </tr>
          <tr>
            <td>Andile Faku</td>
            <td>Tester</td>
            <td>Checks that the app works and finds problems early.</td>
          </tr>
          <tr>
            <td>Dephne Moloi</td>
            <td>Business Analyst</td>
            <td>Writes down what ATKV needs and what each feature must do.</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">3. Ways of Working</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
      <p><strong>How we work together day to day</strong></p>
      <h3>3.1 Agile Framework</h3>
      <ul>
        <li>Our team follows the Kanban methodology. We use a product backlog to list and prioritise tasks, and a logbook to track task progress, updates, and team contributions.</li>
      </ul>
      <h3>3.2 Ceremonies</h3>
      <table class="charter-table">
        <thead>
          <tr>
            <th>Ceremony</th>
            <th>Frequency</th>
            <th>Purpose</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Daily Stand-up</td>
            <td>Every working day, 15 Minutes</td>
            <td>All team members share what we did, what is next, and what is blocking us.</td>
          </tr>
          <tr>
            <td>Planning</td>
            <td>Once a week</td>
            <td>Prioritise and pull work from thebacklog; confirm acceptance criteriaand dependencies.</td>
          </tr>
          <tr>
            <td>Review / Demo</td>
            <td>Every 2 weeks</td>
            <td>Show working software to the Product Owner and stakeholders and collect feedback.</td>
          </tr>
          <tr>
            <td>Retrospective</td>
            <td>Every 2 weeks</td>
            <td>Reflect on what went well, challenges faced, and how the team can improve.</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">4. Working Agreements</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
      <p><strong>Rules we agree to follow as a team:</strong></p>
      <ul>
        <li>We show up prepared and on time.</li>
        <li>We respect timeboxes and deadlines.</li>
        <li>We give constructive feedback respectfully.</li>
        <li>We raise blockers early.</li>
        <li>We commit to continuous improvement.</li>
        <li>We communicate regularly through group chat or meetings.</li>
        <li>Another team member checks all work before it is added to the app.</li>
        <li>We make sure everything works in both Afrikaans and English.</li>
        <li>We check our work after completing tasks to make sure everything aligns.</li>
      </ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">5. Communication</h2>
      </div>
      <div class="charter-index">05</div>
    </div>
    <div class="charter-body">
      <p><strong>How and when we communicate:</strong></p>
      <p><strong>Primary channels:</strong></p>
      <ul>
        <li><em>Microsoft Teams</em> - which is used for regular meetings, quick updates, daily standups and when the agenda of the meeting requires screen sharing.</li>
        <li><em>WhatsApp</em> &ndash; which is to be used for urgent messages and frequent communication with one another.</li>
        <li><em>Email</em> &ndash; which can be used for formal communication, reports, and document sharing.</li>
      </ul>
      <p><strong>Response-time expectations:</strong></p>
      <p>During core hours (08:00 &ndash; 17:00, Monday - Friday), messages should be responded to within 1&ndash;2 hours.</p>
      <p><strong>Urgent messages</strong> Since we are an in-office based, if a message is urgent, you attend to it face-to-face.</p>
      <p>Non-urgent communication may have responses supplied within 12 hours after receipt.</p>
      <p><strong>Remote / hybrid norms:</strong></p>
      <ul>
        <li>Team members should be available online during core hours.</li>
        <li>Cameras on during important meetings but optional for casual check-ins.</li>
        <li>Clear status updates (e.g., available, busy, offline) must be maintained on Teams.</li>
        <li>We tell the team in advance when we are away.</li>
      </ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">6. Decision-Making</h2>
      </div>
      <div class="charter-index">06</div>
    </div>
    <div class="charter-body">
      <p><strong>How decisions are made:</strong></p>
      <ul>
        <li>Consensus</li>
        <li>Product Owner final decision</li>
      </ul>
      <p>We try to agree as a team first. If we cannot agree, the Product Owner decides.</p>
      <p>Escalation path if we&rsquo;re stuck:</p>
      <ul>
        <li>Raise it in the stand-up or with the Agile Lead.</li>
        <li>If unresolved, the Product Owner decides after hearing the team's input.</li>
        <li>If it affects time, money or the contract, the Product Owner takes it to ATKV management.</li>
      </ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">7. Definition of Done (DoD)</h2>
      </div>
      <div class="charter-index">07</div>
    </div>
    <div class="charter-body">
      <p><strong>When is work really &ldquo;done&rdquo;?</strong></p>
      <ul>
        <li>When the application is fully developed and working as intended.</li>
        <li>When the application clearly addresses the problem it was designed to solve.</li>
        <li>When the application is usable, practical, and meets user needs.</li>
        <li>When all tests have been completed successfully and the system runs without errors.</li>
        <li>When the project documentation is updated.</li>
        <li>When the Product Owner has approved the work.</li>
        <li>When the system/application is deployed to the agreed environment.</li>
        <li>When there are no critical bugs or issues found.</li>
      </ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">8. Core Values &amp; Behaviours</h2>
      </div>
      <div class="charter-index">08</div>
    </div>
    <div class="charter-body">
      <p><strong>How we treat each other</strong></p>
      <ul>
        <li><em>Respect</em> - We value every team member's input and treat ATKV stakeholders and members with courtesy.</li>
        <li><em>Transparency</em> - We communicate in an open and honest manner and we are transparent in the sharing of information. This allows us to keep all team members informed regarding decisions made and progress made.</li>
        <li><em>Accountability</em> - We are accountable for completing our tasks, meeting deadlines, and accepting/owning all our successes and failures.</li>
        <li><em>Trust</em> - We trust each other to do the work and ask for help early.</li>
        <li><em>Learning mindset</em> - We treat mistakes as learning opportunities and keep improving ourpractices.</li>
        <li><em>Collaboration</em> &ndash; We work together as a team, sharing ideas and supporting one another to achieve our project goals. We believe that combining our strengths leads to better results.</li>
      </ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">9. Risks &amp; Constraints</h2>
      </div>
      <div class="charter-index">09</div>
    </div>
    <div class="charter-body">
      <p><strong>What could impact our success?</strong></p>
      <p><strong>Known risks:</strong></p>
      <ul>
        <li>Connecting to other ATKV systems may be harder than expected.</li>
        <li>Payments and member information must be kept safe.</li>
        <li>The NFC armband may not work the same on every phone.</li>
        <li>The app stores may be slow to approve the app.</li>
        <li>Extra features from the later phase may creep into the first phase.</li>
      </ul>
      <p><strong>Dependencies:</strong></p>
      <ul>
        <li>Access to the other ATKV systems (iMIS, Freshdesk, 1Tick, payment provider).</li>
        <li>Quick feedback and decisions from ATKV.</li>
        <li>Designs ready before the developers need them.</li>
        <li>NFC armbands available for testing.</li>
      </ul>
      <p><strong>Constraints (time, budget, tools, skills):</strong></p>
      <ul>
        <li>First phase must be done in 6 to 8 months, as agreed in the contract.</li>
        <li>Budget as set in the contract.</li>
        <li>We need people with skills in app building, payments and NFC.</li>
      </ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">10. Review &amp; Improvement</h2>
      </div>
      <div class="charter-index">10</div>
    </div>
    <div class="charter-body">
      <p><strong>Keeping the charter alive:</strong></p>
      <p><strong>- Charter reviewed every:</strong></p>
      <ul>
        <li>Release</li>
        <li>Retrospective</li>
      </ul>
      <p>Our team will review and update the charter during retrospectives to ensure it remains relevant and aligned with our project progress.</p>
      <p>Last updated: 04 October 2026</p>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">11. Goals and Milestones</h2>
      </div>
      <div class="charter-index">11</div>
    </div>
    <div class="charter-body">
      <p><strong>SMART Goals</strong></p>
      <ul>
        <li>Build one easy-to-use mobile app that lets ATKV members manage their profile, use their wallets, view bookings and contact support, before the end of the 8-month V1 timeline.</li>
        <li>Make sure the app is practical and easy for members to use by keeping it simple, bilingual (Afrikaans and English), and available on phones and the web.</li>
        <li>Test the app properly before it goes live, so all features work correctly and members can find their way around easily.</li>
        <li>Complete all planned project tasks within the agreed timeline and work effectively as a team throughout the project.</li>
      </ul>
      <p><strong>Project Milestones - Features</strong></p>
      <table class="charter-table">
        <thead>
          <tr>
            <th>Milestone</th>
            <th>Description</th>
            <th>Target Date</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Foundation &amp; Member Profile</td>
            <td>Set up the app, member login and profile, and connect to the ATKV member system</td>
            <td>Months 1&ndash;2</td>
          </tr>
          <tr>
            <td>Dual Wallet System</td>
            <td>Build the normal wallet and the Tjieng Rewards wallet, with invoice payments and transaction history</td>
            <td>Months 3-4</td>
          </tr>
          <tr>
            <td>NFC Armband</td>
            <td>Link armbands to wallets and allow members to load money and pay at resorts</td>
            <td>Months 4&ndash;5</td>
          </tr>
          <tr>
            <td>Communication Platform</td>
            <td>Build news feeds for resorts, branches and culture projects, with subscriptions and notifications</td>
            <td>Months 5&ndash;6</td>
          </tr>
          <tr>
            <td>Bookings &amp; Resort Services</td>
            <td>Show current and past bookings, resort information and indemnity forms</td>
            <td>Months 6&ndash;7</td>
          </tr>
          <tr>
            <td>Support, Testing &amp; Launch</td>
            <td>Connect support requests to Freshdesk, finish testing and fix problems, then launch in the app stores</td>
            <td>Months 7&ndash;8</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>





<div class="reflection-card">
  <div class="reflection-card-content">
    <div class="reflection-header">
      <div class="reflection-title-group">
        <span class="reflection-subtitle">ATKV</span>
        <h2 class="reflection-title">Agile Team Charter – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19.128a9.38 9.38 0 002.625.372 9.337 9.337 0 004.121-.952 4.125 4.125 0 00-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 018.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0111.964-3.07M12 6.375a3.375 3.375 0 11-6.75 0 3.375 3.375 0 016.75 0zm8.25 2.25a2.625 2.625 0 11-5.25 0 2.625 2.625 0 015.25 0z"/></svg>
      </div>
    </div>
    <table class="reflection-table">
      <thead>
        <tr>
          <th>Element</th>
          <th>Reflection</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Situation</td>
          <td>I joined a team that is building a mobile app for ATKV members. When I got there, the work was already moving and the Agile Team Charter was already done. This is a real project for a real client, with a fixed timeline of 6 to 8 months, so the environment is fast. I did not have time to ease in slowly. I had to learn what the project was about and catch up with the team as quickly as I could.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to read and understand the charter and the project so that I could keep up with the team. As the Intern Developer, I am responsible for building the application, connecting it to the other ATKV systems, and making sure the code works properly. I had to learn what the app does, who it is for, and how the team works, so I could start contributing without slowing anyone down.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>I started by reading the charter carefully, because it was the quickest way to understand the project and the team. It explained the purpose of the app, what ATKV members need from it, and what has to be delivered in each phase. I then went through the milestones and risks to see where the project was heading and what could go wrong.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>Reading the charter helped me settle into the team much faster. I understood what was expected of me, and the rest of the team knew what to expect from me. I did not have to guess how things were done, which saved time for me and for the team. It also helped me stay professional, which matters on an industry placement where I am representing myself to a real client.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
</section>

<div class="wil-pdf-card">
  <div class="wil-pdf-head">
    <p class="wil-pdf-title">ATKV · Agile Team Charter</p>
    <span class="wil-pdf-pages">Scroll inside the document</span>
  </div>
  <div class="wil-pdf-scroll" tabindex="0">
    <img class="wil-pdf-page" src="./assets/pdf-pages/atkv-agile-team-charter/page-01.jpg" alt="ATKV · Agile Team Charter - page 1" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/atkv-agile-team-charter/page-02.jpg" alt="ATKV · Agile Team Charter - page 2" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/atkv-agile-team-charter/page-03.jpg" alt="ATKV · Agile Team Charter - page 3" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/atkv-agile-team-charter/page-04.jpg" alt="ATKV · Agile Team Charter - page 4" loading="lazy">
  </div>
</div>

<section class="wil-doc-section" id="atkv-02-user-stories-and-tasks">
  <span class="wil-doc-section-label">ATKV · 02 · User Stories and Tasks</span>
<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h1 class="charter-title charter-title-lg">User Stories and Tasks</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h3.75M9 15h3.75M9 18h3.75m3 .75H18a2.25 2.25 0 002.25-2.25V6.108c0-1.135-.845-2.098-1.976-2.192a48.424 48.424 0 00-1.123-.08m-5.801 0c-.065.21-.1.433-.1.664 0 .414.336.75.75.75h4.5a.75.75 0 00.75-.75 2.25 2.25 0 00-.1-.664m-5.8 0A2.251 2.251 0 0113.5 2.25H15c1.012 0 1.867.668 2.15 1.586m-5.8 0c-.376.023-.75.05-1.124.08C9.095 4.01 8.25 4.973 8.25 6.108V8.25m0 0H4.875c-.621 0-1.125.504-1.125 1.125v11.25c0 .621.504 1.125 1.125 1.125h9.75c.621 0 1.125-.504 1.125-1.125V9.375c0-.621-.504-1.125-1.125-1.125H8.25zM6.75 12h.008v.008H6.75V12zm0 3h.008v.008H6.75V15zm0 3h.008v.008H6.75V18z"/></svg>
      </div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Sprint 1</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Bilingual Content Management</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to create content in English and Afrikaans so that members can read content in their chosen language.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Create English and Afrikaans content fields</span></li>
<li><span>Add a language switch for administrators</span></li>
<li><span>Save content in both languages</span></li>
<li><span>Validate that both languages are completed before publishing</span></li>
<li><span>Display content in the member's selected language</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Province-Based Content</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to assign content to specific provinces so that members only see information relevant to their area.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add a province selection option</span></li>
<li><span>Allow content to target one or more provinces</span></li>
<li><span>Set content to national by default</span></li>
<li><span>Save province selections with the content</span></li>
<li><span>Display content to members in the selected provinces</span></li>
<li><span>Add content tags and save them with the content</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Resort Facilities and Entertainment</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to manage resort facilities and entertainment so that members can easily see what each resort offers.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add and edit resort facilities</span></li>
<li><span>Add entertainment activities and nearby attractions</span></li>
<li><span>Add English and Afrikaans descriptions</span></li>
<li><span>Upload pictures of entertainment activities</span></li>
<li><span>Allow administrators to upload and replace PDF programmes</span></li>
<li><span>Display facilities and entertainment on the resort page</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Resort Accommodation Management</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to manage accommodation types and their details so that members can compare options and choose suitable accommodation.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add and edit accommodation types</span></li>
<li><span>Add accommodation names and descriptions in both languages</span></li>
<li><span>Set the guest capacity and starting price</span></li>
<li><span>Upload and arrange accommodation pictures</span></li>
<li><span>Mark one accommodation type as featured</span></li>
<li><span>Add amenities for each accommodation type</span></li>
<li><span>Display accommodation information in the app</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Start a Booking from the Bookings Screen</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to start a new booking from my bookings screen so that I can easily search for accommodation.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add a <code>Book a New Stay</code> button</span></li>
<li><span>Open the accommodation search screen when the button is selected</span></li>
<li><span>Allow members to start a booking without existing bookings</span></li>
<li><span>Ask members to select a resort</span></li>
<li><span>Return members to their bookings screen when they leave the search</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Sprint 2</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Sort Accommodation</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to sort accommodation by price, guest capacity, and availability so that I can find options that suit my needs.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add sorting by price</span></li>
<li><span>Add sorting by number of guests</span></li>
<li><span>Add sorting by availability</span></li>
<li><span>Keep all accommodation types visible when sorting</span></li>
<li><span>Reset the default sorting when the resort or dates change</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Display Accommodation Details</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to see the main details of each accommodation type so that I can compare options without opening every listing.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display the accommodation name</span></li>
<li><span>Show accommodation pictures</span></li>
<li><span>Display the starting price</span></li>
<li><span>Show the number of guests the accommodation can accommodate</span></li>
<li><span>Allow members to browse pictures without leaving the search results</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Show Accommodation Availability</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to see which accommodation types are available for my selected dates so that I can choose a suitable place to stay.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display all accommodation types at the selected resort</span></li>
<li><span>Check availability for the selected dates</span></li>
<li><span>Show available accommodation types</span></li>
<li><span>Mark accommodation as booked when it is unavailable for part of the stay</span></li>
<li><span>Update availability when members change their dates</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Display Current Offers</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to see current accommodation offers while searching so that I can take advantage of available deals.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Retrieve current resort offers</span></li>
<li><span>Display offers in the accommodation search</span></li>
<li><span>Keep offers consistent with ATKV's other booking channels</span></li>
<li><span>Hide offers that have expired</span></li>
<li><span>Allow members to sort, filter, and browse accommodation while offers are displayed</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Start a Booking from a Resort Page</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to start a booking from a resort page so that I can search the accommodation offered by that resort directly.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add a <code>Book Now</code> button to resort pages</span></li>
<li><span>Open the accommodation search screen</span></li>
<li><span>Select the resort automatically</span></li>
<li><span>Display accommodation belonging to that resort</span></li>
<li><span>Allow members to change the selected resort</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Sprint 3</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Filter Accommodation by Resort and Dates</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to filter accommodation by resort and travel dates so that I can find suitable options for my stay.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add a resort selection field</span></li>
<li><span>Add check-in and check-out date fields</span></li>
<li><span>Set the default dates to the coming week</span></li>
<li><span>Display accommodation for the selected resort</span></li>
<li><span>Keep the search filters visible while scrolling</span></li>
<li><span>Prevent check-out dates from being on or before check-in dates</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Confirm Accommodation and Member Details</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want my selected accommodation and personal details to appear automatically during booking so that I can confirm my information without entering it again.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display the selected resort and accommodation type</span></li>
<li><span>Retrieve the member's name and identity number</span></li>
<li><span>Retrieve the member's email address and phone number</span></li>
<li><span>Link the booking to the member's account</span></li>
<li><span>Match the booking to the correct member</span></li>
<li><span>Prevent incomplete bookings from being created</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Choose Booking Dates</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to select my check-in and check-out dates so that I can book accommodation for my intended stay.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add check-in and check-out date selection</span></li>
<li><span>Check accommodation availability for the chosen dates</span></li>
<li><span>Prevent bookings for unavailable dates</span></li>
<li><span>Prevent check-out dates from being on or before check-in dates</span></li>
<li><span>Prevent members from selecting dates in the past</span></li>
<li><span>Display clear messages when dates cannot be accepted</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Restaurant Menus and Promotions</h3>
<p><strong>User Story</strong></p>
<p>As a guest, I want to view restaurant menus and special-event promotions on a resort page so that I know what food and events are available.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add a restaurant section to the resort page</span></li>
<li><span>Upload standard restaurant menus</span></li>
<li><span>Upload special-occasion menus</span></li>
<li><span>Add promotional images for restaurant events</span></li>
<li><span>Support English and Afrikaans content</span></li>
<li><span>Display the restaurant section when restaurant content is available</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Manage Daily Game Content</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to add game content for specific days so that daily games can continue without requiring a new software release.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add game content for a selected day</span></li>
<li><span>Allow content to be added for multiple days</span></li>
<li><span>Check whether content already exists for a day</span></li>
<li><span>Ask for confirmation before replacing existing content</span></li>
<li><span>Prevent changes to content for rounds that have already been played</span></li>
<li><span>Display which days have content available</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 6: Open a Project Season</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to open a season for a project so that members can enter the project during the specified period.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add an option to open a project season</span></li>
<li><span>Set the season's start and end dates</span></li>
<li><span>Allow members to enter while the season is open</span></li>
<li><span>Prevent entries when no season is open</span></li>
<li><span>Prevent two seasons from being open at the same time for one project</span></li>
<li><span>Allow a new season to be opened after the previous season closes</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 7: Set Season Requirements</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to set the requirements for a season so that members know what to submit and what fees and limits apply.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add the categories available for entry</span></li>
<li><span>Set the entry fee</span></li>
<li><span>Define what members must submit</span></li>
<li><span>Set submission length and file size limits</span></li>
<li><span>Set the season closing date</span></li>
<li><span>Display submission limits before recording or uploading</span></li>
<li><span>Prevent files that exceed the allowed size</span></li>
<li><span>Send reminders before the closing date</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 8: Close a Project Season</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to close a season so that entries can no longer be changed and are ready for judging.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add an option to close a season</span></li>
<li><span>Prevent new entries after closure</span></li>
<li><span>Prevent changes or new submissions to closed entries</span></li>
<li><span>Keep unfinished entries visible to members</span></li>
<li><span>Exclude unfinished entries from judging</span></li>
<li><span>Prevent closed seasons from being reopened</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 9: Allocate Entries to Adjudicators</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to assign entries to adjudicators so that each adjudicator can judge only the entries assigned to them.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display entries from closed seasons</span></li>
<li><span>Assign entries to adjudicators</span></li>
<li><span>Allow entry assignments to be changed when permitted</span></li>
<li><span>Remove access for adjudicators who no longer have an assignment</span></li>
<li><span>Display entries that have not yet been assigned</span></li>
<li><span>Prevent reassignment after an outcome has been recorded</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 10: View Project Entries and Progress</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to view project entries and judging progress so that I can monitor the progress of each season.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display the total number of entries</span></li>
<li><span>Group entries by category</span></li>
<li><span>Show which entries have been judged</span></li>
<li><span>Show which entries still need judging</span></li>
<li><span>Separate unfinished entries from completed entries</span></li>
<li><span>Display scores and answers for completed auto-scored games</span></li>
<li><span>Rank entrants by score where applicable</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Sprint 4</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Manage Daily Game Offers</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to update the information and pictures describing a daily game's offers so that members know what the game offers.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add wording describing the game</span></li>
<li><span>Upload a picture for the game</span></li>
<li><span>Save and display game information</span></li>
<li><span>Allow administrators to update the information without a software release</span></li>
<li><span>Hide the offer description when no content has been added</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Set the Required Playing Streak</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to set the number of consecutive days required for a playing streak so that ATKV can change the requirement without a software release.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add a setting for the required number of days</span></li>
<li><span>Save the selected streak length</span></li>
<li><span>Measure members' playing streaks against the setting</span></li>
<li><span>Allow the setting to be changed</span></li>
<li><span>Validate that the streak length is a positive whole number</span></li>
<li><span>Keep existing play records unchanged when the setting changes</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Remove Submitted Entry Material</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to remove submitted entry files after judging so that ATKV does not keep recordings and other private material longer than necessary.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Allow material to be removed for a whole season</span></li>
<li><span>Allow material to be removed from an individual entry</span></li>
<li><span>Confirm the removal before deleting files</span></li>
<li><span>Prevent removal while entries still need judging</span></li>
<li><span>Keep entry details, outcomes, and certificates</span></li>
<li><span>Inform members when their submitted material has been removed</span></li>
<li><span>Prevent deleted material from being restored</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Cancel a Project Season and Refund Payments</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to cancel a season and refund payments so that members receive their money back when ATKV cannot run the project.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add an option to cancel a season</span></li>
<li><span>Confirm the cancellation before proceeding</span></li>
<li><span>Request the reversal of invoices through iMIS</span></li>
<li><span>Refund fees already paid by members</span></li>
<li><span>Prevent cancelled entries from being judged</span></li>
<li><span>Inform members that the season was cancelled</span></li>
<li><span>Display refund information to affected members</span></li>
<li><span>Prevent cancellation after an outcome has been recorded</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Control Adjudicator Access</h3>
<p><strong>User Story</strong></p>
<p>As ATKV, I want adjudicators to access only their assigned entries so that members' private submissions are protected.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Restrict adjudicators to their assigned entries</span></li>
<li><span>Prevent direct access to entries assigned to others</span></li>
<li><span>Display a message when no entries have been assigned</span></li>
<li><span>Restrict adjudicators to the adjudication section</span></li>
<li><span>Remove access when an entry is reassigned</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 6: View and Open Submitted Entries</h3>
<p><strong>User Story</strong></p>
<p>As an adjudicator, I want to open and view an assigned entry so that I can judge it and record the outcome.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display the entry's details and category</span></li>
<li><span>Open submitted recordings in the portal</span></li>
<li><span>Allow documents and artwork to be viewed</span></li>
<li><span>Display scores and answers for auto-scored entries</span></li>
<li><span>Display the entrant's name</span></li>
<li><span>Show only the latest submitted material</span></li>
<li><span>Display the member's confirmation of category eligibility</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 7: Download Recordings for Judging</h3>
<p><strong>User Story</strong></p>
<p>As an adjudicator, I want to download an assigned recording so that I can judge it without depending on a continuous internet connection.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add an option to download assigned recordings</span></li>
<li><span>Allow adjudicators to access downloaded recordings on their devices</span></li>
<li><span>Ensure only assigned recordings can be downloaded</span></li>
<li><span>Provide the latest submitted version of a recording</span></li>
<li><span>Require adjudicators to record outcomes through the portal</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 8: Record an Entry's Outcome</h3>
<p><strong>User Story</strong></p>
<p>As an adjudicator, I want to record the outcome of an entry so that the entrant can view their result and receive their certificate.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display the outcome options for the season</span></li>
<li><span>Allow adjudicators to record an entry's result</span></li>
<li><span>Validate that all required outcome fields are completed</span></li>
<li><span>Prevent outcomes from being recorded for entries assigned to other adjudicators</span></li>
<li><span>Prevent judging while a season is still open</span></li>
<li><span>Allow corrections before judging is finalised</span></li>
<li><span>Make results and certificates available after the outcome is saved</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 9: Record Outcomes for Team Entries</h3>
<p><strong>User Story</strong></p>
<p>As an adjudicator, I want to record a separate outcome for each speaker in a team entry so that every speaker receives an individual result and certificate.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display all speakers listed in a team entry</span></li>
<li><span>Record an outcome for each speaker</span></li>
<li><span>Prevent a single outcome from being recorded for the whole team</span></li>
<li><span>Identify speakers who still need to be judged</span></li>
<li><span>Generate a separate result for each speaker</span></li>
<li><span>Provide each speaker with a certificate in their own name</span></li>
<li><span>Notify each speaker when their result and certificate are available</span></li>
</ul>

</div>
    </div>
  </div>
</div>



<div class="reflection-card">
  <div class="reflection-card-content">
    <div class="reflection-header">
      <div class="reflection-title-group">
        <span class="reflection-subtitle">ATKV</span>
        <h2 class="reflection-title">User Stories and Tasks – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h3.75M9 15h3.75M9 18h3.75m3 .75H18a2.25 2.25 0 002.25-2.25V6.108c0-1.135-.845-2.098-1.976-2.192a48.424 48.424 0 00-1.123-.08m-5.801 0c-.065.21-.1.433-.1.664 0 .414.336.75.75.75h4.5a.75.75 0 00.75-.75 2.25 2.25 0 00-.1-.664m-5.8 0A2.251 2.251 0 0113.5 2.25H15c1.012 0 1.867.668 2.15 1.586m-5.8 0c-.376.023-.75.05-1.124.08C9.095 4.01 8.25 4.973 8.25 6.108V8.25m0 0H4.875c-.621 0-1.125.504-1.125 1.125v11.25c0 .621.504 1.125 1.125 1.125h9.75c.621 0 1.125-.504 1.125-1.125V9.375c0-.621-.504-1.125-1.125-1.125H8.25zM6.75 12h.008v.008H6.75V12zm0 3h.008v.008H6.75V15zm0 3h.008v.008H6.75V18z"/></svg>
      </div>
    </div>
    <table class="reflection-table">
      <thead>
        <tr>
          <th>Element</th>
          <th>Reflection</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Situation</td>
          <td>I joined a team that is building a mobile app for ATKV members. When I got there, the work was already moving and the user stories and tasks were already defined. I needed to understand exactly what needed to be built for each feature.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to go through the user stories and break down the tasks assigned to me so I knew exactly what to implement. As the Developer, I needed to understand the user's needs to build features that meet those requirements.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>I read each user story carefully to understand the goal from the user's perspective. I then looked at the tasks listed for each story and made sure I understood them. I also asked for clarification from the Product Owner when anything was unclear before I started implementing.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>The user stories and tasks made the work much clearer. Instead of guessing what to build, I knew exactly what was expected. This helped me implement features correctly the first time and kept my work aligned with what the team and client needed.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
</section>

<section class="wil-doc-section" id="atkv-03-product-backlog">
  <span class="wil-doc-section-label">ATKV · 03 · Product Backlog</span>
<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h1 class="charter-title charter-title-lg">Product Backlog</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M8.25 6.75h12M8.25 12h12m-12 5.25h12M3.75 6.75h.007v.008H3.75V6.75zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zM3.75 12h.007v.008H3.75V12zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm-.375 5.25h.007v.008H3.75v-.008zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0z"/></svg>
      </div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Backlog Items</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<p class="charter-note">33 backlog items, ordered by delivery priority.</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Backlog ID</th>
<th>Product Backlog Item</th>
<th>Description / Tasks</th>
<th>Priority</th>
</tr>
</thead>
<tbody>
<tr>
<td>PB01 (PBI 99334)</td>
<td>A member starts a booking from their bookings screen</td>
<td>Add a Book a New Stay option, open accommodation search, allow searches without a selected resort, and support members who have no previous bookings.</td>
<td>High</td>
</tr>
<tr>
<td>PB02 (PBI 99335)</td>
<td>A member starts a booking from a resort page</td>
<td>Add a Book Now option, open accommodation search, select the resort automatically, display its accommodation, and allow members to change resorts.</td>
<td>High</td>
</tr>
<tr>
<td>PB03 (PBI 99336)</td>
<td>A member filters accommodation by resort and dates</td>
<td>Allow members to select a resort and check-in/check-out dates. Keep the selected resort when dates change, keep filters visible while scrolling, and validate the dates.</td>
<td>High</td>
</tr>
<tr>
<td>PB04 (PBI 99337)</td>
<td>A member sorts the accommodation list</td>
<td>Allow members to sort accommodation by cost, guest capacity, and availability. Keep all accommodation in the list and reset the default order when filters change.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB05 (PBI 99338)</td>
<td>Accommodation shows whether it is free for the chosen dates</td>
<td>Display all accommodation types at the selected resort, check availability for the chosen dates, show Available or Booked statuses, and update statuses when dates change.</td>
<td>High</td>
</tr>
<tr>
<td>PB06 (PBI 99339)</td>
<td>A unit type in the list shows enough to compare it</td>
<td>Display accommodation names, pictures, starting prices, and maximum guest capacity. Add a View Details option to open the full accommodation information.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB07 (PBI 99341)</td>
<td>A member sees the current offers while searching</td>
<td>Display current ATKV offers, match offers shown on other ATKV booking channels, hide expired offers, and allow members to filter, sort, and scroll while offers are displayed.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB08 (PBI 99343)</td>
<td>A member confirms the unit type and their own details</td>
<td>Display the selected accommodation and automatically load the member's name, identity number, email address, and phone number. Link the booking to the member's account and prevent incomplete bookings from being created.</td>
<td>High</td>
</tr>
<tr>
<td>PB09 (PBI 99344)</td>
<td>A member chooses the dates for their booking</td>
<td>Allow members to select check-in and check-out dates, check accommodation availability, prevent bookings for unavailable nights, and reject dates in the past.</td>
<td>High</td>
</tr>
<tr>
<td>PB10 (PBI 99407)</td>
<td>The mobile app offers no administration</td>
<td>Keep administration functions in the Admin Portal and out of the member app.</td>
<td>High</td>
</tr>
<tr>
<td>PB11 (PBI 103125)</td>
<td>As an Adjudicator, I log into ATKV Admin Portal and See What Applies to Me</td>
<td>Allow adjudicators to sign in to the Admin Portal and access only the Digi Projects and information relevant to their role.</td>
<td>High</td>
</tr>
<tr>
<td>PB12 (PBI 99413)</td>
<td>An administrator writes content in English and in Afrikaans</td>
<td>Allow administrators to write, edit, save, and publish content in English and Afrikaans. Support switching between languages and checking that required translations are provided before publishing.</td>
<td>High</td>
</tr>
<tr>
<td>PB13 (PBI 99417)</td>
<td>An administrator targets content at a province</td>
<td>Allow administrators to select one or more provinces, save province selections, support nationwide content, apply content tags, and send tags to supported publishing channels.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB14 (PBI 103111)</td>
<td>An administrator chooses the channels a piece of content is published to</td>
<td>Allow administrators to select the publishing channels for each piece of content and send the content to the selected supported channels.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB15 (PBI 103113)</td>
<td>Published news reaches the news section of the main ATKV website</td>
<td>Publish news content to the main ATKV website's news section through the selected publishing channel.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB16 (PBI 103114)</td>
<td>Resort promotions and blog posts reach the resort websites in each language</td>
<td>Publish resort promotions and blog posts to the relevant resort websites and language versions.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB17 (PBI 99423)</td>
<td>An administrator edits a resort's accommodation</td>
<td>Allow administrators to add accommodation types, names, and descriptions; set guest capacity and indicative prices; upload and order pictures; select featured accommodation; and manage amenities.</td>
<td>High</td>
</tr>
<tr>
<td>PB18 (PBI 99424)</td>
<td>An administrator edits a resort's facilities and entertainment</td>
<td>Allow administrators to add and remove facilities, manage entertainment information and nearby attractions, upload pictures, and upload or replace PDF programmes.</td>
<td>High</td>
</tr>
<tr>
<td>PB19 (PBI 101086)</td>
<td>An administrator loads the content a game runs on, against the day it is played</td>
<td>Allow administrators to load content for specific days, manage content for multiple days, check existing content, confirm replacements, prevent changes to completed game days, and view days with or without content.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB20 (PBI 101087)</td>
<td>An administrator opens a season on a project</td>
<td>Allow administrators to set season dates and open a season for entries. Support multiple seasons in the same year, prevent two seasons from being open on the same project at once, and require the necessary dates.</td>
<td>High</td>
</tr>
<tr>
<td>PB21 (PBI 101088)</td>
<td>An administrator sets what a season asks for</td>
<td>Allow administrators to set entry categories, fees, entry requirements, category limits, closing dates, and file size limits. Display requirements and limits before members record or upload entries.</td>
<td>High</td>
</tr>
<tr>
<td>PB22 (PBI 101089)</td>
<td>An administrator closes a season</td>
<td>Allow administrators to close an open season, prevent new entries and changes after closing, keep unfinished entries visible, and apply the season's closing-date rules.</td>
<td>High</td>
</tr>
<tr>
<td>PB23 (PBI 101090)</td>
<td>An administrator allocates entries to an adjudicator</td>
<td>Allow administrators to view submitted entries, select adjudicators, assign entries for marking, save allocations, and control access to allocated entries.</td>
<td>High</td>
</tr>
<tr>
<td>PB24 (PBI 101091)</td>
<td>An administrator sees what has been entered</td>
<td>Allow administrators to view submitted entries, check entry information and status, identify unfinished entries, and monitor marking progress.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB25 (PBI 101092)</td>
<td>An administrator writes what a game offers</td>
<td>Allow administrators to enter, save, display, and update game descriptions and pictures so members can understand what a daily game offers.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB26 (PBI 101093)</td>
<td>An administrator sets the length of a run that counts</td>
<td>Allow administrators to set and save the required number of consecutive days for a run and apply the configured length when measuring members' runs.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB27 (PBI 101094)</td>
<td>An administrator removes the material held against entries</td>
<td>Allow administrators to view material linked to entries, select material for removal, remove the selected files, and check that the changes are saved.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB28 (PBI 101095)</td>
<td>An administrator cancels a season and returns what was paid</td>
<td>Allow administrators to cancel a season, prevent further entries, identify affected payments, arrange refunds according to the cancellation process, and update the season status.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB29 (PBI 101098)</td>
<td>An adjudicator sees only the entries allocated to them</td>
<td>Allow adjudicators to sign in, view their allocated entries, and prevent them from accessing entries assigned to other adjudicators.</td>
<td>High</td>
</tr>
<tr>
<td>PB30 (PBI 101099)</td>
<td>An adjudicator watches or reads an entry</td>
<td>Allow adjudicators to open allocated entries, view their details, and review submitted material while preventing access to entries outside their allocation.</td>
<td>High</td>
</tr>
<tr>
<td>PB31 (PBI 101100)</td>
<td>An adjudicator takes an entry away to watch it</td>
<td>Allow adjudicators to access and download recordings for offline review while keeping each recording linked to the correct entry and restricting access to allocated entries.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB32 (PBI 101101)</td>
<td>An adjudicator records the outcome of an entry</td>
<td>Allow adjudicators to review an entry, enter and save its outcome, and make the saved result available for later viewing.</td>
<td>High</td>
</tr>
<tr>
<td>PB33 (PBI 101102)</td>
<td>An adjudicator records an outcome for each speaker in a team entry</td>
<td>Allow adjudicators to identify each speaker in a team entry, record a separate outcome for each speaker, save the outcomes against the correct people, and review the saved results.</td>
<td>High</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>



<div class="reflection-card">
  <div class="reflection-card-content">
    <div class="reflection-header">
      <div class="reflection-title-group">
        <span class="reflection-subtitle">ATKV</span>
        <h2 class="reflection-title">Product Backlog – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M8.25 6.75h12M8.25 12h12m-12 5.25h12M3.75 6.75h.007v.008H3.75V6.75zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zM3.75 12h.007v.008H3.75V12zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm-.375 5.25h.007v.008H3.75v-.008zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0z"/></svg>
      </div>
    </div>
    <table class="reflection-table">
      <thead>
        <tr>
          <th>Element</th>
          <th>Reflection</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Situation</td>
          <td>I joined a team that is building a mobile app for ATKV members. When I got there, the work was already moving and the product backlog was already written. The environment was fast, so I did not have time to drag my feet, I had to read the backlog and learn what the project was about as quickly as I could. I had to understand what was being implemented and what was the timeframe for the project.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to fully understand the product backlog so I could keep up with the team. As the Developer, I need to know what each item asks for before I can build it. I had to learn what the app does, who uses it, and which items come first. I also had to use the backlog to see the tasks that needed to be done and in which order.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>I started by reading the whole backlog from top to bottom, to get the big picture of the project. Then I went back and read each item more slowly. The descriptions were useful because they told me exactly what each item should do, so I did not have to guess or keep asking the team basic questions.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>The product backlog made it much easier for me to catch up and stay organised. I always knew what the project needed, what mattered most, and what I should work on next. It also helped me join the team's conversations with more confidence, because I knew what everyone was talking about.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
</section>

<section class="wil-doc-section" id="atkv-04-sprint-backlog">
  <span class="wil-doc-section-label">ATKV · 04 · Sprint Backlog</span>
<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h1 class="charter-title charter-title-lg">Sprint Backlog</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 12h16.5m-16.5 3.75h16.5M3.75 19.5h16.5M5.625 4.5h12.75a1.875 1.875 0 010 3.75H5.625a1.875 1.875 0 010-3.75z"/></svg>
      </div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Sprint 1</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Content and Resort Management</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB01</td>
<td>Activity 1: Writing Content in Two Languages</td>
<td>As an administrator, I want to write content in English and Afrikaans so that members can read content in their chosen language.</td>
<td><ul class="charter-cell-list"><li>Write content in English</li><li>Write content in Afrikaans</li><li>Switch between languages</li><li>Save and publish content</li><li>Validate required translations</li></ul></td>
<td><ul class="charter-cell-list"><li>Content is saved in both languages.</li><li>The administrator can identify the language being edited.</li><li>Content cannot be published if a required translation is missing.</li><li>Members see content in their selected language.</li></ul></td>
</tr>
<tr>
<td>SB02</td>
<td>Activity 2: Targeting Content by Province</td>
<td>As an administrator, I want to target content at specific provinces so that members receive relevant information.</td>
<td><ul class="charter-cell-list"><li>Select provinces for content</li><li>Save province selections</li><li>Support nationwide content</li><li>Apply content tags</li><li>Send tags to supported publishing channels</li></ul></td>
<td><ul class="charter-cell-list"><li>Content reaches members in the selected provinces.</li><li>Content without a selected province reaches the whole country.</li><li>Multiple provinces can be selected.</li><li>Tags are saved and sent to supported channels.</li></ul></td>
</tr>
<tr>
<td>SB03</td>
<td>Activity 3: Managing Resort Facilities and Entertainment</td>
<td>As an administrator, I want to manage resort facilities and entertainment so that members can see what a resort offers.</td>
<td><ul class="charter-cell-list"><li>Add and remove facilities</li><li>Add entertainment information</li><li>Add nearby attractions</li><li>Upload entertainment pictures</li><li>Upload and replace PDF programmes</li></ul></td>
<td><ul class="charter-cell-list"><li>Facilities and entertainment are displayed on the resort page.</li><li>Information is available in English and Afrikaans.</li><li>Nearby attractions show their names and descriptions.</li><li>Accepted PDF programmes can be opened or downloaded.</li></ul></td>
</tr>
<tr>
<td>SB04</td>
<td>Activity 4: Managing Resort Accommodation</td>
<td>As an administrator, I want to manage resort accommodation so that members can compare and choose suitable places to stay.</td>
<td><ul class="charter-cell-list"><li>Add accommodation types</li><li>Add names and descriptions</li><li>Set guest capacity and indicative prices</li><li>Upload and order pictures</li><li>Select featured accommodation</li><li>Manage amenities for each accommodation type</li></ul></td>
<td><ul class="charter-cell-list"><li>Accommodation details are saved and displayed correctly.</li><li>Content is available in both languages.</li><li>Pictures appear in the selected order.</li><li>Only one accommodation type is featured at a time.</li><li>Amenities are linked to the correct accommodation type.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Sprint 2</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Accommodation Search and Booking</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB05</td>
<td>Activity 5: Starting a Booking from the Bookings Screen</td>
<td>As a member, I want to start a booking from my bookings screen so that I can search for accommodation easily.</td>
<td><ul class="charter-cell-list"><li>Add a Book a New Stay option</li><li>Open the accommodation search screen</li><li>Allow searches without a selected resort</li><li>Support members with no previous bookings</li></ul></td>
<td><ul class="charter-cell-list"><li>The accommodation search screen opens when selected.</li><li>No resort is selected by default.</li><li>Accommodation is not listed until a resort is selected.</li><li>Starting or leaving a search does not create a booking.</li></ul></td>
</tr>
<tr>
<td>SB06</td>
<td>Activity 6: Sorting Accommodation</td>
<td>As a member, I want to sort accommodation so that I can compare options that meet my needs.</td>
<td><ul class="charter-cell-list"><li>Sort by cost</li><li>Sort by guest capacity</li><li>Sort by availability</li><li>Reset sorting when search filters change</li></ul></td>
<td><ul class="charter-cell-list"><li>Accommodation is initially sorted from most expensive to least expensive.</li><li>Members can sort by guest capacity and availability.</li><li>Sorting does not remove accommodation from the list.</li><li>Changing the resort or dates resets the default order.</li></ul></td>
</tr>
<tr>
<td>SB07</td>
<td>Activity 7: Displaying Accommodation Details in Search Results</td>
<td>As a member, I want to see important accommodation details in the search results so that I can compare options easily.</td>
<td><ul class="charter-cell-list"><li>Display accommodation names</li><li>Show accommodation pictures</li><li>Display starting prices</li><li>Show maximum guest capacity</li><li>Add a View Details option</li></ul></td>
<td><ul class="charter-cell-list"><li>Each accommodation type displays its name and pictures.</li><li>Prices are shown as starting prices.</li><li>Maximum guest capacity is displayed.</li><li>Members can open the full accommodation details.</li></ul></td>
</tr>
<tr>
<td>SB08</td>
<td>Activity 8: Showing Accommodation Availability</td>
<td>As a member, I want to see which accommodation is available for my dates so that I can choose a suitable stay.</td>
<td><ul class="charter-cell-list"><li>Display all accommodation types at a resort</li><li>Check availability for selected dates</li><li>Show Available or Booked statuses</li><li>Update statuses when dates change</li></ul></td>
<td><ul class="charter-cell-list"><li>All accommodation types are displayed, including unavailable ones.</li><li>Accommodation is marked Available if a suitable unit is free for the full stay.</li><li>Accommodation is marked Booked if it is unavailable for part of the stay.</li><li>Changing dates updates availability.</li></ul></td>
</tr>
<tr>
<td>SB09</td>
<td>Activity 9: Displaying Current Offers</td>
<td>As a member, I want to see current offers while searching for accommodation so that I can find available deals.</td>
<td><ul class="charter-cell-list"><li>Display current resort offers</li><li>Match offers shown on other ATKV booking channels</li><li>Hide expired offers</li><li>Allow sorting, filtering, and scrolling while offers are displayed</li></ul></td>
<td><ul class="charter-cell-list"><li>Current offers are displayed during searches.</li><li>Offers match those available on other ATKV channels.</li><li>Expired offers are not displayed.</li><li>Offers do not prevent members from using the search features.</li></ul></td>
</tr>
<tr>
<td>SB10</td>
<td>Activity 10: Starting a Booking from a Resort Page</td>
<td>As a member, I want to book directly from a resort page so that I can search that resort's accommodation quickly.</td>
<td><ul class="charter-cell-list"><li>Add a Book Now option</li><li>Open accommodation search</li><li>Select the resort automatically</li><li>Display accommodation for that resort</li><li>Allow the member to change resorts</li></ul></td>
<td><ul class="charter-cell-list"><li>The accommodation search screen opens from the resort page.</li><li>The resort the member came from is already selected.</li><li>Only accommodation from that resort is initially displayed.</li><li>Members can select another resort.</li></ul></td>
</tr>
<tr>
<td>SB11</td>
<td>Activity 11: Filtering Accommodation by Resort and Dates</td>
<td>As a member, I want to filter accommodation by resort and dates so that I can find suitable places to stay.</td>
<td><ul class="charter-cell-list"><li>Select a resort</li><li>Set check-in and check-out dates</li><li>Keep the selected resort when dates change</li><li>Keep filters visible while scrolling</li><li>Validate the selected dates</li></ul></td>
<td><ul class="charter-cell-list"><li>Only accommodation from the selected resort is displayed.</li><li>Default dates are set according to the defined booking rules.</li><li>Changing dates keeps the selected resort.</li><li>Filters remain visible while scrolling.</li><li>Check-out must be after check-in.</li></ul></td>
</tr>
<tr>
<td>SB12</td>
<td>Activity 12: Confirming Accommodation and Member Details</td>
<td>As a member, I want my selected accommodation and personal details to appear automatically so that I can review them before booking.</td>
<td><ul class="charter-cell-list"><li>Display the selected accommodation</li><li>Load the member's personal details</li><li>Show name, identity number, email, and phone number</li><li>Link the booking to the member's account</li><li>Prevent incomplete searches from creating bookings</li></ul></td>
<td><ul class="charter-cell-list"><li>The selected accommodation and its details are displayed.</li><li>The member's saved details are filled in automatically.</li><li>The booking is linked to the correct member.</li><li>Leaving before completion does not create a booking or hold a unit.</li></ul></td>
</tr>
<tr>
<td>SB13</td>
<td>Activity 13: Choosing Booking Dates</td>
<td>As a member, I want to select check-in and check-out dates so that my booking matches my planned stay.</td>
<td><ul class="charter-cell-list"><li>Select check-in date</li><li>Select check-out date</li><li>Check accommodation availability</li><li>Prevent bookings for unavailable nights</li><li>Prevent dates in the past</li></ul></td>
<td><ul class="charter-cell-list"><li>The selected dates are saved for the booking.</li><li>Unavailable nights cannot be booked.</li><li>Check-out must be after check-in.</li><li>Check-in cannot be before the current date.</li></ul></td>
</tr>
<tr>
<td>SB14</td>
<td>Activity 14: Displaying Restaurant Menus and Promotions</td>
<td>As a guest, I want to view restaurant menus and special-occasion promotions so that I know what food and events are available at a resort.</td>
<td><ul class="charter-cell-list"><li>Add a restaurant section to the resort page</li><li>Upload standard menus</li><li>Upload special-occasion menus</li><li>Add promotional images</li><li>Display available restaurant content</li></ul></td>
<td><ul class="charter-cell-list"><li>Saved menus are displayed in the restaurant section.</li><li>Promotional images are shown to members.</li><li>A restaurant section is hidden when no restaurant content exists.</li><li>Booking restaurant tables or dinners is not included in this task.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Sprint 3</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Game Content and Season Management</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB15</td>
<td>Activity 15: Managing Daily Game Content</td>
<td>As an administrator, I want to load game content for specific days so that players receive the correct content without requiring a new software release.</td>
<td><ul class="charter-cell-list"><li>Add content for a specific day</li><li>Load content for several days</li><li>Check for existing content</li><li>Confirm content replacement</li><li>Prevent changes to completed game days</li><li>Display days with and without content</li></ul></td>
<td><ul class="charter-cell-list"><li>Content is saved against the correct day.</li><li>Each day has its own content.</li><li>Existing content is replaced only after confirmation.</li><li>Content for days already played cannot be changed.</li><li>Daily content runs without a new release.</li></ul></td>
</tr>
<tr>
<td>SB16</td>
<td>Activity 16: Opening a Season</td>
<td>As an administrator, I want to open a season for a project so that members can enter it.</td>
<td><ul class="charter-cell-list"><li>Set season dates</li><li>Open a season</li><li>Allow members to enter an open season</li><li>Prevent entry when no season is open</li><li>Support multiple seasons in the same year</li></ul></td>
<td><ul class="charter-cell-list"><li>Members can enter an open season.</li><li>Members cannot enter when no season is open.</li><li>A new season can be opened after the previous season closes.</li><li>Two seasons cannot be open on the same project at the same time.</li><li>Required dates must be provided.</li></ul></td>
</tr>
<tr>
<td>SB17</td>
<td>Activity 17: Setting Season Requirements</td>
<td>As an administrator, I want to set the requirements for a season so that members know what is needed for their entries.</td>
<td><ul class="charter-cell-list"><li>Set entry categories</li><li>Set entry fees</li><li>Define entry requirements and limits</li><li>Set the closing date</li><li>Set file size limits</li><li>Display requirements before recording or uploading</li></ul></td>
<td><ul class="charter-cell-list"><li>Season requirements are saved against the correct season.</li><li>A season cannot open without required categories and a closing date.</li><li>Members see applicable limits before recording or uploading.</li><li>Files exceeding the allowed size are rejected before upload.</li></ul></td>
</tr>
<tr>
<td>SB18</td>
<td>Activity 18: Closing a Season</td>
<td>As an administrator, I want to close a season so that entries are finalised and ready for marking.</td>
<td><ul class="charter-cell-list"><li>Close an open season</li><li>Prevent new entries after closing</li><li>Prevent changes to submitted entries</li><li>Keep unfinished entries visible</li><li>Apply the closing date rules</li></ul></td>
<td><ul class="charter-cell-list"><li>A closed season does not accept new entries.</li><li>Members cannot pay for, edit, or replace entry material after closing.</li><li>Unpaid entries remain visible as unfinished.</li><li>Entries are not submitted for marking if they were not completed.</li></ul></td>
</tr>
<tr>
<td>SB19</td>
<td>Activity 19: Allocating Entries to Adjudicators</td>
<td>As an administrator, I want to allocate entries to adjudicators so that each entry can be reviewed by the correct person.</td>
<td><ul class="charter-cell-list"><li>View submitted entries</li><li>Select an adjudicator</li><li>Allocate entries for marking</li><li>Save allocation details</li><li>Prevent unauthorised access to entries</li></ul></td>
<td><ul class="charter-cell-list"><li>Entries can be allocated to an adjudicator.</li><li>Allocation details are saved.</li><li>Adjudicators can access entries allocated to them.</li><li>Entries are not made available to unrelated adjudicators.</li></ul></td>
</tr>
<tr>
<td>SB20</td>
<td>Activity 20: Viewing Submitted Entries</td>
<td>As an administrator, I want to view submitted entries so that I can monitor entries received for a season.</td>
<td><ul class="charter-cell-list"><li>Open the submitted entries list</li><li>View entry information</li><li>Identify submitted entries</li><li>Review entry status</li></ul></td>
<td><ul class="charter-cell-list"><li>Submitted entries are visible to the administrator.</li><li>Entry information and status are displayed correctly.</li><li>Entries can be reviewed for further processing.</li></ul></td>
</tr>
<tr>
<td>SB21</td>
<td>Activity 21: Managing Game Information</td>
<td>As an administrator, I want to describe what a game offers so that members understand the game before taking part.</td>
<td><ul class="charter-cell-list"><li>Enter game information</li><li>Save the game description</li><li>Display the information to members</li><li>Update the information when required</li></ul></td>
<td><ul class="charter-cell-list"><li>Game information is saved correctly.</li><li>Members can view the information about the game.</li><li>Updated information is displayed after saving.</li></ul></td>
</tr>
<tr>
<td>SB22</td>
<td>Activity 22: Setting the Counted Run Length</td>
<td>As an administrator, I want to set the run length that counts so that entries are assessed according to the correct limit.</td>
<td><ul class="charter-cell-list"><li>Set the required run length</li><li>Save the run length against the season or entry rules</li><li>Apply the limit when entries are reviewed</li></ul></td>
<td><ul class="charter-cell-list"><li>The run-length requirement is saved.</li><li>The correct limit is available when entries are assessed.</li><li>Entries can be checked against the configured requirement.</li></ul></td>
</tr>
<tr>
<td>SB23</td>
<td>Activity 23: Removing Material Held Against Entries</td>
<td>As an administrator, I want to remove material held against entries so that incorrect or unwanted material can be managed.</td>
<td><ul class="charter-cell-list"><li>View material linked to entries</li><li>Select material for removal</li><li>Remove the selected material</li><li>Check that the change is saved</li></ul></td>
<td><ul class="charter-cell-list"><li>Selected material is removed from the entry.</li><li>Unselected material remains unchanged.</li><li>The updated entry reflects the removal.</li></ul></td>
</tr>
<tr>
<td>SB24</td>
<td>Activity 24: Cancelling a Season and Returning Payments</td>
<td>As an administrator, I want to cancel a season and return payments so that members are handled correctly when a season cannot continue.</td>
<td><ul class="charter-cell-list"><li>Cancel a season</li><li>Prevent further entries</li><li>Identify affected payments</li><li>Return payments according to the cancellation process</li><li>Update the season status</li></ul></td>
<td><ul class="charter-cell-list"><li>The season is marked as cancelled.</li><li>Members cannot continue entering the cancelled season.</li><li>Affected payments are returned according to the defined rules.</li><li>The cancellation status is recorded.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Sprint 4</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Entry Review and Adjudication</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB25</td>
<td>Activity 25: Viewing Allocated Entries</td>
<td>As an adjudicator, I want to see only entries allocated to me so that I can focus on my assigned work.</td>
<td><ul class="charter-cell-list"><li>Sign in as an adjudicator</li><li>Retrieve allocated entries</li><li>Hide entries assigned to other adjudicators</li><li>Display the relevant entry information</li></ul></td>
<td><ul class="charter-cell-list"><li>The adjudicator sees entries allocated to them.</li><li>Entries allocated to other adjudicators are not accessible through their list.</li><li>Entry information is displayed correctly.</li></ul></td>
</tr>
<tr>
<td>SB26</td>
<td>Activity 26: Reviewing an Entry</td>
<td>As an adjudicator, I want to review an allocated entry so that I can assess the submitted work.</td>
<td><ul class="charter-cell-list"><li>Open an allocated entry</li><li>View its submitted details</li><li>Review the submitted material</li><li>Check that the entry belongs to the adjudicator's allocation</li></ul></td>
<td><ul class="charter-cell-list"><li>The adjudicator can open an allocated entry.</li><li>The entry's relevant details and material are available for review.</li><li>Entries outside the adjudicator's allocation cannot be reviewed.</li></ul></td>
</tr>
<tr>
<td>SB27</td>
<td>Activity 27: Taking a Recording Away to Watch</td>
<td>As an adjudicator, I want to take an entry recording away to watch so that I can review it when needed.</td>
<td><ul class="charter-cell-list"><li>Open the allocated recording</li><li>Access the recording for review</li><li>Support watching the recording away from the original screen</li><li>Keep the recording linked to the correct entry</li></ul></td>
<td><ul class="charter-cell-list"><li>The adjudicator can access the recording for review.</li><li>The recording remains linked to the correct entry.</li><li>Access is limited to the relevant allocated entry.</li></ul></td>
</tr>
<tr>
<td>SB28</td>
<td>Activity 28: Recording an Entry Outcome</td>
<td>As an adjudicator, I want to record the outcome of an entry so that the result of the review is saved.</td>
<td><ul class="charter-cell-list"><li>Review the entry</li><li>Enter the outcome</li><li>Save the outcome</li><li>Display the saved result</li><li>Prevent unauthorised changes</li></ul></td>
<td><ul class="charter-cell-list"><li>The outcome is saved against the correct entry.</li><li>The saved outcome can be viewed later.</li><li>The outcome is linked to the entry being reviewed.</li></ul></td>
</tr>
<tr>
<td>SB29</td>
<td>Activity 29: Recording Outcomes for Team Members</td>
<td>As an adjudicator, I want to record an outcome for each speaker in a team entry so that every speaker receives the correct result.</td>
<td><ul class="charter-cell-list"><li>Open a team entry</li><li>Identify each speaker</li><li>Record an outcome for each speaker</li><li>Save the outcomes against the correct speakers</li><li>Review saved outcomes</li></ul></td>
<td><ul class="charter-cell-list"><li>Each speaker can have an individual outcome recorded.</li><li>Outcomes are linked to the correct speakers and team entry.</li><li>Saved outcomes can be reviewed.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>



<div class="reflection-card">
  <div class="reflection-card-content">
    <div class="reflection-header">
      <div class="reflection-title-group">
        <span class="reflection-subtitle">ATKV</span>
        <h2 class="reflection-title">Sprint Backlog – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 12h16.5m-16.5 3.75h16.5M3.75 19.5h16.5M5.625 4.5h12.75a1.875 1.875 0 010 3.75H5.625a1.875 1.875 0 010-3.75z"/></svg>
      </div>
    </div>
    <table class="reflection-table">
      <thead>
        <tr>
          <th>Element</th>
          <th>Reflection</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Situation</td>
          <td>I joined a team that is building a mobile app for ATKV members. When I got there, the work was already moving and the sprint backlog was already written. In a fast-paced environment, I needed to understand the sprints and the tasks under them. At the end of each week, we had to make sure that all the tasks are done and they meet the acceptance criteria.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to use the sprint backlog to check the tasks that needed to be implemented and also check if there are any blockers that might prevent those tasks from being implemented. I also had to keep up with the team's pace, so that my work was ready when others needed it.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>I did my own research whenever we moved to a new sprint so I could fully understand what is required. I asked the Product Owner every time I had to implement a feature so that I could implement it exactly how they wanted it. I looked only at the activities in the current sprint and worked out how much time each one would need.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>The sprint backlog helped me keep pace in a fast environment. I always knew what my current focus was, so I wasted less time deciding what to do next. Checking my work against the acceptance criteria made me more careful, and it meant fewer problems were found later. It also made my progress easy to see, for me and for the team.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
</section>

<section class="wil-doc-section" id="atkv-05-agile-logbooks">
  <span class="wil-doc-section-label">ATKV · 05 · Agile Logbooks</span>
<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h1 class="charter-title charter-title-lg">Agile Logbooks</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25"/></svg>
      </div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Walkthrough</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr><th>Question</th><th>Answer</th></tr>
</thead>
<tbody>
<tr><td>What do we need to do to advance this piece of work?</td><td>Work through the prioritised ATKV product backlog, keep the Kanban board updated, attend the daily stand-up, and test every feature in both English and Afrikaans before it is added to the application.</td></tr>
<tr><td>Is anyone working on anything that is not on the board?</td><td>No. Development, testing, analysis and documentation work are all tracked on the board.</td></tr>
<tr><td>What do we need to finish as a team?</td><td>Complete the 33 backlog items and hand over a tested, bilingual application that is connected to the ATKV systems.</td></tr>
<tr><td>Are there any bottlenecks or blockers to the flow of work?</td><td>Delays in stakeholder feedback, access to ATKV systems, asynchronous iMIS responses, bilingual content sign-off, large recording uploads, and enough testing time for the booking and adjudication flows.</td></tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Week 1 – Onboarding</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Week of 14 – 20 September 2026</p>
<h3>Thursday, 17 September 2026</h3>
<p class="charter-note">Induction and First Day</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I attended the Full Stack induction, met my mentor and the ATKV team, received my laptop and account details, and was introduced to the project.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to read the project briefing and learn how the ATKV app fits into the wider ATKV systems.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>My repository access was still being approved, so I could not open the code yet and used the day to take notes instead.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 18 September 2026</h3>
<p class="charter-note">Project Briefing and Team Roles</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I went through the project briefing with Scott, met Kate, Andile and Dephne, learned who does what, and reviewed the main modules of the app: resorts, accommodation, bookings, projects, adjudication and daily games.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to set up my development environment so that I could run the app myself.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The briefing covered many ATKV business rules at once, so I kept notes and booked time with Dephne to confirm the parts I did not fully understand.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Week 2 – Setup and Cloning</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Week of 21 – 27 September 2026</p>
<h3>Monday, 21 September 2026</h3>
<p class="charter-note">Development Environment Setup</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I installed the required tools, cloned the repository, restored the project and ran the application locally for the first time.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to connect my environment to the test data and read the coding standards and branching rules.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The local build failed because a configuration file was missing from the repository, so I had to get the values from Kate before the app would start.</td>
</tr>
</tbody>
</table>
</div>
<h3>Tuesday, 22 September 2026</h3>
<p class="charter-note">ATKV Systems and iMIS Overview</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I learned how the app connects to iMIS for member details, invoices and payments, reviewed the integration points, and tested a member lookup in the test environment.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to learn the Kanban board and the team way of working before picking up work.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The test iMIS environment was slow and timed out a few times, which made the member lookups unreliable while I was learning.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 23 September 2026</h3>
<p class="charter-note">Agile Ways of Working and the Kanban Board</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I went through the Kanban board with Scott, learned how a card moves from the backlog to done, joined my first daily stand-up, and picked up my first small task.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to start on the defects the testers had logged for the existing screens.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Some older cards on the board were not labelled clearly, so Scott and I tidied them up before I could choose work with confidence.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 25 September 2026</h3>
<p class="charter-note">Bilingual Publishing Validation Bug</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I fixed the defect that allowed an article to be published with only one language completed by adding the missing validation to both save paths, and I confirmed the fix with Andile.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to fix the province filter defect next.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The content screen used two different save routes, so the validation had to be added in both before the defect could be closed.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Week 3 – Bug Fixes</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Week of 28 September – 4 October 2026</p>
<h3>Monday, 28 September 2026</h3>
<p class="charter-note">Province Content Filter Bug</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I closed the first defect of the week: national content disappeared from the member view whenever a province was selected. I corrected the filter so national items are always included and tested it with a member who has no province set.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to take the resort facility image upload defect so the admin portal could publish resort content without workarounds.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The province values stored in the database did not match the labels on the screen, so I had to map the old values before the filter behaved correctly.</td>
</tr>
</tbody>
</table>
</div>
<h3>Tuesday, 29 September 2026</h3>
<p class="charter-note">Resort Facility Image Upload Bug</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I fixed the upload defect that rejected large facility images and saved phone photos sideways by adding a size check and correcting the image orientation, and I tested uploads from a phone.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to fix the accommodation price and capacity display so resort pages showed accurate pricing.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The sideways image only appeared with photos taken on a phone, so I needed sample files from Andile before I could reproduce it.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 30 September 2026</h3>
<p class="charter-note">Accommodation Price and Capacity Display Bug</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I fixed the price and capacity display: the price now shows a per-night label and the guest capacity is hidden when the value is zero, with the wording corrected in both languages.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to fix the navigation defect on the booking search screen.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The price format in the app differed from the format used by iMIS, so I confirmed the correct ATKV format with Dephne before changing it.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 1 October 2026</h3>
<p class="charter-note">Booking Search Navigation Bug</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I fixed the navigation defect that sent members back to the home page when they left the accommodation search by restoring the return path and the filter state, and I tested it with a member who had no previous bookings.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to close the week with the accommodation availability defect.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The navigation history was being rebuilt on every render, so I had to move the state handling before the fix held.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 2 October 2026</h3>
<p class="charter-note">Accommodation Availability Bug</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I closed the week by fixing the availability check that showed a stay as available when it overlapped an existing booking, comparing the full date range and confirming the overlap cases with Andile.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to start the next week by implementing the bilingual content and resort management features from the product backlog.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The availability check only compared the check-in date, so I had to change the query and re-test every date combination.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Week 4 – Content, Resorts and Booking</h2>
      </div>
      <div class="charter-index">05</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Week of 5 – 11 October 2026</p>
<h3>Monday, 5 October 2026</h3>
<p class="charter-note">Bilingual Content Management</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I added English and Afrikaans fields for each content type, a language switch for administrators, saving both languages, a check that both languages are completed before publishing, and display in the member's selected language.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to add province-based content so that members only see information relevant to their area.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Facilities, entertainment and accommodation each needed their own bilingual fields, so I built one shared content form so the rule is applied in the same place everywhere.</td>
</tr>
</tbody>
</table>
</div>
<h3>Tuesday, 6 October 2026</h3>
<p class="charter-note">Province-Based Content</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I added a province selection, allowed content to target one or more provinces, set national as the default, saved the selection with the content, displayed content to members in the selected provinces, and added content tags.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build resort facilities and entertainment.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Existing content had no province values, so I wrote a migration that marked all of it as national before the filter was switched on.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 7 October 2026</h3>
<p class="charter-note">Resort Facilities and Entertainment</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I added and edited resort facilities, added entertainment activities and nearby attractions, added English and Afrikaans descriptions, added picture uploads, allowed administrators to upload and replace PDF programmes, and displayed the section on the resort page.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build accommodation management for each resort.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>A resort keeps one PDF programme, so a replacement had to keep the old file available until the new upload had finished.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 8 October 2026</h3>
<p class="charter-note">Resort Accommodation Management</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I added accommodation types, names and descriptions in both languages, guest capacity and starting price, picture upload and ordering, a featured type per resort, amenities for each type, and display in the app.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build the accommodation search with sorting, details and availability.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Only one accommodation type may be featured per resort, so I added a rule that clears the previous featured type when a new one is set.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 9 October 2026</h3>
<p class="charter-note">Accommodation Search, Sorting and Availability</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I added sorting by price, guests and availability, kept all types visible while sorting, reset the default sorting when the resort or dates changed, displayed the name, pictures, starting price and capacity, allowed pictures to be browsed without leaving the results, checked availability for the selected dates, marked partly booked types as booked, and updated availability when the dates changed.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue with the project-season screens next week.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Checking every date in the range for every accommodation type slowed the search down, so I cached the resort's booking calendar for the duration of a search.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Week 5 – Project Seasons and Daily Games</h2>
      </div>
      <div class="charter-index">06</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Week of 12 – 18 October 2026</p>
<h3>Monday, 12 October 2026</h3>
<p class="charter-note">Set Season Requirements</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I added entry categories, the entry fee, submission requirements, length and file size limits, the closing date, pre-upload limit messages, file size validation and closing-date reminders.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to add the close-season option and the entry locking that follows it.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Reminder scheduling needed an existing notification service, so I confirmed with Scott which ATKV channel should send the reminders.</td>
</tr>
</tbody>
</table>
</div>
<h3>Tuesday, 13 October 2026</h3>
<p class="charter-note">Close a Project Season</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I added the close-season option, blocked new entries and changes after closure, kept unfinished entries visible to members, excluded them from judging, and prevented reopening.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build the screen that allocates closed-season entries to adjudicators.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Unfinished entries had to remain visible but could not be judged, so I added a separate filter and checked it with Andile.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 14 October 2026</h3>
<p class="charter-note">Allocate Entries to Adjudicators</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I displayed closed-season entries, added assignment and reassignment, removed access when an entry was reassigned, showed unassigned entries, and blocked reassignment after an outcome was recorded.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build the project entries and judging progress view.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Removing an adjudicator's access did not take effect until their session refreshed, so I added a cache refresh and tested it with Andile.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 15 October 2026</h3>
<p class="charter-note">View Project Entries and Progress</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I displayed the total entries, grouped them by category, showed judged and pending entries, separated unfinished entries, displayed auto-scored answers and scores, and ranked entrants where applicable.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to close the week with the daily game offer content.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The ranking rule for tied scores was not defined, so Scott and Dephne confirmed the tie behaviour before I finalised the view.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 16 October 2026</h3>
<p class="charter-note">Manage Daily Game Offers</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I added the game description and picture upload, saved and displayed the information, allowed updates without a release, and hid the offer block when no content had been added.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue with the playing-streak setting next week.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Game pictures arrived in different aspect ratios, so I added a crop preview before upload.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Week 6 – Daily Games and Adjudication</h2>
      </div>
      <div class="charter-index">07</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Week of 19 – 25 October 2026</p>
<h3>Monday, 19 October 2026</h3>
<p class="charter-note">Set the Required Playing Streak</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I added the streak-length setting, saved and applied it when measuring member streaks, validated that it is a positive whole number, and kept existing play records unchanged.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build the removal of submitted entry material after judging.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Changing the setting could not be allowed to rewrite history, so I kept the stored play records immutable and applied the new value only to future measurements.</td>
</tr>
</tbody>
</table>
</div>
<h3>Tuesday, 20 October 2026</h3>
<p class="charter-note">Remove Submitted Entry Material</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I added material removal for a whole season or a single entry, a confirmation step, a block while entries still need judging, retention of entry details and certificates, member notification, and permanent deletion.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to add season cancellation and payment refunds.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Deleting large recordings took a long time and timed out the request, so I moved the deletion to a background job and confirmed completion afterwards.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 21 October 2026</h3>
<p class="charter-note">Cancel a Project Season and Refund Payments</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I added season cancellation with confirmation, requested invoice reversals through iMIS, refunded paid fees, blocked judging of cancelled entries, notified members, displayed refund information, and blocked cancellation after an outcome.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to restrict adjudicators to their assigned entries.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>iMIS processed invoice reversals asynchronously, so I added status polling and showed the member that the refund was in progress.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 22 October 2026</h3>
<p class="charter-note">Control Adjudicator Access</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I restricted adjudicators to their assigned entries, blocked direct access to other entries, added an empty-state message, limited them to the adjudication section, and removed access when entries were reassigned.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build the adjudicator entry view with recordings and documents.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Deep links could bypass the menu, so I added route guards and repeated the assignment check on the server.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 23 October 2026</h3>
<p class="charter-note">View and Open Submitted Entries</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I displayed entry details and category, opened recordings in the portal, added document and artwork viewing, showed auto-scored answers, the entrant's name, the latest submission and the category eligibility confirmation.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to support regression testing and hand over the completed project-season and adjudication features to the ATKV team.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Large video files buffered slowly in the browser, so I added a streaming viewer and a loading indicator.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Bugs I Worked On</h2>
      </div>
      <div class="charter-index">08</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Bugs I worked on during my industry placement at Full Stack, across the admin portal, member app and UAT environments.</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr><th>ID</th><th>Issue / Bug Title</th><th>State</th></tr>
</thead>
<tbody>
<tr><td>102336</td><td>Download Resort Rates – Raw XML is offered instead of a formatted file</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>105945</td><td>Android app (UAT): Browser address bar showing the UAT website address</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>106814</td><td>Admin portal: The member's view and EN/AF buttons scroll under the page</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>106765</td><td>Admin portal: The left menu scrolls with the page on Resort Admin</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>103210</td><td>UAT &amp; Toep iOS apps and UAT &amp; STG websites: You can scroll the dimmed background</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>106274</td><td>Sign-in password field shows a second eye icon in Edge after typing</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>103258</td><td>English text appears on the Oorde (Resorts) pages and resort facilities</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>105276</td><td>App: Wallet transaction-details popup does not lock the background</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>107259</td><td>Member app: The resorts page says "Seven destinations across South..."</td><td><span class="bug-state bug-state-dev">Ready for Development</span></td></tr>
<tr><td>107373</td><td>Profile &gt; Edit: The phone field "+27" box and number box are not aligned</td><td><span class="bug-state bug-state-dev">Ready for Development</span></td></tr>
<tr><td>107374</td><td>Resorts &gt; Rates: Download rates fails with "Couldn't download the rat..."</td><td><span class="bug-state bug-state-new">New</span></td></tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>



<div class="reflection-card">
  <div class="reflection-card-content">
    <div class="reflection-header">
      <div class="reflection-title-group">
        <span class="reflection-subtitle">ATKV</span>
        <h2 class="reflection-title">Agile Logbooks – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25"/></svg>
      </div>
    </div>
    <table class="reflection-table">
      <thead>
        <tr>
          <th>Element</th>
          <th>Reflection</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Situation</td>
          <td>Throughout the ATKV project, I had to keep track of my daily work, tasks completed, blockers, and contributions to the team. The logbook was used to record this consistently.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to update my logbook daily with accurate information about what I worked on, what I learned, any challenges I faced, and how I worked with the team.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>At the end of each working day, I reviewed what I had done and recorded it in the logbook. I noted the tasks I completed, any blockers I encountered, the steps I took to resolve them, and what I planned to do the next day.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>Keeping the logbook helped me stay accountable and organised. It allowed me to track my progress over time, reflect on what I was learning, and have accurate records to refer to during stand-ups and reviews. It also helped me see how much I was growing throughout the project.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
</section>

<h3 class="wil-project-title">Laundry Pickup Pro · All Documents and PDFs</h3>

<section class="wil-doc-section" id="laundry-01-agile-team-charter">
  <span class="wil-doc-section-label">LAUNDRY · 01 · Agile Team Charter</span>
<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h1 class="charter-title charter-title-lg">Team Agile Charter</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19.128a9.38 9.38 0 002.625.372 9.337 9.337 0 004.121-.952 4.125 4.125 0 00-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 018.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0111.964-3.07M12 6.375a3.375 3.375 0 11-6.75 0 3.375 3.375 0 016.75 0zm8.25 2.25a2.625 2.625 0 11-5.25 0 2.625 2.625 0 015.25 0z"/></svg>
      </div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Team Purpose &amp; Vision</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<p><strong>Why do we exist as a team?</strong></p>
<p>We exist to design and develop a solution that addresses the lack of convenient laundry access for residents in Maitland, Observatory, and Woodstock.</p>
<p><strong>Team mission</strong></p>
<p>To create a reliable and affordable laundry pick-up and drop-off service that saves time, reduces effort, and improves the daily lives of residents.</p>
<p>We are solving the problem of inconvenient and inaccessible laundry services for working adults with busy schedules, elderly residents who struggle with physical tasks, and people living in apartments without laundry facilities.</p>
<p><strong>Success definition</strong></p>
<p>We will be successful when our final product is:</p>
<ul>
<li>Fully developed and functional.</li>
<li>The solution clearly addresses the problem people are facing.</li>
<li>The system is usable, practical and meets user needs.</li>
</ul>
<p><strong>Product / Service</strong></p>
<p>We are responsible for delivering a laundry pick-up and drop-off service that includes:</p>
<ul>
<li>Booking system</li>
<li>Laundry collection and delivery process</li>
<li>Integration with laundromat owners</li>
<li>Affordable prices</li>
<li>Convenient scheduling</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Team Members &amp; Roles</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Name</th>
<th>Role</th>
<th>Key Responsibilities</th>
</tr>
</thead>
<tbody>
<tr>
<td>Imaan Achmat</td>
<td>Product Owner</td>
<td>The Product Owner comes up with the main idea, keeps the backlog organised and decides what should be done first. Their main focus is making sure that the team builds something useful that people actually need.</td>
</tr>
<tr>
<td>Sabelo Ceza</td>
<td>Agile Lead</td>
<td>The main responsibility is to keep the team organized and make sure that everyone knows what to work on. An Agile leader also leads meetings in a clear way so no one feels confused, helps solve problems when the team encounters one, and makes sure everyone stays on track and works well together.</td>
</tr>
<tr>
<td>Zacharia Dipudi</td>
<td>UI/UX Designer</td>
<td>The UI/UX Designer makes sure the app is simple and easy to use. The designer plans how users will move through the app and design screens that make sense before coding starts. The main goal is to make the navigation of the app smooth so that users do not get confused or stuck.</td>
</tr>
<tr>
<td>Charmaine Dlamini</td>
<td>Developer / Analyst / Tester</td>
<td>The main responsibility is to build the system and make sure the code works perfectly. They also help decide how things should work in a simple and proper way, tests the features of the system to make sure everything runs smoothly, and fixes any bugs when something breaks.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Ways of Working</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
<p><strong>How we work together day to day</strong></p>
<h3>3.1 Agile Framework</h3>
<ul>
<li>Our team follows the Agile methodology. We use a product backlog to list and prioritise tasks, and a logbook to track task progress, updates, and team contributions.</li>
</ul>
<h3>3.2 Ceremonies</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Ceremony</th>
<th>Frequency</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td>Daily Stand-up</td>
<td>Every working day</td>
<td>Team members share what they completed, what they are working on, and any challenges or obstacles they are facing.</td>
</tr>
<tr>
<td>Planning</td>
<td>Once a week</td>
<td>Plan upcoming tasks, assign responsibilities, and set priorities for the week</td>
</tr>
<tr>
<td>Review / Demo</td>
<td>End of each milestone or sprint</td>
<td>Show completed tasks, features and gather feedback from the team members</td>
</tr>
<tr>
<td>Retrospective</td>
<td>After each milestone or sprint</td>
<td>Reflect on what went well, challenges faced, and how the team can improve.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Working Agreements</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<p><strong>Rules we agree to follow as a team</strong></p>
<ul>
<li>We show up prepared and on time.</li>
<li>We respect timeboxes and deadlines.</li>
<li>We give constructive feedback respectfully.</li>
<li>We raise challenges early to avoid delays.</li>
<li>We commit to continuous improvement.</li>
<li>We communicate regularly through group chat or meetings.</li>
<li>We complete assigned tasks before deadlines.</li>
<li>We support each other when challenges arise.</li>
<li>We keep the project files and documentation updated.</li>
<li>We check our work after completing tasks to make sure everything aligns.</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Communication</h2>
      </div>
      <div class="charter-index">05</div>
    </div>
    <div class="charter-body">
<p><strong>How and when we communicate</strong></p>
<p><strong>Primary channels</strong></p>
<p><em>Microsoft Teams</em> - which is used for regular meetings, quick updates, daily standups and when the agenda of the meeting requires screen sharing.</p>
<p><em>WhatsApp</em> – which is to be used for urgent messages and frequent communication with one another.</p>
<p><em>Email</em> – which can be used for formal communication, reports, and document sharing.</p>
<p><strong>Response-time expectations</strong></p>
<p>During core hours (08:00 – 17:00, Monday - Friday), messages should be responded to within 1–2 hours.</p>
<p><strong>Urgent messages</strong> (those marked with an urgent label or sent via WhatsApp) must have responses given within 30 minutes after the message was sent.</p>
<p>Non-urgent communication may have responses supplied within 12 hours after receipt.</p>
<p><strong>Remote / hybrid norms</strong></p>
<ul>
<li>Team members should be available online during core hours.</li>
<li>Cameras on during important meetings but optional for casual check-ins.</li>
<li>Clear status updates (e.g., available, busy, offline) must be maintained on Teams.</li>
<li>If not available, let the team know ahead of time</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Decision-Making</h2>
      </div>
      <div class="charter-index">06</div>
    </div>
    <div class="charter-body">
<p><strong>How decisions are made</strong></p>
<ul>
<li>Consensus</li>
<li>Team vote</li>
</ul>
<p>The team will aim for consensus where possible. If an agreement cannot be reached, a majority vote will be used to make the final decision.</p>
<p>Escalation path if we’re stuck:</p>
<ul>
<li>Discuss the issues as a team</li>
<li>Revisit our project goals</li>
<li>Seek guidance from our lecturer if needed</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Definition of Done (DoD)</h2>
      </div>
      <div class="charter-index">07</div>
    </div>
    <div class="charter-body">
<p><strong>When is work really “done”?</strong></p>
<ul>
<li>When the application is fully developed and working as intended.</li>
<li>When the application clearly addresses the problem it was designed to solve.</li>
<li>When the application is usable, practical, and meets user needs.</li>
<li>When all tests have been completed successfully and the system runs without errors.</li>
<li>When the project documentation is updated.</li>
<li>When the Product Owner has approved the work.</li>
<li>When the system/application is deployed to the agreed environment.</li>
<li>When there are no critical bugs or issues found.</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Core Values &amp; Behaviours</h2>
      </div>
      <div class="charter-index">08</div>
    </div>
    <div class="charter-body">
<p><strong>How we treat each other</strong></p>
<ul>
<li><em>Respect</em> - Every team member is treated with dignity, we will listen to others’ opinions and value contributions made by everyone regardless of their role.</li>
<li><em>Transparency</em> - We communicate in an open and honest manner and we are transparent in the sharing of information. This allows us to keep all team members informed regarding decisions made and progress made.</li>
<li><em>Accountability</em> - We are accountable for completing our tasks, meeting deadlines, and accepting/owning all our successes and failures.</li>
<li><em>Trust</em> - We trust each other to perform our work, to help one another, and to provide a safe work environment for all team members so that all can confidently share ideas.</li>
<li><em>Learning mindset</em> - We remain open-minded regarding feedback from others, we will constantly strive to Improve upon the skills that we possess, and we will always look at the challenges and mistakes that we make as opportunities to learn and grow.</li>
<li><em>Collaboration</em> – We work together as a team, sharing ideas and supporting one another to achieve our project goals. We believe that combining our strengths leads to better results.</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Risks &amp; Constraints</h2>
      </div>
      <div class="charter-index">09</div>
    </div>
    <div class="charter-body">
<p><strong>What could impact our success?</strong></p>
<p><strong>Known risks</strong></p>
<ul>
<li>Team members may miss deadlines due to academic workload.</li>
<li>Miscommunication between team members may cause confusion.</li>
<li>Technical issues or bugs may delay development.</li>
<li>Team members may have conflicting schedules for meetings or collaboration.</li>
<li>Delayed tasks may affect the overall project timeline and progress.</li>
<li>Lack of user feedback could affect the quality of the final product.</li>
</ul>
<p><strong>Dependencies</strong></p>
<ul>
<li>Availability and commitment of all team members to complete assigned tasks.</li>
<li>Access to reliable internet and development tools (e.g. IDEs, GitHub, database tools).</li>
<li>Access to a working database and hosting platform for the system.</li>
<li>Timely feedback from users or test participants to improve the system.</li>
<li>Lecturer guidance and approval at different stages of the project</li>
</ul>
<p><strong>Constraints (time, budget, tools, skills)</strong></p>
<ul>
<li>Limited time due to academic schedule and other module deadlines.</li>
<li>No budget, meaning reliance on free tools and platforms.</li>
<li>Limited access to advanced development tools.</li>
<li>Varying skill levels within the team (some members are still learning certain technologies).</li>
<li>Dependence on free hosting or university resources which may have restrictions.</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Review &amp; Improvement</h2>
      </div>
      <div class="charter-index">10</div>
    </div>
    <div class="charter-body">
<p><strong>Keeping the charter alive</strong></p>
<p><strong>- Charter reviewed every</strong></p>
<ul>
<li>Retrospective</li>
</ul>
<p>Our team will review and update the charter during retrospectives to ensure it remains relevant and aligned with our project progress.</p>
<ul>
<li>Last updated: 04 July 2026</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Goals and Milestones</h2>
      </div>
      <div class="charter-index">11</div>
    </div>
    <div class="charter-body">
<p><strong>SMART Goals</strong></p>
<ul>
<li>Develop a user-friendly laundry pick-up and drop-off service platform that allows customers to book services, schedule pickups, and track orders before the end of the project timeline.</li>
<li>Ensure that our app is affordable and practical for residents by focusing on convenience and accessibility.</li>
<li>Test the app properly before deployment to make sure all features work correctly and users can navigate the system easily.</li>
<li>Complete all planned project tasks within the given project timeline and contribute effectively as a team throughout the development process.</li>
</ul>
<p><strong>Project Milestones</strong></p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Milestone</th>
<th>Description</th>
<th>Target Date</th>
</tr>
</thead>
<tbody>
<tr>
<td>Project Planning</td>
<td>Define project scope, goals, requirements, and team responsibilities</td>
<td>Week 1</td>
</tr>
<tr>
<td>Requirements Gathering</td>
<td>Conduct research and gather user and business requirements</td>
<td>Week 2</td>
</tr>
<tr>
<td>UI/UX Design</td>
<td>Create wireframes, interface designs, and user navigation flow</td>
<td>Week 3</td>
</tr>
<tr>
<td>Coding/Implementation</td>
<td>Begin developing the core system structure, screens, and basic functionality</td>
<td>Week 4</td>
</tr>
<tr>
<td>Database Design &amp; Setup</td>
<td>Design and create the database structure for customers, bookings, and deliveries</td>
<td>Week 5</td>
</tr>
<tr>
<td>System Integration</td>
<td>Perform functionality testing and resolve identified issues</td>
<td>Week 7</td>
</tr>
<tr>
<td>Testing &amp; Bug Fixing</td>
<td>Design and create the database structure for customers, bookings, and deliveries</td>
<td>Week 5</td>
</tr>
<tr>
<td>Final Review &amp; Deployment</td>
<td>Prepare final system, documentation, and presentation</td>
<td>Week 8</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Team Commitment</h2>
      </div>
      <div class="charter-index">12</div>
    </div>
    <div class="charter-body">
<p><strong>Our agreement to this charter</strong></p>
<p><strong>By working on this team, we commit to the principles and agreements outlined above</strong></p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Name</th>
<th>Signature</th>
</tr>
</thead>
<tbody>
<tr>
<td>Imaan Achmat</td>
<td>I.Achmat</td>
</tr>
<tr>
<td>Sabelo Ceza</td>
<td>S.Ceza</td>
</tr>
<tr>
<td>Charmaine Dlamini</td>
<td>C.Dlamini</td>
</tr>
<tr>
<td>Zacharia Dipudi</td>
<td>Z.Dipudi</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>





<div class="reflection-card">
  <div class="reflection-card-content">
    <div class="reflection-header">
      <div class="reflection-title-group">
        <span class="reflection-subtitle">Laundry Pickup Pro</span>
        <h2 class="reflection-title">Agile Team Charter – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19.128a9.38 9.38 0 002.625.372 9.337 9.337 0 004.121-.952 4.125 4.125 0 00-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 018.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0111.964-3.07M12 6.375a3.375 3.375 0 11-6.75 0 3.375 3.375 0 016.75 0zm8.25 2.25a2.625 2.625 0 11-5.25 0 2.625 2.625 0 015.25 0z"/></svg>
      </div>
    </div>
    <table class="reflection-table">
      <thead>
        <tr>
          <th>Element</th>
          <th>Reflection</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Situation</td>
          <td>My team and I had to create an Agile Team Charter for our Laundry Pickup Pro project. The charter helped us understand what we wanted to achieve. It also set out how we would manage our tasks, run our meetings, and work together to reach our goals as a team.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>As the Agile Lead, it was my job to help get the team organised and make sure everyone knew what they were responsible for. I also had to keep the project moving in the right direction. On top of that, we needed to agree on how we would communicate with each other and how we would handle problems when they came up.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>As the Agile Lead, I sat down with the team and we worked out who would do what. We also agreed on when we would meet and the rules we would follow when working together. For communication, we decided to use Microsoft Teams for our meetings, WhatsApp for urgent messages, and email for anything formal. We also set up a product backlog, which gave us one place to list all our tasks and decide which ones to do first.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>In the end, we had a clear plan that showed everyone what their role was. The biggest challenge was getting everyone to understand how we would tackle the work and how the application would look. We fixed this by talking it through as a team until everyone was on the same page. This made it easier to work together and stopped a lot of confusion. From this task, I learned that good communication, teamwork, and planning really matter for a project to succeed. I also learned what it means to take responsibility as an Agile Lead and how to keep the team focused on our goals.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
</section>

<div class="wil-pdf-card">
  <div class="wil-pdf-head">
    <p class="wil-pdf-title">Laundry Pickup Pro · Agile Team Charter</p>
    <span class="wil-pdf-pages">Scroll inside the document</span>
  </div>
  <div class="wil-pdf-scroll" tabindex="0">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-agile-team-charter/page-01.jpg" alt="Laundry Pickup Pro · Agile Team Charter - page 1" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-agile-team-charter/page-02.jpg" alt="Laundry Pickup Pro · Agile Team Charter - page 2" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-agile-team-charter/page-03.jpg" alt="Laundry Pickup Pro · Agile Team Charter - page 3" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-agile-team-charter/page-04.jpg" alt="Laundry Pickup Pro · Agile Team Charter - page 4" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-agile-team-charter/page-05.jpg" alt="Laundry Pickup Pro · Agile Team Charter - page 5" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-agile-team-charter/page-06.jpg" alt="Laundry Pickup Pro · Agile Team Charter - page 6" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-agile-team-charter/page-07.jpg" alt="Laundry Pickup Pro · Agile Team Charter - page 7" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-agile-team-charter/page-08.jpg" alt="Laundry Pickup Pro · Agile Team Charter - page 8" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-agile-team-charter/page-09.jpg" alt="Laundry Pickup Pro · Agile Team Charter - page 9" loading="lazy">
  </div>
</div>

<section class="wil-doc-section" id="laundry-02-user-stories-and-tasks">
  <span class="wil-doc-section-label">LAUNDRY · 02 · User Stories and Tasks</span>
<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h1 class="charter-title charter-title-lg">User Stories and Tasks</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h3.75M9 15h3.75M9 18h3.75m3 .75H18a2.25 2.25 0 002.25-2.25V6.108c0-1.135-.845-2.098-1.976-2.192a48.424 48.424 0 00-1.123-.08m-5.801 0c-.065.21-.1.433-.1.664 0 .414.336.75.75.75h4.5a.75.75 0 00.75-.75 2.25 2.25 0 00-.1-.664m-5.8 0A2.251 2.251 0 0113.5 2.25H15c1.012 0 1.867.668 2.15 1.586m-5.8 0c-.376.023-.75.05-1.124.08C9.095 4.01 8.25 4.973 8.25 6.108V8.25m0 0H4.875c-.621 0-1.125.504-1.125 1.125v11.25c0 .621.504 1.125 1.125 1.125h9.75c.621 0 1.125-.504 1.125-1.125V9.375c0-.621-.504-1.125-1.125-1.125H8.25zM6.75 12h.008v.008H6.75V12zm0 3h.008v.008H6.75V15zm0 3h.008v.008H6.75V18z"/></svg>
      </div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 1</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Problem Definition</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to clearly define the problem our service aims to solve so that we can build a solution that addresses our target customers' needs and provides value to the business.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify the problem</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Problem objectives</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Problem scope</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Identify key problem areas</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Identify target audience</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Agile Team Charter</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to create an Agile team charter so that everyone understands the project's purpose,vision,  roles, responsibilities, and team commitments.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Purpose and vision</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Core values and behaviours</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Definition of Done</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Role assignment</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Team Commitments</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Communication Plan</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to create a communication plan so that everyone knows how, when, and where we will communicate, collaborate, and share project information as a group.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify communication tools</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Document communication plan</span><span class="charter-owner">Bayise Wendy</span></li>
<li><span>Communication responsibilities</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Establish Communication Schedule</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Establish Feedback Process</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Conduct User Research</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to conduct user research so that we can understand the needs of our customers/ target market and develop a service that meets their expectations.</p>
<p><strong>Customer User Story</strong></p>
<p>As a potential customer, I want to complete a survey questionnaire so that I can share my laundry needs, preferences, and expectations to help improve the service.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Prepare research questions</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Create survey questionnaire</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Distribute survey</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Define User Requirements</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Compile research report</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Summary of Findings</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to analyze, summarize and organize the research findings so that we can identify user needs and improve our service.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify user needs</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Analyze survey responses- Charmaine Dlamini</span></li>
<li><span>Review research results</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Organize collected data</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Summarize key findings</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 2</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Competitor Analysis</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to analyse competitors and define the value proposition so that the service can compete effectively in the market.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify competitors</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Competitor Comparison</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Analyze strengths and weeknesses</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Identify market gaps</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Document findings</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Project Feasibility</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to identify the required resources, estimate project costs, and evaluate the project's feasibility so that I can determine whether the laundry pickup and drop-off service is practical, affordable, and viable to implement.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify the required resources</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Estimate product costs</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Evaluate project viability</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Document feasibility findings</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Review feasibility result</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Project Risk Analysis</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to identify and assess potential project risks so that I can develop strategies to reduce potential problems and make informed decisions.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Market risk</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Financial risk</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Operational risk</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Technical risk</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Document risk mitigation plan</span><span class="charter-owner">Charmaine Dlamini</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Marketing Strategy</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to create a marketing strategy so that more people know about our service.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Create marketing plan</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Choose marketing channels</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Set marketing budget</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Plan promotional  campaigns</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Research marketing methods and channels</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Value Proposition</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to define the value proposition so that our service stands out from competitors and attracts more customers.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Define the business unique value</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Emotional Benefit</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Functional Benefit</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Financial / Time-Saving Benefit</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Document findings</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 6: Requirements document (Functional and Non-functional)</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to define and document  the functional and non-functional requirements so that the development team understands what needs to be built.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify fuctional and non-functional requirements</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Validate all requirements</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Prioritize requirements</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Compile and review findings</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Finalize requirements document</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 3</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Work Breakdown Structure (WBS)</h3>
<p><strong>User Story</strong></p>
<p>As a project manager, I want to create a Work Breakdown Structure so that the project is organised into manageable tasks and completed efficiently.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify major project deliverables</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Identify project milestones</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Break deliverables into smaller tasks</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Categorize tasks</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Identify task dependencies</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Assign responsibilities</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Set task durations</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Review WBS</span><span class="charter-owner">Zacharia Dipudi &amp; Wendy Bayise</span></li>
<li><span>Finalize WBS</span><span class="charter-owner">Charmaine Dlamini</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Sprint Plans</h3>
<p><strong>User Story</strong></p>
<p>As a Scrum master, I want to create sprint plans so that the team clearly understands the sprint goals and the tasks to be completed.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Define sprint goals</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Create sprint backlog</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Prioritize sprint tasks</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Assess team capacity</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Review and finalize sprint plan- Wendy Bayise</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: User Stories</h3>
<p><strong>User Story</strong></p>
<p>As a project manager, I want to create user stories so that the team clearly understands the project requirements and deliverables.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify system users</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Write user stories</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Define acceptance criteria</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Review user stories</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Double check and finalise user stories</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: UML Diagrams</h3>
<p><strong>User Story</strong></p>
<p>As a software developer, I want to create UML diagrams so that I can clearly understand the system's structure and functionality before development begins.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Draw use case diagram</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Draw activity diagram</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Draw sequence diagram</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Draw class diagram</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Review and finalize UML diagrams</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Progress Report</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to review a progress report so that I can monitor the project's progress and make changes if needed.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Record sprint achievements</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Summarize completed tasks</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Identify challenges</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Document solutions</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Update project progress and finalize progress report</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 4</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Powerpoint Presentation Slides</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to prepare a business overview powerpoint presentation so that we can clearly present our business idea to the lecturer.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Gather all the required content/ information</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Create presentation slides</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Explain key features</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Review and finalise content</span><span class="charter-owner">Chramaine Dlamini</span></li>
<li><span>Finalize presentation slides</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Business Overview and Problem Statement</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to create a business overview and problem statement so that everyone understands our project and what is required.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Research business background</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Define the business overview</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Identify the problem Statement</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Identify target audience</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Review and refine content</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Presentation Delivery</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to deliver the business overview presentation so that the lecturer understands our business and provides feedback.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Assign presenters</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Schedule rehearsal</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Practice presentation</span><span class="charter-owner">Imaan and Wendy</span></li>
<li><span>Make final improvements</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Present to the lecturer</span><span class="charter-owner">Imaan and Wendy</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Presentation Update</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to update the powerpoint presentation so that we can improve it based on the lecturer's feedback.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Review presentation content</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Collect team feedback</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Update presentation slides</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Review and finalize presentation</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Presentation submission</span><span class="charter-owner">Zacharia, Charmaine, Imaan, Wendy, Sabelo</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 5</h2>
      </div>
      <div class="charter-index">05</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Trello Board Setup and Management</h3>
<p><strong>User Story</strong></p>
<p>As a Scrum Master, I want to set up and manage the Trello board so that the team can track sprint progress and manage tasks effectively.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Organize the project into clear tasks and subtasks</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Group tasks into the correct stages of the project</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Add deadlines, priorities, and task details.</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Track the progress of each task and update its status</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Review the board regularly and improve the task plan when needed</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Application features</h3>
<p><strong>User Story</strong></p>
<p>As a product owner, I want to define the application features so that the development team has a clear understanding of the functionality to implement.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Brainstorm core features</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Define feature requirements</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Features priority</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>List optional features</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Review and finalise feature list</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Low Fidelity Wireframes</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to create the application low fidelity wireframes so that the team has a clear visual representation of the system's layout and user interface before development begins.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify required application screens</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Sketch low-fidelity wireframes</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Define screen layout</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Review wireframes</span><span class="charter-owner">Imaan  Achmat</span></li>
<li><span>Update low fidelity wireframes based on team feedback- Wendy Bayise</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: High Fidelity User interface Design (UI/UX)</h3>
<p><strong>User Story</strong></p>
<p>As a UI/UX designer, I want to create a simple and attractive application high fidelity wireframe design so that users can easily use the application.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Select colour scheme, fonts and icons</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Design detailed user interface screens</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Create consistent design style</span><span class="charter-owner">Zachari Dipudi</span></li>
<li><span>Review UI designs</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Improve user experience</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 6</h2>
      </div>
      <div class="charter-index">06</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Interactive Figma Prototype</h3>
<p><strong>User Story</strong></p>
<p>As a team member, I want to create a working prototype so that we can show how the application will work and look before we start building it.</p>
<p>As a customer, I want to try a prototype of the application so that I can check if it is simple and easy to use before it is implemented.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Create clickable prototype</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Add screen interactions</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Test the prototype flow</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Collect feedback</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Improve prototype based on feedback</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Prototype Testing</h3>
<p><strong>User Story</strong></p>
<p>As a member of this team, I want to test the prototype so that we can identify and fix any usability issues before development.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Test screen navigation</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Test interactive elements</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Identify usability issues</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Collect team feedback</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Record testing results</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Prototype Demonstration</h3>
<p><strong>User Story</strong></p>
<p>As a member of this team, I want to demonstrate this prototype so that the users can review the design and provide feedback.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Prepare prototype walkthrough</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Demonstrate application features</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Explain user flow</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Gather lecturer feedback</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Record improvement suggestions</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Prototype Improvements</h3>
<p><strong>User Story</strong></p>
<p>As a member of this team, I want to improve the prototype based on feedback so that the application is ready for the next stage of development.</p>
<p>As a customer, I want an easy to use and visually appealing application so that I can complete my tasks quickly and without confusion</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Apply lecturer feedback</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Improve screen navigation</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Fix prototype issues</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Improve user experience</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Finalise prototype</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 7</h2>
      </div>
      <div class="charter-index">07</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Database Planning</h3>
<p><strong>User Story</strong></p>
<p>As a database administrator, I want to plan the database structure so that the application stores and manages data efficiently, securely, and accurately.</p>
<p>As a customer, I want my personal information and laundry orders to be stored securely so that I can trust the application with my details.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>List database tables  with attributes</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Identify entities and relationships</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Create ERD / tables</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Define primary and foreign keys</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Document database planning requirements</span><span class="charter-owner">Charmaine Dlamini</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Authentication Planning</h3>
<p><strong>User Story</strong></p>
<p>As a resident (customer), I want to log in securely so that my personal information and orders are protected.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify authentication requirement</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Define password and account security rules</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Define user roles and access levels</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Research and select  authentication method</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Review and finalize authentication plan</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Security Planning</h3>
<p><strong>User Story</strong></p>
<p>As a system analyst, I want to plan the application's security measures so that user data and system resources are protected from unauthorized access and potential security threats.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Security requirements</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Plan user account and personal data security</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Plan backup and recovery</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Plan secure payment handling</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Review and finalize security plan</span><span class="charter-owner">Charmaine Dlamini</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Database Review and Finalisation</h3>
<p><strong>User Story</strong></p>
<p>As a database administrator, I want to review and finalise the database design so that it is accurate, complete, and ready for implementation.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Review the database schema</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Review ERD/tables</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Verfity tables relationships and contraints</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Apply team feedback and make improvements</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Finalise database design</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 8</h2>
      </div>
      <div class="charter-index">08</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Project &amp; GitHub Setup</h3>
<p><strong>User Story</strong></p>
<p>As a team member, I want to set up the project and GitHub repository so that the team can collaborate efficiently and maintain version control throughout the project.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Project and GitHub Repository Creation</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Set Up Supabase Backend Integration</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Project Structure &amp; Navigation Setup</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Project Documentation</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Application Configuration &amp; Dependency Installation</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Screen Design</h3>
<p><strong>User Story</strong></p>
<p>As a software developer, I want to design the application screens so that users have a consistent, intuitive, and visually appealing interface to interact with the system.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Registration and Login  screen</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Landing screen</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>User Home screen</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Pickup &amp; Delivery Address Screen</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Profile screen</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Screen Design</h3>
<p><strong>User Story</strong></p>
<p>As a customer, I want well-designed application screens so that I can easily navigate the system and complete my laundry bookings without confusion.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Forgot password and reset screen</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Booking screen and functionality</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Order Details and Confirmation Screen</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Order history screen</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Edit profile screen</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Screen Design</h3>
<p><strong>User Story</strong></p>
<p>As a driver, I want a dashboard that displays my assigned pick-ups and deliveries so that I can efficiently manage my daily routes and update order statuses.</p>
<p>As a customer, I want to make secure payments through the application so that my payment information is protected and my booking is completed safely.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Payment Screen and functionality</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Live Order Tracking Screen and functionality</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Notifications Screen and functionality</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Help &amp; Support Screen and functionality</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Driver Dashboard</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Screen Design</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want clear and organized management screens so that I can manage customer accounts, orders, and deliveries efficiently while assisting users when needed.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Admin Dashboard</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Customer Management Screen and functionality</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Driver Management Screen and functionality</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Order Management Screen and functionality</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Navigation/Route Screen and functionality</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 9</h2>
      </div>
      <div class="charter-index">09</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Unit Testing</h3>
<p><strong>User Story</strong></p>
<p>As a software tester, I want to perform unit testing on individual application components so that defects can be identified early and each component functions correctly before integration.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Payment Testing</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Test User Authentication</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Test Database Operations</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Record test results</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Identify and Fix bugs</span><span class="charter-owner">Wendy Bayise and Imaan Achmat</span></li>
<li><span>Test Navigation Between Screens</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>User Acceptance Testing</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Test across multiple devices</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: System Testing</h3>
<p><strong>User Story</strong></p>
<p>As a tester, I want to test all the application features so that I can find and fix problems before the application is released.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Prepare Test Environment</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Create System and integration Test Cases</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Test User Authentication and Authorization</span><span class="charter-owner">Charmain Dlamini</span></li>
<li><span>Test Frontend and Supabase Integration</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Log and Fix Defects</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Database Testing</h3>
<p><strong>User Story</strong></p>
<p>As a database administrator, I want to test the database so that data is stored, retrieved, and managed accurately, securely, and efficiently.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Test Real-Time Features</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Test Data Validation</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Verify Security Policies</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Test API Endpoints</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Document Test Results</span><span class="charter-owner">Charmaine Dlamini</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Debugging</h3>
<p><strong>User Story</strong></p>
<p>As a software developer, I want to debug the application so that errors are identified and resolved, ensuring the system functions correctly and efficiently.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify Bugs</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Fix Code Issues</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Debug Database Errors</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Debug API Integration</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Update Bug Log</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Final Testing</h3>
<p><strong>User Story</strong></p>
<p>As a software tester, I want to perform final testing so that the application is fully functional, meets all requirements, and is ready for deployment.</p>
<p>As a customer, I want to use a fully tested application so that I can book, track, and manage my laundry orders without problems.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Perform End-to-End Testing</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Verify All Features</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Verify Database Operations</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Test Performance</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Perform User Acceptance Testing (UAT)</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Confirm Deployment Readiness</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Prepare Final Test Report</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 10</h2>
      </div>
      <div class="charter-index">10</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Project documentation</h3>
<p><strong>User Story</strong></p>
<p>As a software developer, I want to prepare the system documentation so that the system's architecture, functionality, and technical implementation are clearly documented for maintenance and future development.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Document system overview and project objectives</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Document the system architecture</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Document the database structure and API endpoints</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Combine the documents</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Review and finalize all project documentation</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: System deployment</h3>
<p><strong>User Story</strong></p>
<p>As a software developer, I want to deploy the system so that the application is available to users in a secure, stable, and production-ready environment.</p>
<p>As a customer, I want the application to be available online so that I can book and manage my laundry orders anytime and anywhere.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Set up the production database</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Configure security settings and environment variables</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Configure the production/server environment</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Deploy the application to the server</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Verify that the deployed system is working correctly</span><span class="charter-owner">Charmaine Dlamini</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Review and Improvement</h3>
<p><strong>User Story</strong></p>
<p>As a resident, I want to provide feedback on the application so that future improvements address my needs and enhance my experience.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Gather feedback from users</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Identify bugs and performance issues</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Implement improvements and bug fixes</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Update documentation based on the improvements</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
    </div>
  </div>
</div>





<div class="reflection-card">
  <div class="reflection-card-content">
    <div class="reflection-header">
      <div class="reflection-title-group">
        <span class="reflection-subtitle">Laundry Pickup Pro</span>
        <h2 class="reflection-title">User Stories and Tasks – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h3.75M9 15h3.75M9 18h3.75m3 .75H18a2.25 2.25 0 002.25-2.25V6.108c0-1.135-.845-2.098-1.976-2.192a48.424 48.424 0 00-1.123-.08m-5.801 0c-.065.21-.1.433-.1.664 0 .414.336.75.75.75h4.5a.75.75 0 00.75-.75 2.25 2.25 0 00-.1-.664m-5.8 0A2.251 2.251 0 0113.5 2.25H15c1.012 0 1.867.668 2.15 1.586m-5.8 0c-.376.023-.75.05-1.124.08C9.095 4.01 8.25 4.973 8.25 6.108V8.25m0 0H4.875c-.621 0-1.125.504-1.125 1.125v11.25c0 .621.504 1.125 1.125 1.125h9.75c.621 0 1.125-.504 1.125-1.125V9.375c0-.621-.504-1.125-1.125-1.125H8.25zM6.75 12h.008v.008H6.75V12zm0 3h.008v.008H6.75V15zm0 3h.008v.008H6.75V18z"/></svg>
      </div>
    </div>
    <table class="reflection-table">
      <thead>
        <tr>
          <th>Element</th>
          <th>Reflection</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Situation</td>
          <td>My team and I had to write user stories and tasks for all 10 sprints. Each day of a sprint had to have its own user story, which explained who needed what and why. Each user story also needed to have a short list of tasks assigned to every member of the team. We needed clear tasks because a big project is hard to finish if nobody knows who is doing what. We had to use those user stories and tasks to get the work done.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to use the user stories and tasks to organise my own work. I had to find the tasks with my name on them, understand what each one needed, and finish them in the right sprint and on the right day. I also had to make sure my work fitted with my teammates' tasks, because many days depended on everyone finishing their part.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>Before I started a task, I first read the user story for that day. This helped me understand what the work was for and who it was meant to help. Then I looked for the tasks with my name on them, because every task had a name next to it, I knew exactly what I was responsible for, and I did not have to guess or wait to be told. I could see how much work I had in each sprint and spread it out, instead of leaving everything to the last minute.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>The user stories and tasks made it much easier for me to stay organised. I always knew what task I had to do and when it was due. It stopped me from forgetting tasks, and it made me responsible for my own work, because my name was beside each task.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
</section>

<section class="wil-doc-section" id="laundry-03-product-backlog">
  <span class="wil-doc-section-label">LAUNDRY · 03 · Product Backlog</span>
<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h1 class="charter-title charter-title-lg">Product Backlog</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M8.25 6.75h12M8.25 12h12m-12 5.25h12M3.75 6.75h.007v.008H3.75V6.75zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zM3.75 12h.007v.008H3.75V12zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm-.375 5.25h.007v.008H3.75v-.008zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0z"/></svg>
      </div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Backlog Items</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<p class="charter-note">59 backlog items, ordered by delivery priority.</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Backlog ID</th>
<th>Product Backlog Item</th>
<th>Description / Tasks</th>
<th>Priority</th>
</tr>
</thead>
<tbody>
<tr>
<td>PB01</td>
<td>Problem Definition</td>
<td>Identify the problem, objectives, project scope, key problem areas, and target audience.</td>
<td>High</td>
</tr>
<tr>
<td>PB02</td>
<td>Agile Team Charter</td>
<td>Define the project vision, team values, roles, responsibilities, team commitments, and Definition of Done.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB03</td>
<td>Communication Plan</td>
<td>Select communication tools, document responsibilities, set communication schedules, and plan feedback.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB04</td>
<td>User Research</td>
<td>Prepare research questions, conduct research, distribute surveys, and identify user requirements.</td>
<td>High</td>
</tr>
<tr>
<td>PB05</td>
<td>Customer Survey</td>
<td>Create and distribute a survey to understand customer needs and expectations.</td>
<td>High</td>
</tr>
<tr>
<td>PB06</td>
<td>Summary of Research Findings</td>
<td>Analyse survey responses, identify customer needs, organise the data, and document findings.</td>
<td>High</td>
</tr>
<tr>
<td>PB07</td>
<td>Competitor Analysis</td>
<td>Identify competitors, compare services, analyse strengths and weaknesses, and identify market gaps.</td>
<td>High</td>
</tr>
<tr>
<td>PB08</td>
<td>Feasibility Study</td>
<td>Identify required resources and costs, assess project viability, and document the findings.</td>
<td>High</td>
</tr>
<tr>
<td>PB09</td>
<td>Risk Analysis</td>
<td>Identify market, financial, operational, and technical risks and plan mitigation strategies.</td>
<td>High</td>
</tr>
<tr>
<td>PB10</td>
<td>Marketing Strategy</td>
<td>Research marketing methods, select marketing channels, plan promotional campaigns, and estimate the budget.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB11</td>
<td>Value Proposition</td>
<td>Identify the unique value of Laundry PickUp Pro and its functional, emotional, financial, and time-saving benefits.</td>
<td>High</td>
</tr>
<tr>
<td>PB12</td>
<td>Requirements Document</td>
<td>Identify, validate, prioritise, and document functional and non-functional requirements.</td>
<td>High</td>
</tr>
<tr>
<td>PB13</td>
<td>Work Breakdown Structure (WBS)</td>
<td>Identify deliverables, milestones, tasks, dependencies, responsibilities, and task durations.</td>
<td>High</td>
</tr>
<tr>
<td>PB14</td>
<td>Sprint Planning</td>
<td>Define sprint goals, prioritise sprint backlog items, consider team capacity, and finalise sprint plans.</td>
<td>High</td>
</tr>
<tr>
<td>PB15</td>
<td>User Stories</td>
<td>Identify system users, write user stories, define acceptance criteria, and review the stories.</td>
<td>High</td>
</tr>
<tr>
<td>PB16</td>
<td>UML Diagrams</td>
<td>Create use case, activity, sequence, and class diagrams and review them.</td>
<td>High</td>
</tr>
<tr>
<td>PB17</td>
<td>Progress Report</td>
<td>Document achievements, completed tasks, challenges, solutions, and overall project progress.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB18</td>
<td>Business Presentation</td>
<td>Prepare PowerPoint slides covering the business overview, problem statement, target audience, and application features.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB19</td>
<td>Presentation Delivery and Feedback</td>
<td>Assign presenters, rehearse, present to the lecturer, collect feedback, and update the slides.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB20</td>
<td>Trello Board Setup and Management</td>
<td>Organise tasks and subtasks, add deadlines and priorities, track task status, and review progress.</td>
<td>High</td>
</tr>
<tr>
<td>PB21</td>
<td>Application Feature Planning</td>
<td>Brainstorm core application features, identify requirements, prioritise features, and document the final feature list.</td>
<td>High</td>
</tr>
<tr>
<td>PB22</td>
<td>Low-Fidelity Wireframes</td>
<td>Identify application screens, sketch layouts, review the designs, and make updates based on feedback.</td>
<td>High</td>
</tr>
<tr>
<td>PB23</td>
<td>High-Fidelity UI/UX Design</td>
<td>Design detailed screens, select colours, fonts and icons, maintain consistency, and improve usability.</td>
<td>High</td>
</tr>
<tr>
<td>PB24</td>
<td>Interactive Figma Prototype</td>
<td>Create a clickable prototype, add interactions, test navigation, and demonstrate the application flow.</td>
<td>High</td>
</tr>
<tr>
<td>PB25</td>
<td>Prototype Usability Testing</td>
<td>Test navigation and interactions, identify usability problems, collect feedback, and document results.</td>
<td>High</td>
</tr>
<tr>
<td>PB26</td>
<td>Prototype Demonstration</td>
<td>Demonstrate the prototype, explain the application flow, and collect lecturer feedback.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB27</td>
<td>Prototype Improvements</td>
<td>Apply feedback, improve navigation, fix usability issues, and finalise the prototype.</td>
<td>High</td>
</tr>
<tr>
<td>PB28</td>
<td>Database Planning</td>
<td>Identify entities, tables, attributes, relationships, primary keys, and foreign keys; create the database design.</td>
<td>High</td>
</tr>
<tr>
<td>PB29</td>
<td>Authentication Planning</td>
<td>Define authentication requirements, account rules, password requirements, user roles, and access levels.</td>
<td>High</td>
</tr>
<tr>
<td>PB30</td>
<td>Security Planning</td>
<td>Identify security requirements, plan personal data protection, backups, recovery, and secure payment handling.</td>
<td>High</td>
</tr>
<tr>
<td>PB31</td>
<td>Database Review and Finalisation</td>
<td>Review the database schema, ERD, relationships, and constraints; apply feedback and finalise the design.</td>
<td>High</td>
</tr>
<tr>
<td>PB32</td>
<td>Project and GitHub Setup</td>
<td>Create the GitHub repository, organise the project structure, configure dependencies, and plan Supabase integration.</td>
<td>High</td>
</tr>
<tr>
<td>PB33</td>
<td>Registration and Login Screens</td>
<td>Design screens that allow users to register and log in.</td>
<td>High</td>
</tr>
<tr>
<td>PB34</td>
<td>Landing Screen</td>
<td>Design the landing screen that introduces the application to users.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB35</td>
<td>Customer Home Screen</td>
<td>Design the customer home screen and its main navigation options.</td>
<td>High</td>
</tr>
<tr>
<td>PB36</td>
<td>Pickup and Delivery Address Screen</td>
<td>Design the screen for entering pickup and delivery addresses.</td>
<td>High</td>
</tr>
<tr>
<td>PB37</td>
<td>Customer Profile Management</td>
<td>Design the customer profile screen and allow profile information to be managed.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB38</td>
<td>Password Reset</td>
<td>Design the forgot-password and password-reset screens.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB39</td>
<td>Laundry Booking</td>
<td>Design the booking functionality for customers to arrange laundry pickup and delivery.</td>
<td>High</td>
</tr>
<tr>
<td>PB40</td>
<td>Order Details and Confirmation</td>
<td>Display order information and provide an order confirmation screen.</td>
<td>High</td>
</tr>
<tr>
<td>PB41</td>
<td>Order History</td>
<td>Design a screen where customers can view previous orders.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB42</td>
<td>Payment Functionality</td>
<td>Design the payment functionality and consider secure payment handling.</td>
<td>High</td>
</tr>
<tr>
<td>PB43</td>
<td>Live Order Tracking</td>
<td>Design the functionality for tracking an order's progress.</td>
<td>High</td>
</tr>
<tr>
<td>PB44</td>
<td>Notifications</td>
<td>Design notifications to communicate order updates to users.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB45</td>
<td>Help and Support</td>
<td>Design a help and support screen for users who need assistance.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB46</td>
<td>Driver Dashboard</td>
<td>Design the driver dashboard for viewing and managing assigned deliveries.</td>
<td>High</td>
</tr>
<tr>
<td>PB47</td>
<td>Admin Dashboard</td>
<td>Design the administration dashboard for managing the application.</td>
<td>High</td>
</tr>
<tr>
<td>PB48</td>
<td>Customer Management</td>
<td>Design the functionality for administrators to manage customer records.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB49</td>
<td>Driver Management</td>
<td>Design the functionality for administrators to manage driver records.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB50</td>
<td>Order Management</td>
<td>Design the functionality for administrators to manage laundry orders.</td>
<td>High</td>
</tr>
<tr>
<td>PB51</td>
<td>Navigation and Route Screen</td>
<td>Design the navigation and route screen for delivery activities.</td>
<td>High</td>
</tr>
<tr>
<td>PB52</td>
<td>Unit Testing</td>
<td>Test authentication, payment functionality, database operations, and navigation; record results and fix bugs.</td>
<td>High</td>
</tr>
<tr>
<td>PB53</td>
<td>System and Integration Testing</td>
<td>Test system functionality, authentication, authorisation, and frontend integration with Supabase.</td>
<td>High</td>
</tr>
<tr>
<td>PB54</td>
<td>Database Testing</td>
<td>Test real-time features, data validation, security policies, and API endpoints; document results.</td>
<td>High</td>
</tr>
<tr>
<td>PB55</td>
<td>Debugging</td>
<td>Identify and fix bugs, code issues, database errors, and API integration problems; maintain a bug log.</td>
<td>High</td>
</tr>
<tr>
<td>PB56</td>
<td>Final Testing</td>
<td>Conduct end-to-end testing, test all features and database operations, perform user acceptance testing, and assess deployment readiness.</td>
<td>High</td>
</tr>
<tr>
<td>PB57</td>
<td>Project Documentation</td>
<td>Document the system overview, objectives, architecture, database structure, and API endpoints; review and finalise the documentation.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB58</td>
<td>Deployment</td>
<td>Prepare the production database, configure security and environment variables, deploy the application, and verify that it works.</td>
<td>High</td>
</tr>
<tr>
<td>PB59</td>
<td>Review and Improvements</td>
<td>Collect user feedback, identify bugs and performance issues, make improvements, and update documentation.</td>
<td>Medium</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>





<div class="reflection-card">
  <div class="reflection-card-content">
    <div class="reflection-header">
      <div class="reflection-title-group">
        <span class="reflection-subtitle">Laundry Pickup Pro</span>
        <h2 class="reflection-title">Product Backlog – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M8.25 6.75h12M8.25 12h12m-12 5.25h12M3.75 6.75h.007v.008H3.75V6.75zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zM3.75 12h.007v.008H3.75V12zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm-.375 5.25h.007v.008H3.75v-.008zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0z"/></svg>
      </div>
    </div>
    <table class="reflection-table">
      <thead>
        <tr>
          <th>Element</th>
          <th>Reflection</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Situation</td>
          <td>For the Laundry Pickup Pro project, my team and I used a product backlog. It is a single list of everything the project needs. We need a product backlog because a big project is easy to get lost in. Without a product backlog, tasks get forgotten, people are unsure what to do next, and the team can waste time on the wrong things. The backlog puts the whole project in one place, so everyone can see what must be done and what matters most.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to understand how the product backlog works and use it to stay organised. I had to know what each item covered, follow the priorities, and check the backlog regularly so I always know what to work on next. I also had to make sure that important work was not left behind while I was busy with smaller things.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>I treated the backlog as my main planning tool. Before starting a task, I read its description to see exactly what it covered. This showed me what was expected, so I did not have to guess or do extra work that was not needed or required. The priorities helped me be aware of the tasks that must be done first.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>The backlog made it much easier for me to stay organised. I always knew what was done, what was next, and what mattered most. It stopped me from forgetting tasks, and it kept me from spending too much time on small things while important work was waiting. It also helped the team stay on the same page, because everyone was working from the same list. Setting priorities helped me know which tasks to do first.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
</section>

<section class="wil-doc-section" id="laundry-04-sprint-backlog">
  <span class="wil-doc-section-label">LAUNDRY · 04 · Sprint Backlog</span>
<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h1 class="charter-title charter-title-lg">Sprint Backlog</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 12h16.5m-16.5 3.75h16.5M3.75 19.5h16.5M5.625 4.5h12.75a1.875 1.875 0 010 3.75H5.625a1.875 1.875 0 010-3.75z"/></svg>
      </div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 1</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Problem Definition and Research</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB01</td>
<td>Day 1: Problem Definition</td>
<td>As a team member, I want to define the problem so that the service meets customer needs.</td>
<td><ul class="charter-cell-list"><li>Identify the problem</li><li>Define problem objectives</li><li>Define problem scope</li><li>Identify key problem areas</li><li>Identify target audience</li></ul></td>
<td><ul class="charter-cell-list"><li>The problem, objectives, scope, and key problem areas are documented.</li><li>The target audience is clearly identified.</li></ul></td>
</tr>
<tr>
<td>SB02</td>
<td>Day 2: Agile Team Charter</td>
<td>As a team member, I want to create an Agile team charter so that everyone understands the project and team responsibilities.</td>
<td><ul class="charter-cell-list"><li>Purpose and vision</li><li>Core values and behaviours</li><li>Definition of Done</li><li>Role assignment</li><li>Team commitments</li></ul></td>
<td><ul class="charter-cell-list"><li>The charter includes the project purpose, vision, values, and Definition of Done.</li><li>Team roles, responsibilities, and commitments are documented.</li></ul></td>
</tr>
<tr>
<td>SB03</td>
<td>Day 3: Communication Plan</td>
<td>As a team member, I want to create a communication plan so that the team knows how and when to communicate.</td>
<td><ul class="charter-cell-list"><li>Identify communication tools</li><li>Document communication plan</li><li>Define communication responsibilities</li><li>Establish communication schedule</li><li>Establish feedback process</li></ul></td>
<td><ul class="charter-cell-list"><li>Communication tools, responsibilities, and schedules are documented.</li><li>A process for sharing information and giving feedback is established.</li></ul></td>
</tr>
<tr>
<td>SB04</td>
<td>Day 4: Conduct User Research</td>
<td>As a team member, I want to conduct user research so that the service meets customer expectations.</td>
<td><ul class="charter-cell-list"><li>Prepare research questions</li><li>Create survey questionnaire</li><li>Distribute survey</li><li>Define user requirements</li><li>Compile research report</li></ul></td>
<td><ul class="charter-cell-list"><li>Survey questions are prepared and distributed to potential customers.</li><li>User requirements and research findings are documented.</li></ul></td>
</tr>
<tr>
<td>SB05</td>
<td>Day 5: Summary of Findings</td>
<td>As a team member, I want to analyse research findings so that we can identify customer needs.</td>
<td><ul class="charter-cell-list"><li>Identify user needs</li><li>Analyse survey responses</li><li>Review research results</li><li>Organise collected data</li><li>Summarise key findings</li></ul></td>
<td><ul class="charter-cell-list"><li>Survey responses are organised and analysed.</li><li>A summary of the main customer needs and findings is completed.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 2</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Business Analysis and Requirements</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB06</td>
<td>Day 1: Competitor Analysis</td>
<td>As a business owner, I want to analyse competitors so that the service can compete effectively.</td>
<td><ul class="charter-cell-list"><li>Identify competitors</li><li>Compare competitors</li><li>Analyse strengths and weaknesses</li><li>Identify market gaps</li><li>Document findings</li></ul></td>
<td><ul class="charter-cell-list"><li>Competitors and their strengths and weaknesses are documented.</li><li>Market gaps and opportunities are identified.</li></ul></td>
</tr>
<tr>
<td>SB07</td>
<td>Day 2: Project Feasibility</td>
<td>As a business owner, I want to assess project costs and resources so that I can determine whether the service is practical.</td>
<td><ul class="charter-cell-list"><li>Identify required resources</li><li>Estimate project costs</li><li>Evaluate project viability</li><li>Document feasibility findings</li><li>Review feasibility results</li></ul></td>
<td><ul class="charter-cell-list"><li>Required resources and estimated project costs are documented.</li><li>Feasibility findings are reviewed to assess whether the project is practical.</li></ul></td>
</tr>
<tr>
<td>SB08</td>
<td>Day 3: Project Risk Analysis</td>
<td>As a business owner, I want to identify project risks so that I can plan how to reduce them.</td>
<td><ul class="charter-cell-list"><li>Identify market risks</li><li>Identify financial risks</li><li>Identify operational risks</li><li>Identify technical risks</li><li>Document risk mitigation plan</li></ul></td>
<td><ul class="charter-cell-list"><li>Market, financial, operational, and technical risks are recorded.</li><li>A risk mitigation plan includes actions to reduce identified risks.</li></ul></td>
</tr>
<tr>
<td>SB09</td>
<td>Day 4: Marketing Strategy</td>
<td>As a business owner, I want to create a marketing strategy so that more people know about the service.</td>
<td><ul class="charter-cell-list"><li>Create marketing plan</li><li>Choose marketing channels</li><li>Set marketing budget</li><li>Plan promotional campaigns</li><li>Research marketing methods and channels</li></ul></td>
<td><ul class="charter-cell-list"><li>The marketing plan identifies suitable channels and promotional activities.</li><li>The marketing budget and planned campaigns are documented.</li></ul></td>
</tr>
<tr>
<td>SB10</td>
<td>Day 5: Value Proposition</td>
<td>As a business owner, I want to define the value proposition so that the service stands out from competitors.</td>
<td><ul class="charter-cell-list"><li>Define unique business value</li><li>Identify emotional benefits</li><li>Identify functional benefits</li><li>Identify financial and time-saving benefits</li><li>Document findings</li></ul></td>
<td><ul class="charter-cell-list"><li>The service's unique value and main customer benefits are documented.</li><li>The value proposition explains how the service benefits customers compared with alternatives.</li></ul></td>
</tr>
<tr>
<td>SB11</td>
<td>Day 6: Functional and Non-functional Requirements</td>
<td>As a business owner, I want to document system requirements so that developers understand what to build.</td>
<td><ul class="charter-cell-list"><li>Identify functional and non-functional requirements</li><li>Validate requirements</li><li>Prioritise requirements</li><li>Compile and review findings</li><li>Finalise requirements document</li></ul></td>
<td><ul class="charter-cell-list"><li>Functional and non-functional requirements are documented and validated.</li><li>Requirements are prioritised and included in the final document.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 3</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Project Planning and Documentation</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB12</td>
<td>Day 1: Work Breakdown Structure</td>
<td>As a project manager, I want to create a WBS so that project work is divided into manageable tasks.</td>
<td><ul class="charter-cell-list"><li>Identify major deliverables</li><li>Identify milestones</li><li>Break deliverables into smaller tasks</li><li>Categorise tasks</li><li>Identify dependencies</li><li>Assign responsibilities</li><li>Set task durations</li><li>Review WBS</li><li>Finalise WBS</li></ul></td>
<td><ul class="charter-cell-list"><li>Deliverables are divided into tasks with milestones, dependencies, durations, and responsibilities.</li><li>The WBS is reviewed and finalised by the team.</li></ul></td>
</tr>
<tr>
<td>SB13</td>
<td>Day 2: Sprint Plans</td>
<td>As a Scrum Master, I want to create sprint plans so that the team understands its goals and tasks.</td>
<td><ul class="charter-cell-list"><li>Define sprint goals</li><li>Create sprint backlog</li><li>Prioritise sprint tasks</li><li>Assess team capacity</li><li>Review and finalise sprint plan</li></ul></td>
<td><ul class="charter-cell-list"><li>Sprint goals, tasks, and priorities are documented.</li><li>Team capacity is considered and the sprint plan is reviewed.</li></ul></td>
</tr>
<tr>
<td>SB14</td>
<td>Day 3: User Stories</td>
<td>As a project manager, I want to create user stories so that the team understands the project requirements.</td>
<td><ul class="charter-cell-list"><li>Identify system users</li><li>Write user stories</li><li>Define acceptance criteria</li><li>Review user stories</li><li>Finalise user stories</li></ul></td>
<td><ul class="charter-cell-list"><li>User stories describe the needs of the identified system users.</li><li>Acceptance criteria are included and the stories are reviewed and finalised.</li></ul></td>
</tr>
<tr>
<td>SB15</td>
<td>Day 4: UML Diagrams</td>
<td>As a software developer, I want to create UML diagrams so that the system structure and behaviour are clear before development.</td>
<td><ul class="charter-cell-list"><li>Draw use case diagram</li><li>Draw activity diagram</li><li>Draw sequence diagram</li><li>Draw class diagram</li><li>Review and finalise diagrams</li></ul></td>
<td><ul class="charter-cell-list"><li>Use case, activity, sequence, and class diagrams are created.</li><li>The diagrams are reviewed and updated where needed.</li></ul></td>
</tr>
<tr>
<td>SB16</td>
<td>Day 5: Progress Report</td>
<td>As a business owner, I want to review a progress report so that I can monitor project progress.</td>
<td><ul class="charter-cell-list"><li>Record sprint achievements</li><li>Summarise completed tasks</li><li>Identify challenges</li><li>Document solutions</li><li>Update progress and finalise report</li></ul></td>
<td><ul class="charter-cell-list"><li>Completed tasks, achievements, and challenges are recorded.</li><li>Solutions and the current project progress are included in the final report.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 4</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Business Presentation</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB17</td>
<td>Day 1: PowerPoint Presentation Slides</td>
<td>As a team member, I want to prepare a business presentation so that we can explain our idea to the lecturer.</td>
<td><ul class="charter-cell-list"><li>Gather required information</li><li>Create presentation slides</li><li>Explain key features</li><li>Review and finalise content</li><li>Finalise slides</li></ul></td>
<td><ul class="charter-cell-list"><li>The slides contain the required business information and key features.</li><li>The presentation is reviewed and finalised by the team.</li></ul></td>
</tr>
<tr>
<td>SB18</td>
<td>Day 2: Business Overview and Problem Statement</td>
<td>As a team member, I want to prepare a business overview and problem statement so that the project is clearly explained.</td>
<td><ul class="charter-cell-list"><li>Research business background</li><li>Define business overview</li><li>Identify problem statement</li><li>Identify target audience</li><li>Review and refine content</li></ul></td>
<td><ul class="charter-cell-list"><li>The business background, overview, problem, and target audience are documented.</li><li>The content is reviewed and refined for the presentation.</li></ul></td>
</tr>
<tr>
<td>SB19</td>
<td>Day 3: Presentation Delivery</td>
<td>As a team member, I want to deliver the presentation so that the lecturer understands the business and can provide feedback.</td>
<td><ul class="charter-cell-list"><li>Assign presenters</li><li>Schedule rehearsal</li><li>Practise presentation</li><li>Make final improvements</li><li>Present to lecturer and</li></ul></td>
<td><ul class="charter-cell-list"><li>Presenters are assigned and the presentation is rehearsed.</li><li>The presentation is delivered to the lecturer and feedback is collected.</li></ul></td>
</tr>
<tr>
<td>SB20</td>
<td>Day 4: Presentation Update</td>
<td>As a team member, I want to update the presentation using feedback so that the final version is improved.</td>
<td><ul class="charter-cell-list"><li>Review presentation content</li><li>Collect team feedback</li><li>Update slides</li><li>Review and finalise presentation</li><li>Submit presentation, , , , and</li></ul></td>
<td><ul class="charter-cell-list"><li>Feedback is reviewed and relevant changes are made to the slides.</li><li>The final presentation is reviewed and submitted.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 5</h2>
      </div>
      <div class="charter-index">05</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Trello, Features, and UI/UX Design</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB21</td>
<td>Day 1: Trello Board Setup and Management</td>
<td>As a Scrum Master, I want to manage the Trello board so that the team can track its work.</td>
<td><ul class="charter-cell-list"><li>Organise tasks and subtasks</li><li>Group tasks into project stages</li><li>Add deadlines, priorities, and details</li><li>Track task progress and status</li><li>Review and improve the board</li></ul></td>
<td><ul class="charter-cell-list"><li>Tasks are grouped and include relevant details, priorities, and deadlines.</li><li>Task statuses are updated and the board is reviewed regularly.</li></ul></td>
</tr>
<tr>
<td>SB22</td>
<td>Day 2: Application Features</td>
<td>As a product owner, I want to define application features so that developers understand the required functionality.</td>
<td><ul class="charter-cell-list"><li>Brainstorm core features</li><li>Define feature requirements</li><li>Prioritise features</li><li>List optional features</li><li>Review and finalise feature list</li></ul></td>
<td><ul class="charter-cell-list"><li>Core and optional features are identified and documented.</li><li>Features are prioritised and the final list is reviewed.</li></ul></td>
</tr>
<tr>
<td>SB23</td>
<td>Day 3: Low-fidelity Wireframes</td>
<td>As a team member, I want to create low-fidelity wireframes so that the screen layouts are clear before development.</td>
<td><ul class="charter-cell-list"><li>Identify required screens</li><li>Sketch wireframes</li><li>Define screen layouts</li><li>Review wireframes</li><li>Update wireframes using feedback</li></ul></td>
<td><ul class="charter-cell-list"><li>Wireframes show the planned screens and their basic layouts.</li><li>Team feedback is considered and the wireframes are updated.</li></ul></td>
</tr>
<tr>
<td>SB24</td>
<td>Day 4: High-fidelity UI/UX Design</td>
<td>As a UI/UX designer, I want to create detailed screen designs so that the application is attractive and easy to use.</td>
<td><ul class="charter-cell-list"><li>Select colours, fonts, and icons</li><li>Design detailed screens</li><li>Create a consistent design style</li><li>Review UI designs</li><li>Improve user experience</li></ul></td>
<td><ul class="charter-cell-list"><li>The screens use a consistent design style, including colours, fonts, and icons.</li><li>Designs are reviewed and improved to support easy navigation and use.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 6</h2>
      </div>
      <div class="charter-index">06</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Prototype Development and Testing</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB25</td>
<td>Day 1: Interactive Figma Prototype</td>
<td>As a team member and customer, I want to try an interactive prototype so that I can understand and review how the application works.</td>
<td><ul class="charter-cell-list"><li>Create clickable prototype</li><li>Add screen interactions</li><li>Test prototype flow</li><li>Collect feedback</li><li>Improve prototype</li></ul></td>
<td><ul class="charter-cell-list"><li>The prototype links the planned screens and demonstrates the main user flow.</li><li>Feedback is collected and used to improve the prototype.</li></ul></td>
</tr>
<tr>
<td>SB26</td>
<td>Day 2: Prototype Testing</td>
<td>As a team member, I want to test the prototype so that usability problems can be identified before development.</td>
<td><ul class="charter-cell-list"><li>Test screen navigation</li><li>Test interactive elements</li><li>Identify usability issues</li><li>Collect team feedback</li><li>Record testing results</li></ul></td>
<td><ul class="charter-cell-list"><li>Screen navigation and interactive elements are tested.</li><li>Usability issues, feedback, and test results are recorded.</li></ul></td>
</tr>
<tr>
<td>SB27</td>
<td>Day 3: Prototype Demonstration</td>
<td>As a team member, I want to demonstrate the prototype so that users can review the design and provide feedback.</td>
<td><ul class="charter-cell-list"><li>Prepare prototype walkthrough</li><li>Demonstrate application features</li><li>Explain user flow</li><li>Gather lecturer feedback</li><li>Record improvement suggestions</li></ul></td>
<td><ul class="charter-cell-list"><li>The prototype walkthrough demonstrates the main features and user flow.</li><li>Lecturer feedback and suggested improvements are documented.</li></ul></td>
</tr>
<tr>
<td>SB28</td>
<td>Day 4: Prototype Improvements</td>
<td>As a team member and customer, I want an improved and easy-to-use prototype so that tasks can be completed without confusion.</td>
<td><ul class="charter-cell-list"><li>Apply lecturer feedback</li><li>Improve screen navigation</li><li>Fix prototype issues</li><li>Improve user experience</li><li>Finalise prototype</li></ul></td>
<td><ul class="charter-cell-list"><li>Agreed feedback is applied and identified prototype issues are addressed.</li><li>The updated prototype is reviewed and finalised.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 7</h2>
      </div>
      <div class="charter-index">07</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Database, Authentication, and Security Planning</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB29</td>
<td>Day 1: Database Planning</td>
<td>As a database administrator and customer, I want a well-planned database so that customer details and laundry orders are stored securely and accurately.</td>
<td><ul class="charter-cell-list"><li>List database tables and attributes</li><li>Identify entities and relationships</li><li>Create ERD and tables</li><li>Define primary and foreign keys</li><li>Document database requirements</li></ul></td>
<td><ul class="charter-cell-list"><li>Database tables, attributes, entities, relationships, and keys are documented.</li><li>The database plan considers accurate storage and protection of customer and order information.</li></ul></td>
</tr>
<tr>
<td>SB30</td>
<td>Day 2: Authentication Planning</td>
<td>As a customer, I want to log in securely so that my personal information and orders are protected.</td>
<td><ul class="charter-cell-list"><li>Identify authentication requirements</li><li>Define password and account security rules</li><li>Define user roles and access levels</li><li>Research authentication methods</li><li>Review and finalise plan</li></ul></td>
<td><ul class="charter-cell-list"><li>Authentication requirements, password rules, and user roles are documented.</li><li>An authentication method and access rules are reviewed and selected for implementation.</li></ul></td>
</tr>
<tr>
<td>SB31</td>
<td>Day 3: Security Planning</td>
<td>As a system analyst, I want to plan security measures so that user data and system resources are protected.</td>
<td><ul class="charter-cell-list"><li>Define security requirements</li><li>Plan account and personal data security</li><li>Plan backup and recovery</li><li>Plan secure payment handling</li><li>Review and finalise security plan</li></ul></td>
<td><ul class="charter-cell-list"><li>Security measures for accounts, personal data, payments, and system access are documented.</li><li>Backup and recovery plans are included in the reviewed security plan.</li></ul></td>
</tr>
<tr>
<td>SB32</td>
<td>Day 4: Database Review and Finalisation</td>
<td>As a database administrator, I want to review the database design so that it is ready for implementation.</td>
<td><ul class="charter-cell-list"><li>Review database schema</li><li>Review ERD and tables</li><li>Verify relationships and constraints</li><li>Apply team feedback</li><li>Finalise database design</li></ul></td>
<td><ul class="charter-cell-list"><li>Tables, relationships, keys, and constraints are checked for accuracy.</li><li>Team feedback is considered and the final database design is documented.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 8</h2>
      </div>
      <div class="charter-index">08</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Project Setup and Application Development</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB33</td>
<td>Day 1: Project and GitHub Setup</td>
<td>As a team member, I want to set up the project and GitHub repository so that the team can collaborate and manage code changes.</td>
<td><ul class="charter-cell-list"><li>Create project and GitHub repository</li><li>Set up Supabase backend integration</li><li>Set up project structure and navigation</li><li>Prepare project documentation</li><li>Configure the application and install dependencies</li></ul></td>
<td><ul class="charter-cell-list"><li>The project workspace, GitHub repository, and required dependencies are set up.</li><li>Supabase integration and project structure are configured and documented.</li></ul></td>
</tr>
<tr>
<td>SB34</td>
<td>Day 2: Screen Design</td>
<td>As a software developer, I want to design the main application screens so that users can interact with the system easily.</td>
<td><ul class="charter-cell-list"><li>Registration and login screens</li><li>Landing screen</li><li>User home screen</li><li>Pickup and delivery address screen</li><li>Profile screen</li></ul></td>
<td><ul class="charter-cell-list"><li>The registration, login, landing, home, address, and profile screens are created.</li><li>The screens follow the planned design and support clear navigation.</li></ul></td>
</tr>
<tr>
<td>SB35</td>
<td>Day 3: Screen Design</td>
<td>As a customer, I want to navigate the application and manage my bookings so that I can use the laundry service easily.</td>
<td><ul class="charter-cell-list"><li>Forgot password and reset screen</li><li>Booking screen and functionality</li><li>Order details and confirmation screen</li><li>Order history screen</li><li>Edit profile screen</li></ul></td>
<td><ul class="charter-cell-list"><li>The planned password recovery, booking, order, history, and profile editing screens are created.</li><li>The relevant screens support their planned functions and navigation.</li></ul></td>
</tr>
<tr>
<td>SB36</td>
<td>Day 4: Tracking, Payments, and Driver Dashboard</td>
<td>As a driver and customer, I want to manage deliveries, track orders, and make secure payments so that orders can be handled efficiently.</td>
<td><ul class="charter-cell-list"><li>Payment screen and functionality</li><li>Live order tracking screen and functionality</li><li>Notifications screen and functionality</li><li>Help and support screen and functionality</li><li>Driver dashboard</li></ul></td>
<td><ul class="charter-cell-list"><li>Payment, tracking, notification, help, and driver dashboard screens are created according to requirements.</li><li>The relevant features are tested for correct behaviour and secure handling of information.</li></ul></td>
</tr>
<tr>
<td>SB37</td>
<td>Day 5: Administrator Screens</td>
<td>As an administrator, I want organised management screens so that I can manage customers, drivers, orders, and routes.</td>
<td><ul class="charter-cell-list"><li>Admin dashboard</li><li>Customer management screen and functionality</li><li>Driver management screen and functionality</li><li>Order management screen and functionality</li><li>Navigation and route screen and functionality</li></ul></td>
<td><ul class="charter-cell-list"><li>The planned administrator, customer, driver, order, and route screens are created.</li><li>The screens support the intended management functions and navigation.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 9</h2>
      </div>
      <div class="charter-index">09</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Testing and Debugging</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB38</td>
<td>Day 1: Unit Testing</td>
<td>As a software tester, I want to test individual components so that defects can be identified early.</td>
<td><ul class="charter-cell-list"><li>Test payments</li><li>Test user authentication</li><li>Test database operations</li><li>Record test results</li><li>Identify and fix bugs</li><li>Test navigation between screens</li><li>Perform user acceptance testing</li><li>Test across multiple devices</li></ul></td>
<td><ul class="charter-cell-list"><li>Individual components, authentication, database operations, payments, and navigation are tested.</li><li>Test results and defects are recorded, and identified bugs are addressed.</li></ul></td>
</tr>
<tr>
<td>SB39</td>
<td>Day 2: System Testing</td>
<td>As a tester, I want to test the application features together so that problems can be found before release.</td>
<td><ul class="charter-cell-list"><li>Prepare test environment</li><li>Create system and integration test cases</li><li>Test authentication and authorisation</li><li>Test frontend and Supabase integration</li><li>Log and fix defects</li></ul></td>
<td><ul class="charter-cell-list"><li>The test environment and system and integration test cases are prepared.</li><li>Authentication, authorisation, and frontend-to-Supabase integration are tested, and defects are recorded.</li></ul></td>
</tr>
<tr>
<td>SB40</td>
<td>Day 3: Database Testing</td>
<td>As a database administrator, I want to test the database so that information is stored, retrieved, and managed correctly.</td>
<td><ul class="charter-cell-list"><li>Test real-time features</li><li>Test data validation</li><li>Verify security policies</li><li>Test API endpoints</li><li>Document test results</li></ul></td>
<td><ul class="charter-cell-list"><li>Data validation, real-time features, security policies, and API endpoints are tested.</li><li>Database test results and identified issues are documented.</li></ul></td>
</tr>
<tr>
<td>SB41</td>
<td>Day 4: Debugging</td>
<td>As a software developer, I want to identify and fix application errors so that the system works correctly.</td>
<td><ul class="charter-cell-list"><li>Identify bugs</li><li>Fix code issues</li><li>Debug database errors</li><li>Debug API integration</li><li>Update bug log</li></ul></td>
<td><ul class="charter-cell-list"><li>Code, database, and API errors are investigated and fixed where possible.</li><li>The bug log is updated with identified issues and their status.</li></ul></td>
</tr>
<tr>
<td>SB42</td>
<td>Day 5: Final Testing</td>
<td>As a software tester and customer, I want the application to be tested so that I can book, track, and manage laundry orders reliably.</td>
<td><ul class="charter-cell-list"><li>Perform end-to-end testing</li><li>Verify all features</li><li>Verify database operations</li><li>Test performance</li><li>Perform user acceptance testing</li><li>Confirm deployment readiness</li><li>Prepare final test report</li></ul></td>
<td><ul class="charter-cell-list"><li>End-to-end tests, feature checks, database tests, performance tests, and user acceptance tests are completed.</li><li>Test results are documented and deployment readiness is reviewed.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 10</h2>
      </div>
      <div class="charter-index">10</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Documentation, Deployment, and Improvement</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB43</td>
<td>Day 1: Project Documentation</td>
<td>As a software developer, I want to prepare system documentation so that the system can be understood and maintained in the future.</td>
<td><ul class="charter-cell-list"><li>Document system overview and objectives</li><li>Document system architecture</li><li>Document database structure and API endpoints</li><li>Combine the documents</li><li>Review and finalise documentation</li></ul></td>
<td><ul class="charter-cell-list"><li>The system overview, objectives, architecture, database structure, and API endpoints are documented.</li><li>All documentation is combined, reviewed, and finalised.</li></ul></td>
</tr>
<tr>
<td>SB44</td>
<td>Day 2: System Deployment</td>
<td>As a software developer and customer, I want the application to be deployed securely so that users can access the laundry service online.</td>
<td><ul class="charter-cell-list"><li>Set up production database</li><li>Configure security settings and environment variables</li><li>Configure production/server environment</li><li>Deploy application to the server</li><li>Verify the deployed system</li></ul></td>
<td><ul class="charter-cell-list"><li>The production database, security settings, and server environment are configured.</li><li>The application is deployed and checked to confirm that it works correctly.</li></ul></td>
</tr>
<tr>
<td>SB45</td>
<td>Day 3: Review and Improvement</td>
<td>As a customer, I want to provide feedback so that future improvements can address my needs.</td>
<td><ul class="charter-cell-list"><li>Gather user feedback</li><li>Identify bugs and performance issues</li><li>Implement improvements and bug fixes</li><li>Update documentation</li></ul></td>
<td><ul class="charter-cell-list"><li>User feedback and identified bugs or performance issues are documented.</li><li>Agreed improvements are implemented where possible, and the documentation is updated.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>





<div class="reflection-card">
  <div class="reflection-card-content">
    <div class="reflection-header">
      <div class="reflection-title-group">
        <span class="reflection-subtitle">Laundry Pickup Pro</span>
        <h2 class="reflection-title">Sprint Backlog – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 12h16.5m-16.5 3.75h16.5M3.75 19.5h16.5M5.625 4.5h12.75a1.875 1.875 0 010 3.75H5.625a1.875 1.875 0 010-3.75z"/></svg>
      </div>
    </div>
    <table class="reflection-table">
      <thead>
        <tr>
          <th>Element</th>
          <th>Reflection</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Situation</td>
          <td>For the Laundry Pickup Pro project, my team and I used a sprint backlog. It breaks the product backlog into smaller pieces of work that can be finished in short sprints. Each item had a day, a user story, and a list of tasks. We need a sprint backlog because the product backlog on its own is too big to work from day to day. The sprint backlog shows what we must finish in each sprint, and on which day, so the work feels manageable and nobody is unsure about what comes next.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to use the sprint backlog to plan and organise my work. I had to read each item carefully, understand the tasks allocated to me, and check the acceptance criteria so I knew exactly what was required from me. I also had to follow the order of the sprints and keep up with the daily schedule.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>I used the sprint backlog as my daily plan. This meant I only had to focus on one thing at a time instead of worrying about the whole project. Before working on a sprint, I read the user story to fully understand it. Then I went through the task list to check what was allocated to me and used it as a checklist. The acceptance criteria told me exactly what had to be true before I could say my work was done. When I finished a task, I checked it against these criteria to make sure I had not missed anything.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>The sprint backlog made it much easier for me to stay organised. I always knew what to work on each day, and I knew what a finished task looked like. It stopped me from forgetting tasks and from doing work in the wrong order. It also made the big project feel smaller, because I only had to think about one sprint at a time. It helped the team too, because everyone was working from the same plan. I learned that breaking a big project into small parts saves time and reduces stress.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
</section>

<section class="wil-doc-section" id="laundry-05-agile-logbooks">
  <span class="wil-doc-section-label">LAUNDRY · 05 · Agile Logbooks</span>
<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h1 class="charter-title charter-title-lg">Agile Logbooks</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25"/></svg>
      </div>
    </div>
  </div>
</div>



<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Taskboard</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<p class="charter-note">This logbook follows the Agile Logbook template provided for the subject Professional Presentation. It includes a taskboard, a walkthrough and the daily stand-up entries.</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Product Backlog</th>
</tr>
</thead>
<tbody>
<tr>
<td>The product backlog contains nine user stories covering project planning, business analysis, design, development, testing, and deployment. Each user story includes tasks that need to be completed during the project.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Product Backlog</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">

<h3>User Story 1: Define the Project Scope</h3>
<p>As a team member, I want to define the project scope and gather user requirements so that the development process has a clear direction and foundation.</p>
<p><strong>Sprint 1 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Problem Definition</span></li>
<li><span>Agile Team Charter</span></li>
<li><span>Communication Plan</span></li>
<li><span>Conduct User Research</span></li>
<li><span>Summary of Findings</span></li>
</ul>
<h3>User Story 2: Analyse the Market</h3>
<p>As a business owner, I want to analyse competitors and define the value proposition so that the service can compete effectively in the market.</p>
<p><strong>Sprint 2 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Competitor Analysis</span></li>
<li><span>Project Feasibility</span></li>
<li><span>Project Risk Analysis</span></li>
<li><span>Marketing Strategies</span></li>
<li><span>Value Proposition</span></li>
<li><span>Requirements Document (functional and non-functional)</span></li>
</ul>
<h3>User Story 3: Plan and Organise the Project</h3>
<p>As a project team, we want to plan and organise the project effectively so that development is structured, requirements are clearly understood, and the project is completed successfully and on time.</p>
<p><strong>Sprint 3 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Work Breakdown Structure</span></li>
<li><span>Sprint Plans</span></li>
<li><span>User Stories</span></li>
<li><span>UML Diagrams</span></li>
<li><span>Progress Report</span></li>
</ul>
<h3>User Story 4: Present the Business Overview</h3>
<p>As a team member, I want to present the project's business overview so that the lecturer understands the problem we are solving and the service we are offering.</p>
<p><strong>Sprint 1 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>PowerPoint Presentation Slides</span></li>
<li><span>Business Overview and Problem Statement</span></li>
<li><span>Presentation Rehearsal</span></li>
<li><span>Presentation Delivery</span></li>
</ul>
<h3>User Story 5: Design and Prototype the Application</h3>
<p>As a team member, I want to plan and identify the application features, design the user interface, and create a prototype so that the app is ready for development.</p>
<p><strong>Sprint 5 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Trello Board Setup and Management</span></li>
<li><span>Application Features</span></li>
<li><span>Wireframes</span></li>
<li><span>UI/UX Design</span></li>
<li><span>Prototype Development</span></li>
</ul>
<h3>User Story 6: Plan Database and Security</h3>
<p>As a developer, I want to plan a secure database, authentication, and security system so that customer information is protected and the application is safe to use.</p>
<p>As a customer, I want my information and account to be secure so that I can trust the application and use it safely.</p>
<p><strong>Sprint 6 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Database Planning</span></li>
<li><span>Authentication Planning</span></li>
<li><span>Security Planning</span></li>
<li><span>Security Requirements</span></li>
</ul>
<h3>User Story 7: Develop the Application</h3>
<p>As a customer, I want an easy-to-use and well-designed application so that I can book laundry services quickly and without confusion.</p>
<p>As a software developer, I want to build a well-designed application so that customers can easily use the system.</p>
<p><strong>Sprint 7 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Project and GitHub Setup</span></li>
<li><span>Screen Design</span></li>
<li><span>GPS and Location Services Integration</span></li>
<li><span>API Integration</span></li>
</ul>
<h3>User Story 8: Test and Improve the Application</h3>
<p>As a software developer, I want to test and improve the application so that it is reliable, secure, and ready for release.</p>
<p>As a customer, I want to test the application before it is released so that I can confirm it meets my requirements.</p>
<p><strong>Sprint 8 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Unit Testing</span></li>
<li><span>System Testing</span></li>
<li><span>Database Testing</span></li>
<li><span>Debugging</span></li>
<li><span>Final Testing</span></li>
</ul>
<h3>User Story 9: Document and Deploy the Application</h3>
<p>As a software developer, I want to document, deploy, and improve the application so that customers can use a reliable system and future updates can be made easily.</p>
<p>As a customer, I want the application to be available online so that I can book and manage my laundry orders anytime and anywhere.</p>
<p><strong>Sprint 9 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Project Documentation</span></li>
<li><span>System Deployment</span></li>
<li><span>Review and Improvement</span></li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Walkthrough</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What do we need to do to advance this piece of work?</td>
<td>Form a group, elect a group leader, assign tasks to all team members, complete the product backlog tasks, update weekly logbooks, and attend daily stand-ups consistently.</td>
</tr>
<tr>
<td>Is anyone working on anything that is not on the board?</td>
<td>No, Everyone is working on this project.</td>
</tr>
<tr>
<td>What do we need to finish as a team?</td>
<td>The goal is to work through the product backlog and complete all the tasks it contains.</td>
</tr>
<tr>
<td>Are there any bottlenecks or blockers to the flow of work?</td>
<td>Time management, delayed feedback from team members, internet connectivity issues, difficulties integrating system components, limited experience with some technologies, scheduling conflicts, bugs, changing requirements, database design problems, testing delays, limited resources, version control conflicts, UI/UX changes, database connection problems, learning new tools, deployment issues, uneven workload distribution, and limited testing data or user feedback.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Logbook 14 – 17 July 2026</h2>
      </div>
      <div class="charter-index">05</div>
    </div>
    <div class="charter-body">

<h3>Tuesday, 14 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I created the PowerPoint slides and added the business overview, problem statement, and the main points that needed to be presented to the lecturer.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to improve the slides by including only the necessary information so that the presentation would be clear and easy to understand.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>I had limited time to work on the presentation because of other commitments.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 15 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I improved the presentation slides and reorganised the content so that it could be presented in a clear and logical order.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to review the presentation and make changes based on my team members' suggestions so that it would be clear and ready for the final presentation.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>I experienced delays in receiving feedback from group members.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 16 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I reviewed the presentation, made the necessary changes, and checked that all the slides were ready for the final presentation.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to assist the two speakers by sharing the presentation slides, making any last-minute changes if needed, and supporting the team during the presentation.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>I experienced a poor internet connection.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 17 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I assisted the two speakers during the presentation by sharing the slides and making the necessary last-minute changes.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to update my Agile logbook and prepare for the next sprint activities.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>There were no major problems after the presentation was completed.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Logbook 21 – 24 July 2026</h2>
      </div>
      <div class="charter-index">06</div>
    </div>
    <div class="charter-body">

<h3>Tuesday, 21 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I updated my Agile logbook and prepared for Sprint 5. I organised the Trello board, created tasks and subtasks, and identified the application features with my team.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to organise the project into clear tasks and subtasks on Trello and review the application features with my team. I also planned to make sure tasks were assigned to the right team members and that all important features were included.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>We took longer than expected to agree on some application features.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 22 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Entry</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I finalised the application features with my team and made sure all the necessary features were included. I also organised the project into tasks and subtasks.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to start designing the wireframes, define the layout of the application screens, and make sure all the required screens were included.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>I experienced delays in receiving feedback from group members about the screen layout.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 23 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I designed the wireframes, planned the screen layouts, made changes suggested by my team members, and checked that all the required screens were included.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to create a prototype, check that the screens were linked properly, and improve the appearance of the application.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>There was a power outage for the entire morning, which delayed my work on improving the application's appearance.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 24 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I created the prototype, tested the flow between screens, and improved the design based on my team's feedback.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to design the database tables and set up database policies in Supabase so that the application could store data correctly and securely before development began.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>There were no major problems after I completed the prototype.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Logbook 28 – 31 July 2026</h2>
      </div>
      <div class="charter-index">07</div>
    </div>
    <div class="charter-body">

<h3>Tuesday, 28 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I reviewed the database requirements and planned the database structure needed for the application instead of creating the database tables directly in Supabase. I identified the necessary keys to support the application.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to review the authentication plan and make sure the login process and user access were secure to prevent unauthorised users from accessing customers' personal information.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>I faced time management challenges because of multiple academic tasks. Frequent team meetings also made it take longer than expected to complete my work.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 29 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I reviewed the authentication plan and made sure the login process and user access were clear and secure to help prevent unauthorised access to customer accounts and personal information.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to work on the secure payment handling plan to protect customer payment information during online electronic payments.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Planning secure payment handling was challenging because I had not worked on a payment plan before. I needed to make sure the plan was carefully prepared because customer payments involve financial information that must be protected.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 30 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I completed the secure payment handling plan by identifying ways to protect payment information during online payments and reduce the risk of unauthorised access and fraud.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to review the database plan with my team, ask for feedback, check the relationships, attributes, and keys, and make any necessary changes before finalising the database plan.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>I experienced delays in receiving feedback from team members.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 31 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I updated the database plan based on my team's feedback. I checked the relationships, attributes, and keys, made the necessary changes, and reviewed the plan to make sure it was ready to be finalised.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to set up the project workspace in VS Code, create the GitHub repository, organise the project files, and prepare to begin developing the application screens.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>There were no major problems. I needed to make sure the database plan was complete before starting development.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Logbook 4 – 7 August 2026</h2>
      </div>
      <div class="charter-index">08</div>
    </div>
    <div class="charter-body">

<h3>Tuesday, 4 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I made the final changes to the database and security planning. I also planned the project setup and identified the screens that needed to be developed.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to prepare the project workspace in VS Code, organise the source code files, and create a GitHub repository for the team.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The project setup took longer than expected because different tools and dependencies needed to be configured correctly.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 5 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I created the application workspace and a GitHub repository that all team members could access. I also started implementing the application screens.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue developing the customer-side screens and their functionality. I also planned to check that the login and registration screens worked properly.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>There were compatibility issues between project dependencies, which made testing difficult.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 6 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I continued developing the customer-side screens and their functionality. I also tested the login and registration screens and fixed some issues I found.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to develop the order tracking screens and add GPS and live location services so customers could track their laundry orders in real time.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The live location feature was difficult to implement because it depended on location permissions.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 7 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I started working on the order tracking screens and explored how GPS and live location services could be added to the application.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue developing the order tracking screens, improve the live location features, and test the screens to make sure the tracking information was accurate and updated correctly.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Live location tracking was not updating immediately, so the feature needed further work and testing.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Logbook 11 – 14 August 2026</h2>
      </div>
      <div class="charter-index">09</div>
    </div>
    <div class="charter-body">

<h3>Tuesday, 11 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I continued developing the customer-side screens and worked on their functionality. I also reviewed the login and registration screens to make sure they worked correctly.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue working on the order tracking screens and improve the GPS and live location features.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Live location tracking was not updating immediately. I needed more time to check and improve the feature.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 12 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I continued working on the order tracking screens and tested the live location feature. I also checked how tracking information was displayed to customers.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to improve the location tracking feature and test the screens to make sure the tracking information was accurate.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The live location feature was difficult to get working correctly. I needed to check location permissions and location updates.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 13 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I continued improving the order tracking screens and testing the GPS and live location features. I also checked for errors that could affect tracking.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue testing the application screens, fix any remaining errors, and review the progress made on the customer-side features.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Some location updates were delayed, making it difficult to confirm that the feature was working correctly.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 14 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I reviewed the progress made on the customer-side screens and order tracking feature. I also tested the application and identified areas that needed improvement.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue improving the application screens, fix outstanding issues, and prepare for the next development tasks.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The main challenge was getting the live location feature to update correctly. More testing and improvements were needed.</td>
</tr>
</tbody>
</table>
</div>
<ul class="charter-tasks">
<li><span>Agile Logbook - 14–17 July 2026</span></li>
<li><span>Agile Logbook - 21–24 July 2026</span></li>
<li><span>Agile Logbook - 28–31 July 2026</span></li>
<li><span>Agile Logbook - 4–7 August 2026</span></li>
<li><span>Agile Logbook - 11–14 August 2026</span></li>
</ul>
    </div>
  </div>
</div>



<div class="reflection-card">
  <div class="reflection-card-content">
    <div class="reflection-header">
      <div class="reflection-title-group">
        <span class="reflection-subtitle">Laundry Pickup Pro</span>
        <h2 class="reflection-title">Agile Logbooks – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25"/></svg>
      </div>
    </div>
    <table class="reflection-table">
      <thead>
        <tr>
          <th>Element</th>
          <th>Reflection</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Situation</td>
          <td>Throughout the Laundry Pickup Pro project, I had to keep track of my daily work, tasks completed, blockers, and contributions to the team. As the Agile Lead, keeping an accurate logbook was important to track progress for both myself and the team.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to update my logbook daily with accurate information about what I worked on, what I learned, any challenges I faced, and how I supported the team.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>At the end of each working day, I reviewed what I had done and recorded it in the logbook. I noted the tasks I completed, any blockers I encountered, the steps I took to resolve them, and what I planned to do the next day. I also made sure to record any meetings I led or facilitated as the Agile Lead.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>Keeping the logbook helped me stay accountable and organised. It allowed me to track my progress over time, reflect on what I was learning, and have accurate records to refer to during stand-ups and reviews. It also helped me see how much I was growing as both a developer and an Agile Lead throughout the project.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
</section>

<div class="wil-pdf-card">
  <div class="wil-pdf-head">
    <p class="wil-pdf-title">Laundry Pickup Pro · Agile Logbook: 14–17 July 2026</p>
    <span class="wil-pdf-pages">Scroll inside the document</span>
  </div>
  <div class="wil-pdf-scroll" tabindex="0">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-14-17-july-2026/page-01.jpg" alt="Laundry Pickup Pro · Agile Logbook: 14–17 July 2026 - page 1" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-14-17-july-2026/page-02.jpg" alt="Laundry Pickup Pro · Agile Logbook: 14–17 July 2026 - page 2" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-14-17-july-2026/page-03.jpg" alt="Laundry Pickup Pro · Agile Logbook: 14–17 July 2026 - page 3" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-14-17-july-2026/page-04.jpg" alt="Laundry Pickup Pro · Agile Logbook: 14–17 July 2026 - page 4" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-14-17-july-2026/page-05.jpg" alt="Laundry Pickup Pro · Agile Logbook: 14–17 July 2026 - page 5" loading="lazy">
  </div>
</div>

<div class="wil-pdf-card">
  <div class="wil-pdf-head">
    <p class="wil-pdf-title">Laundry Pickup Pro · Agile Logbook: 21–24 July 2026</p>
    <span class="wil-pdf-pages">Scroll inside the document</span>
  </div>
  <div class="wil-pdf-scroll" tabindex="0">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-21-24-july-2026/page-01.jpg" alt="Laundry Pickup Pro · Agile Logbook: 21–24 July 2026 - page 1" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-21-24-july-2026/page-02.jpg" alt="Laundry Pickup Pro · Agile Logbook: 21–24 July 2026 - page 2" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-21-24-july-2026/page-03.jpg" alt="Laundry Pickup Pro · Agile Logbook: 21–24 July 2026 - page 3" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-21-24-july-2026/page-04.jpg" alt="Laundry Pickup Pro · Agile Logbook: 21–24 July 2026 - page 4" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-21-24-july-2026/page-05.jpg" alt="Laundry Pickup Pro · Agile Logbook: 21–24 July 2026 - page 5" loading="lazy">
  </div>
</div>

<div class="wil-pdf-card">
  <div class="wil-pdf-head">
    <p class="wil-pdf-title">Laundry Pickup Pro · Agile Logbook: 28–31 July 2026</p>
    <span class="wil-pdf-pages">Scroll inside the document</span>
  </div>
  <div class="wil-pdf-scroll" tabindex="0">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-28-31-july-2026/page-01.jpg" alt="Laundry Pickup Pro · Agile Logbook: 28–31 July 2026 - page 1" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-28-31-july-2026/page-02.jpg" alt="Laundry Pickup Pro · Agile Logbook: 28–31 July 2026 - page 2" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-28-31-july-2026/page-03.jpg" alt="Laundry Pickup Pro · Agile Logbook: 28–31 July 2026 - page 3" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-28-31-july-2026/page-04.jpg" alt="Laundry Pickup Pro · Agile Logbook: 28–31 July 2026 - page 4" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-28-31-july-2026/page-05.jpg" alt="Laundry Pickup Pro · Agile Logbook: 28–31 July 2026 - page 5" loading="lazy">
  </div>
</div>

<div class="wil-pdf-card">
  <div class="wil-pdf-head">
    <p class="wil-pdf-title">Laundry Pickup Pro · Agile Logbook: 4–7 August 2026</p>
    <span class="wil-pdf-pages">Scroll inside the document</span>
  </div>
  <div class="wil-pdf-scroll" tabindex="0">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-04-07-august-2026/page-01.jpg" alt="Laundry Pickup Pro · Agile Logbook: 4–7 August 2026 - page 1" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-04-07-august-2026/page-02.jpg" alt="Laundry Pickup Pro · Agile Logbook: 4–7 August 2026 - page 2" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-04-07-august-2026/page-03.jpg" alt="Laundry Pickup Pro · Agile Logbook: 4–7 August 2026 - page 3" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-04-07-august-2026/page-04.jpg" alt="Laundry Pickup Pro · Agile Logbook: 4–7 August 2026 - page 4" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-04-07-august-2026/page-05.jpg" alt="Laundry Pickup Pro · Agile Logbook: 4–7 August 2026 - page 5" loading="lazy">
  </div>
</div>

<div class="wil-pdf-card">
  <div class="wil-pdf-head">
    <p class="wil-pdf-title">Laundry Pickup Pro · Agile Logbook: 11–14 August 2026</p>
    <span class="wil-pdf-pages">Scroll inside the document</span>
  </div>
  <div class="wil-pdf-scroll" tabindex="0">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-11-14-august-2026/page-01.jpg" alt="Laundry Pickup Pro · Agile Logbook: 11–14 August 2026 - page 1" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-11-14-august-2026/page-02.jpg" alt="Laundry Pickup Pro · Agile Logbook: 11–14 August 2026 - page 2" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-11-14-august-2026/page-03.jpg" alt="Laundry Pickup Pro · Agile Logbook: 11–14 August 2026 - page 3" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-11-14-august-2026/page-04.jpg" alt="Laundry Pickup Pro · Agile Logbook: 11–14 August 2026 - page 4" loading="lazy">
    <img class="wil-pdf-page" src="./assets/pdf-pages/laundry-logbook-11-14-august-2026/page-05.jpg" alt="Laundry Pickup Pro · Agile Logbook: 11–14 August 2026 - page 5" loading="lazy">
  </div>
</div>
</div>

<div style="text-align: center; margin: 3rem 0 2rem;">
  <span class="cv-btn" style="background: #ffffff; color: #1e293b !important; border: 1px solid #e2e8f0; box-shadow: 0 12px 40px -28px rgba(15, 23, 42, 0.9);">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M4.5 10.5L12 3m0 0l7.5 7.5M12 3v18"/></svg>
    <span>All content is on this page</span>
  </span>
</div>
