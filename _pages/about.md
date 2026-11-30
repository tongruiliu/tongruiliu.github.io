---
permalink: /
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
#main > article.page > .page__inner-wrap > header {
  display: none;
}

.masthead {
  display: none !important;
}

body {
  background:
    radial-gradient(1200px 620px at -10% -10%, rgba(37, 99, 235, 0.2) 0%, rgba(37, 99, 235, 0) 62%),
    radial-gradient(980px 560px at 110% 0%, rgba(14, 165, 233, 0.16) 0%, rgba(14, 165, 233, 0) 58%),
    radial-gradient(760px 420px at 50% 110%, rgba(217, 70, 239, 0.08) 0%, rgba(217, 70, 239, 0) 60%),
    linear-gradient(180deg, #f3f8ff 0%, #eef5ff 42%, #f7fbff 100%),
    repeating-linear-gradient(0deg, rgba(59, 130, 246, 0.06) 0 1px, transparent 1px 34px),
    repeating-linear-gradient(90deg, rgba(59, 130, 246, 0.06) 0 1px, transparent 1px 34px);
  background-attachment: fixed;
  padding-top: 0 !important;
  transition: background .45s ease;
}

body.rt-theme-dark {
  background:
    radial-gradient(1200px 620px at -10% -10%, rgba(59, 130, 246, 0.28) 0%, rgba(59, 130, 246, 0) 62%),
    radial-gradient(980px 560px at 110% 0%, rgba(34, 211, 238, 0.2) 0%, rgba(34, 211, 238, 0) 58%),
    radial-gradient(760px 420px at 54% 112%, rgba(244, 114, 182, 0.14) 0%, rgba(244, 114, 182, 0) 62%),
    radial-gradient(360px 220px at 84% 26%, rgba(250, 204, 21, 0.08) 0%, rgba(250, 204, 21, 0) 68%),
    linear-gradient(180deg, #020617 0%, #0b1223 46%, #0f172a 100%),
    repeating-linear-gradient(0deg, rgba(56, 189, 248, 0.08) 0 1px, transparent 1px 36px),
    repeating-linear-gradient(90deg, rgba(56, 189, 248, 0.08) 0 1px, transparent 1px 36px);
}

@media (min-width: 1024px) {
  #main {
    max-width: min(1720px, 97vw) !important;
  }

  .page {
    width: 82.5% !important;
    margin-right: 0 !important;
    padding-right: 0 !important;
  }
}

.rt-cyber-bg {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 0;
  overflow: hidden;
  background:
    repeating-linear-gradient(90deg, rgba(14, 165, 233, 0) 0 86px, rgba(14, 165, 233, 0.08) 86px 87px, rgba(14, 165, 233, 0) 87px 172px),
    repeating-linear-gradient(0deg, rgba(217, 70, 239, 0) 0 62px, rgba(217, 70, 239, 0.05) 62px 63px, rgba(217, 70, 239, 0) 63px 124px),
    linear-gradient(115deg, rgba(56, 189, 248, 0.04) 0 1px, transparent 1px 46px);
  background-size: 172px 100%, 100% 124px, 46px 46px;
  animation: rt-data-drift 28s linear infinite;
}

body.rt-theme-dark .rt-cyber-bg {
  background:
    repeating-linear-gradient(90deg, rgba(34, 211, 238, 0) 0 86px, rgba(34, 211, 238, 0.1) 86px 87px, rgba(34, 211, 238, 0) 87px 172px),
    repeating-linear-gradient(0deg, rgba(244, 114, 182, 0) 0 62px, rgba(244, 114, 182, 0.075) 62px 63px, rgba(244, 114, 182, 0) 63px 124px),
    linear-gradient(115deg, rgba(125, 211, 252, 0.05) 0 1px, transparent 1px 46px);
}

.rt-film-layer {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 1;
}

.rt-film-layer::before {
  content: "";
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 50% 45%, rgba(0, 0, 0, 0) 38%, rgba(2, 6, 23, 0.15) 100%),
    radial-gradient(circle at 0% 0%, rgba(15, 23, 42, 0.07) 0%, rgba(15, 23, 42, 0) 48%),
    radial-gradient(circle at 100% 0%, rgba(15, 23, 42, 0.07) 0%, rgba(15, 23, 42, 0) 48%);
}

.rt-film-layer::after {
  content: "";
  position: absolute;
  inset: 0;
  opacity: .16;
  mix-blend-mode: soft-light;
  background-image:
    linear-gradient(rgba(15, 23, 42, 0.1) 1px, transparent 1px),
    radial-gradient(rgba(15, 23, 42, 0.28) .55px, transparent .7px),
    radial-gradient(rgba(30, 41, 59, 0.2) .45px, transparent .6px);
  background-size: 100% 4px, 3px 3px, 5px 5px;
  background-position: 0 0, 0 0, 1px 1px;
}

body.rt-theme-dark .rt-film-layer::after {
  opacity: .22;
  background-image:
    linear-gradient(rgba(125, 211, 252, 0.12) 1px, transparent 1px),
    radial-gradient(rgba(34, 211, 238, 0.22) .55px, transparent .7px),
    radial-gradient(rgba(244, 114, 182, 0.16) .45px, transparent .6px);
}

.rt-cyber-bg::before,
.rt-cyber-bg::after {
  content: "";
  position: absolute;
  width: 170vmax;
  height: 28vmax;
  left: -65vmax;
  top: 20vh;
  border-radius: 999px;
  transform: rotate(-11deg);
  filter: blur(16px);
}

.rt-cyber-bg::before {
  background: linear-gradient(100deg, rgba(37, 99, 235, 0) 8%, rgba(59, 130, 246, 0.22) 45%, rgba(14, 165, 233, 0.24) 55%, rgba(14, 165, 233, 0) 78%);
  animation: rt-cyber-scan 15s linear infinite;
}

.rt-cyber-bg::after {
  top: 63vh;
  background: linear-gradient(100deg, rgba(14, 165, 233, 0) 10%, rgba(56, 189, 248, 0.18) 46%, rgba(125, 211, 252, 0.2) 56%, rgba(125, 211, 252, 0) 80%);
  animation: rt-cyber-scan 19s linear infinite reverse;
  opacity: 0.72;
}

.rt-home {
  --rt-ink: #1f2937;
  --rt-soft-ink: #4b5563;
  --rt-line: #dce7ef;
  --rt-blue: #2563eb;
  --rt-blue-2: #3b82f6;
  --rt-accent: #c2410c;
  --rt-cyan: #0891b2;
  --rt-magenta: #be185d;
  --rt-yellow: #d97706;
  --rt-hud-font: "JetBrains Mono", "SFMono-Regular", Consolas, "Liberation Mono", monospace;
  --rt-surface: #ffffff;
  --rt-surface-soft: #f7fbff;
  --rt-panel-border: rgba(56, 189, 248, 0.44);
  --rt-panel-inner-border: rgba(125, 211, 252, 0.3);
  --rt-panel-bg: linear-gradient(135deg, rgba(248, 252, 255, 0.96) 0%, rgba(240, 248, 255, 0.92) 55%, rgba(255, 255, 255, 0.96) 100%);
  --rt-panel-shadow: 0 0 0 1px rgba(56, 189, 248, 0.14), inset 0 0 0 1px rgba(125, 211, 252, 0.22), 0 14px 26px rgba(15, 23, 42, 0.16);
  --rt-item-bg: linear-gradient(145deg, rgba(255, 255, 255, 0.94) 0%, rgba(245, 250, 255, 0.88) 100%);
  position: relative;
  z-index: 2;
  font-size: 1.035rem;
}

.rt-home[data-theme="dark"] {
  --rt-ink: #e2e8f0;
  --rt-soft-ink: #94a3b8;
  --rt-line: rgba(148, 163, 184, 0.35);
  --rt-cyan: #22d3ee;
  --rt-magenta: #f472b6;
  --rt-yellow: #fde047;
  --rt-panel-border: rgba(56, 189, 248, 0.48);
  --rt-panel-inner-border: rgba(125, 211, 252, 0.34);
  --rt-panel-bg: linear-gradient(135deg, rgba(8, 13, 28, 0.96) 0%, rgba(15, 23, 42, 0.9) 60%, rgba(30, 41, 59, 0.86) 100%);
  --rt-panel-shadow: 0 0 0 1px rgba(56, 189, 248, 0.22), inset 0 0 0 1px rgba(125, 211, 252, 0.22), 0 0 22px rgba(244, 114, 182, 0.08), 0 16px 28px rgba(2, 8, 23, 0.44);
  --rt-item-bg: linear-gradient(145deg, rgba(30, 41, 59, 0.9) 0%, rgba(15, 23, 42, 0.9) 100%);
}

.rt-home[data-theme="dark"] .rt-card,
.rt-home[data-theme="dark"] .rt-profile-block {
  background: linear-gradient(145deg, rgba(15, 23, 42, 0.95) 0%, rgba(30, 41, 59, 0.9) 100%);
  border-color: var(--rt-panel-border);
}

.rt-home[data-theme="dark"] .rt-intro-text,
.rt-home[data-theme="dark"] .rt-profile-sub,
.rt-home[data-theme="dark"] .rt-news-text,
.rt-home[data-theme="dark"] .rt-note,
.rt-home[data-theme="dark"] .rt-pub-authors {
  color: #94a3b8;
}

.rt-home[data-theme="dark"] .rt-profile-main,
.rt-home[data-theme="dark"] .rt-profile-main a,
.rt-home[data-theme="dark"] .rt-profile-company,
.rt-home[data-theme="dark"] .rt-pub-title,
.rt-home[data-theme="dark"] .rt-award strong {
  color: #e2e8f0;
}

.rt-home[data-theme="dark"] .rt-focus-pill,
.rt-home[data-theme="dark"] .rt-chip {
  border-color: rgba(125, 211, 252, 0.45);
  background: linear-gradient(135deg, rgba(30, 41, 59, 0.92) 0%, rgba(15, 23, 42, 0.95) 100%);
  color: #dbeafe;
}

.rt-home[data-theme="dark"] .rt-time {
  border-color: rgba(125, 211, 252, 0.45);
  background: rgba(30, 41, 59, 0.86);
  color: #93c5fd;
}

.rt-home[data-theme="dark"] a {
  color: #93c5fd;
}

.rt-home[data-theme="dark"] a:hover {
  color: #67e8f9;
}

.rt-home[data-theme="dark"] .rt-overview-name,
.rt-home[data-theme="dark"] .rt-section-title,
.rt-home[data-theme="dark"] .rt-profile-head,
.rt-home[data-theme="dark"] .rt-profile-date,
.rt-home[data-theme="dark"] .rt-profile-time,
.rt-home[data-theme="dark"] .rt-service-title,
.rt-home[data-theme="dark"] .rt-counter-title {
  color: #7dd3fc;
}

.rt-home[data-theme="dark"] .rt-corner-tag {
  background: linear-gradient(135deg, rgba(8, 13, 28, 0.94) 0%, rgba(30, 41, 59, 0.9) 100%);
  color: #e0f2fe;
  box-shadow: 0 0 0 1px rgba(125, 211, 252, 0.18) inset, 0 0 14px rgba(34, 211, 238, 0.16);
}

.rt-home[data-theme="dark"] .rt-corner-tag::after {
  box-shadow: 0 0 8px currentColor;
}

.rt-home[data-theme="dark"] .rt-welcome-line,
.rt-home[data-theme="dark"] .rt-profile-role,
.rt-home[data-theme="dark"] .rt-service-text,
.rt-home[data-theme="dark"] .rt-counter-label,
.rt-home[data-theme="dark"] .rt-counter-value {
  color: #e2e8f0;
}

.rt-home[data-theme="dark"] .rt-overview-divider {
  border-top-color: rgba(125, 211, 252, 0.34);
}

.rt-home[data-theme="dark"] .rt-news-text strong,
.rt-home[data-theme="dark"] .rt-pub-authors strong,
.rt-home[data-theme="dark"] .rt-profile-role strong,
.rt-home[data-theme="dark"] .rt-award strong {
  color: #e2e8f0;
}

.rt-home[data-theme="dark"] .rt-award-list li,
.rt-home[data-theme="dark"] .rt-award-collapse summary,
.rt-home[data-theme="dark"] .rt-award-collapse summary::after {
  color: #cbd5e1;
}

.rt-home[data-theme="dark"] .rt-award-collapse {
  border-color: rgba(125, 211, 252, 0.34);
  background: rgba(15, 23, 42, 0.62);
}

.rt-home[data-theme="dark"] .rt-award {
  border-color: var(--rt-panel-inner-border);
  background: var(--rt-item-bg);
}

.rt-home[data-theme="dark"] .rt-news-zone .rt-time {
  color: #93c5fd;
}

.rt-home a {
  text-decoration: none;
}

.rt-home .rt-overview-card {
  margin-bottom: 2px;
  padding: 18px 18px 16px;
}

.rt-home .rt-overview-name {
  margin: 0 0 4px;
  font-size: 0.86rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #1d4ed8;
  font-weight: 700;
  font-family: var(--rt-hud-font);
}

.rt-home .rt-overview-title {
  margin: 0 0 10px;
  font-size: 1.6rem;
  line-height: 1.3;
  color: #0f172a;
  border: 0;
  padding: 0;
}

.rt-home .rt-overview-divider {
  border-top: 1px dashed #d8e5f3;
  margin: 14px 0 12px;
}

.rt-home .rt-chip-row {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 12px;
}

.rt-home .rt-chip {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  background: linear-gradient(135deg, #f8fbff 0%, #ffffff 100%);
  border: 1px solid #d5e4f4;
  color: #1e3a8a;
  padding: 7px 12px;
  border-radius: 999px;
  font-size: 0.88rem;
  font-weight: 600;
  box-shadow: 0 8px 14px rgba(148, 163, 184, 0.12);
  font-family: var(--rt-hud-font);
}

.rt-home .rt-chip:hover {
  border-color: rgba(244, 114, 182, 0.54);
  background: linear-gradient(135deg, #ecfeff 0%, #fff7fb 100%);
  box-shadow: 0 0 0 1px rgba(244, 114, 182, 0.16) inset, 0 10px 16px rgba(14, 165, 233, 0.16);
}

.rt-home .rt-jump-nav {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 10px;
  margin: 4px 0 12px;
  padding: 16px 9px 13px;
  border-radius: 14px;
  border: 1px solid rgba(56, 189, 248, 0.5);
  background:
    linear-gradient(90deg, rgba(34, 211, 238, 0.08) 0 1px, transparent 1px 100%),
    linear-gradient(145deg, rgba(8, 13, 28, 0.82) 0%, rgba(15, 23, 42, 0.64) 100%);
  box-shadow: 0 0 0 1px rgba(14, 165, 233, 0.18) inset, 0 0 18px rgba(244, 114, 182, 0.08), 0 14px 28px rgba(2, 8, 23, 0.28);
  position: sticky;
  top: 10px;
  z-index: 15;
  overflow: hidden;
  -webkit-backdrop-filter: blur(8px);
  backdrop-filter: blur(8px);
}

.rt-home .rt-jump-nav::before {
  content: "INDEX//RTLIU";
  position: absolute;
  top: 4px;
  left: 12px;
  z-index: 2;
  color: rgba(125, 211, 252, 0.86);
  font-family: var(--rt-hud-font);
  font-size: 0.58rem;
  font-weight: 800;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  text-shadow: 0 0 10px rgba(34, 211, 238, 0.38);
}

.rt-theme-toggle {
  position: fixed;
  right: 14px;
  top: 14px;
  z-index: 28;
  display: inline-grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 4px;
  border: 1px solid rgba(56, 189, 248, 0.62);
  background: linear-gradient(135deg, rgba(15, 23, 42, 0.9) 0%, rgba(30, 41, 59, 0.9) 100%);
  border-radius: 999px;
  padding: 4px;
  box-shadow: 0 0 0 1px rgba(125, 211, 252, 0.2) inset, 0 12px 22px rgba(2, 8, 23, 0.3);
}

.rt-theme-option {
  appearance: none;
  border: 1px solid transparent;
  background: transparent;
  color: #bfdbfe;
  border-radius: 999px;
  padding: 5px 10px;
  min-width: 58px;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  font-family: var(--rt-hud-font);
  cursor: pointer;
  transition: color .2s ease, border-color .22s ease, box-shadow .22s ease, background .22s ease, transform .2s ease;
}

.rt-theme-option:hover {
  color: #e0f2fe;
}

.rt-theme-option.is-active {
  border-color: rgba(125, 211, 252, 0.86);
  background: linear-gradient(135deg, rgba(30, 64, 175, 0.82) 0%, rgba(37, 99, 235, 0.78) 100%);
  color: #e0f2fe;
  box-shadow: 0 0 0 1px rgba(191, 219, 254, 0.35) inset, 0 0 12px rgba(56, 189, 248, 0.34);
  transform: translateY(-1px);
}

.rt-theme-toggle.rt-theme-toggle--sidebar {
  position: relative;
  right: auto;
  top: auto;
  z-index: 12;
  width: 100%;
  margin: 10px 0 14px;
}

body.rt-theme-dark .rt-theme-toggle {
  border-color: rgba(125, 211, 252, 0.76);
  background: linear-gradient(135deg, rgba(2, 6, 23, 0.94) 0%, rgba(15, 23, 42, 0.9) 100%);
}

body.rt-theme-dark .rt-theme-option {
  color: #94a3b8;
}

body.rt-theme-dark .rt-theme-option.is-active {
  color: #e2e8f0;
  border-color: rgba(125, 211, 252, 0.88);
  background: linear-gradient(135deg, rgba(30, 58, 138, 0.9) 0%, rgba(30, 64, 175, 0.84) 100%);
}

.sidebar > div[itemscope] {
  position: relative;
  border: 1px solid rgba(56, 189, 248, 0.34);
  border-radius: 0;
  clip-path: polygon(0 0, calc(100% - 14px) 0, 100% 14px, 100% 100%, 0 100%);
  background: linear-gradient(145deg, rgba(248, 252, 255, 0.96) 0%, rgba(240, 248, 255, 0.93) 100%);
  box-shadow: 0 0 0 1px rgba(56, 189, 248, 0.12), inset 0 0 0 1px rgba(125, 211, 252, 0.2), 0 14px 22px rgba(15, 23, 42, 0.14);
  padding: 12px 12px 10px;
  overflow: hidden;
}

.sidebar > div[itemscope]::before {
  content: "";
  position: absolute;
  left: 12px;
  right: 12px;
  top: 10px;
  height: 2px;
  border-radius: 999px;
  background: linear-gradient(90deg, rgba(14, 165, 233, 0.2) 0%, rgba(224, 242, 254, 0.95) 42%, rgba(244, 114, 182, 0.84) 58%, rgba(250, 204, 21, 0.28) 100%);
  box-shadow: 0 0 10px rgba(56, 189, 248, 0.34);
}

.sidebar > div[itemscope]::after {
  content: "ID.PROFILE";
  position: absolute;
  top: 15px;
  right: 12px;
  color: rgba(14, 165, 233, 0.72);
  font-family: var(--rt-hud-font);
  font-size: 0.56rem;
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  pointer-events: none;
}

.sidebar .author__avatar {
  display: block;
  width: 100%;
}

.sidebar .author__avatar img {
  max-width: min(188px, 86%);
  border-radius: 14px !important;
  border: 1px solid rgba(125, 211, 252, 0.5) !important;
  background: linear-gradient(135deg, #eff6ff 0%, #ffffff 100%);
  padding: 6px !important;
  box-shadow: 0 10px 16px rgba(59, 130, 246, 0.16);
}

.sidebar .author__content {
  display: block;
  width: 100%;
  padding: 0 !important;
  margin-top: 8px;
}

.sidebar .author__name {
  color: #0f172a;
  font-size: 1.03rem !important;
  letter-spacing: 0.02em;
  margin-bottom: 6px !important;
}

.sidebar .author__bio {
  color: #475569;
  line-height: 1.55;
}

.sidebar .author__urls-wrapper {
  margin-top: 10px;
  display: block;
  cursor: default;
}

.sidebar .author__urls {
  display: block !important;
  position: relative;
  right: auto;
  margin: 0;
  padding: 0;
  border: 0;
  background: transparent;
  box-shadow: none;
}

.sidebar .author__urls li {
  margin: 0 0 8px;
  color: #475569;
  font-size: 0.82rem;
  line-height: 1.45;
}

.sidebar .author__urls li a {
  display: flex;
  align-items: center;
  gap: 8px;
  border: 1px solid #d7e7f8;
  border-radius: 9px;
  padding: 6px 8px;
  background: linear-gradient(135deg, #f8fbff 0%, #eef6ff 100%);
  color: #1e3a8a;
  font-size: 0.81rem;
  font-weight: 600;
  transition: transform .2s ease, box-shadow .22s ease, border-color .22s ease;
}

.sidebar .author__urls li a:hover {
  transform: translateY(-1px);
  border-color: #7dd3fc;
  box-shadow: 0 0 0 1px rgba(125, 211, 252, 0.44) inset, 0 8px 14px rgba(56, 189, 248, 0.2);
}

body.rt-theme-dark .sidebar > div[itemscope] {
  border-color: rgba(56, 189, 248, 0.5);
  background: linear-gradient(145deg, rgba(15, 23, 42, 0.95) 0%, rgba(30, 41, 59, 0.92) 100%);
  box-shadow: 0 0 0 1px rgba(56, 189, 248, 0.2), inset 0 0 0 1px rgba(125, 211, 252, 0.2), 0 16px 26px rgba(2, 8, 23, 0.4);
}

body.rt-theme-dark .sidebar .author__name {
  color: #e2e8f0;
}

body.rt-theme-dark .sidebar .author__bio {
  color: #94a3b8;
}

body.rt-theme-dark .sidebar .author__avatar img {
  border-color: rgba(125, 211, 252, 0.64) !important;
  background: linear-gradient(135deg, rgba(15, 23, 42, 0.86) 0%, rgba(30, 41, 59, 0.82) 100%);
}

body.rt-theme-dark .sidebar .author__urls li a {
  border-color: rgba(125, 211, 252, 0.38);
  background: linear-gradient(135deg, rgba(30, 41, 59, 0.9) 0%, rgba(15, 23, 42, 0.92) 100%);
  color: #cbd5e1;
}

body.rt-theme-dark .sidebar .author__urls li {
  color: #94a3b8;
}

.rt-home .rt-nav-progress {
  position: absolute;
  left: 11px;
  right: 11px;
  bottom: 7px;
  height: 2px;
  border-radius: 999px;
  background: rgba(56, 189, 248, 0.24);
  overflow: hidden;
  pointer-events: none;
  z-index: 0;
}

.rt-home .rt-nav-progress-fill {
  display: block;
  width: 100%;
  height: 100%;
  transform-origin: left center;
  transform: scaleX(0);
  background: linear-gradient(90deg, #22d3ee 0%, #f472b6 48%, #fde047 100%);
  box-shadow: 0 0 12px rgba(56, 189, 248, 0.74), 0 0 14px rgba(244, 114, 182, 0.34);
  transition: transform .16s linear;
}

.rt-home .rt-jump-item {
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  gap: 7px;
  border: 1px solid rgba(56, 189, 248, 0.48);
  background:
    linear-gradient(135deg, rgba(30, 41, 59, 0.78) 0%, rgba(15, 23, 42, 0.9) 100%),
    repeating-linear-gradient(90deg, rgba(125, 211, 252, 0.04) 0 1px, transparent 1px 8px);
  color: #dbeafe;
  border-radius: 11px;
  padding: 10px 8px;
  font-size: 0.9rem;
  font-weight: 600;
  font-family: var(--rt-hud-font);
  text-align: center;
  transition: transform .22s ease, box-shadow .24s ease, background .22s ease, border-color .22s ease;
  box-shadow: 0 8px 16px rgba(2, 8, 23, 0.24), 0 0 0 1px rgba(59, 130, 246, 0.15) inset;
  z-index: 1;
}

.rt-home .rt-jump-item > * {
  position: relative;
  z-index: 1;
}

.rt-home .rt-jump-item::before {
  content: "";
  position: absolute;
  top: -20%;
  left: -140%;
  width: 55%;
  height: 150%;
  background: linear-gradient(100deg, rgba(125, 211, 252, 0) 0%, rgba(125, 211, 252, 0.14) 20%, rgba(224, 242, 254, 0.85) 46%, rgba(244, 114, 182, 0.52) 56%, rgba(125, 211, 252, 0) 100%);
  transform: skewX(-22deg);
  opacity: 0;
  transition: transform .62s ease, opacity .22s ease;
}

.rt-home .rt-jump-item:hover {
  background: linear-gradient(135deg, rgba(8, 47, 73, 0.78) 0%, rgba(88, 28, 135, 0.52) 100%);
  transform: translateY(-2px) scale(1.02);
  border-color: rgba(244, 114, 182, 0.74);
  box-shadow: 0 0 0 1px rgba(125, 211, 252, 0.4) inset, 0 0 16px rgba(14, 165, 233, 0.34), 0 0 18px rgba(244, 114, 182, 0.24), 0 16px 24px rgba(37, 99, 235, 0.2);
}

.rt-home .rt-jump-item:hover::before {
  opacity: 1;
  transform: translateX(460%) skewX(-22deg);
}

.rt-home .rt-jump-item.is-active {
  background: linear-gradient(135deg, rgba(8, 47, 73, 0.88) 0%, rgba(88, 28, 135, 0.68) 68%, rgba(113, 63, 18, 0.48) 100%);
  transform: translateY(-1px) scale(1.05);
  border-color: rgba(244, 114, 182, 0.92);
  box-shadow: 0 0 0 1px rgba(186, 230, 253, 0.48) inset, 0 0 18px rgba(56, 189, 248, 0.42), 0 0 20px rgba(244, 114, 182, 0.3), 0 18px 26px rgba(30, 64, 175, 0.28);
}

.rt-home .rt-jump-item.is-active::before {
  opacity: 1;
  transform: translateX(460%) skewX(-22deg);
}

.rt-home .rt-top-intro {
  margin: 14px 0 18px;
}

.rt-home .rt-card {
  background: var(--rt-surface);
  border: 1px solid var(--rt-line);
  border-radius: 14px;
  padding: 16px 16px 14px;
  box-shadow: 0 10px 20px rgba(148, 163, 184, 0.12);
  transition: transform .22s ease, box-shadow .24s ease, border-color .22s ease;
  position: relative;
  overflow: hidden;
}

.rt-home .rt-card,
.rt-home .rt-profile-block,
.rt-home .rt-news-zone,
.rt-home .rt-awards-zone,
.rt-home .rt-pubs-zone,
.rt-home .rt-award {
  border-radius: 0;
  clip-path: polygon(0 0, calc(100% - 14px) 0, 100% 14px, 100% 100%, 0 100%);
  box-shadow: 0 0 0 1px rgba(56, 189, 248, 0.18), inset 0 0 0 1px rgba(125, 211, 252, 0.24), inset 12px 0 18px rgba(244, 114, 182, 0.035), 0 12px 24px rgba(15, 23, 42, 0.14);
}

.rt-home .rt-card::after {
  content: "";
  position: absolute;
  right: -34px;
  top: -30px;
  width: 90px;
  height: 90px;
  border-radius: 999px;
  background: radial-gradient(circle, rgba(37, 99, 235, 0.2) 0%, rgba(37, 99, 235, 0) 72%);
  opacity: 0;
  transition: opacity .24s ease;
}

.rt-home .rt-card:hover {
  transform: translateY(-3px) scale(1.015);
  border-color: rgba(244, 114, 182, 0.5);
  box-shadow: 0 0 0 1px rgba(125, 211, 252, 0.32) inset, 0 0 18px rgba(244, 114, 182, 0.14), 0 16px 26px rgba(96, 165, 250, 0.2);
}

.rt-home .rt-card:hover::after {
  opacity: 1;
}

.rt-home .rt-card h2,
.rt-home .rt-card h3 {
  border: 0;
  padding: 0;
  margin: 0 0 10px;
  color: var(--rt-ink);
  font-size: 1.08rem;
}

.rt-home .rt-card p,
.rt-home .rt-card li {
  color: var(--rt-soft-ink);
}

.rt-home .rt-intro-text {
  margin: 0;
  color: #334155;
  line-height: 1.7;
}

.rt-home .rt-welcome-line {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin-right: 4px;
  font-weight: 700;
  color: #0f172a;
}

.rt-home .rt-wave-hand {
  display: inline-block;
  transform-origin: 72% 72%;
  color: #0ea5e9;
  text-shadow: 0 0 8px rgba(14, 165, 233, 0.45), 0 0 16px rgba(56, 189, 248, 0.28);
  animation: rt-wave 2s ease-in-out infinite;
}

.rt-home .rt-focus-row {
  display: flex;
  flex-wrap: wrap;
  gap: 9px;
  margin-top: 12px;
}

.rt-home .rt-focus-pill {
  display: inline-flex;
  align-items: center;
  border: 1px solid #c7dcf7;
  border-left: 3px solid #38bdf8;
  background: linear-gradient(135deg, #f3f9ff 0%, #ffffff 100%);
  color: #0f2f70;
  border-radius: 8px;
  padding: 4px 10px 4px 9px;
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.01em;
  text-transform: none;
  font-family: var(--rt-hud-font);
  box-shadow: 0 0 0 1px rgba(56, 189, 248, 0.08) inset;
}

.rt-home .rt-focus-pill:nth-child(2n) {
  border-left-color: var(--rt-magenta);
}

.rt-home .rt-focus-pill:nth-child(3n) {
  border-left-color: var(--rt-yellow);
}

.rt-home .rt-tag-card {
  position: relative;
}

.rt-home .rt-tag-pad {
  padding-top: 28px !important;
}

.rt-home .rt-corner-tag {
  position: absolute;
  top: 8px;
  right: 18px;
  z-index: 4;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 20px;
  padding: 0 9px 0 10px;
  border-radius: 0;
  clip-path: polygon(0 0, calc(100% - 7px) 0, 100% 7px, 100% 100%, 7px 100%, 0 calc(100% - 7px));
  border: 1px solid #f0abfc;
  background: linear-gradient(135deg, #fdf4ff 0%, #ecfeff 100%);
  color: #86198f;
  font-size: 0.64rem;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-family: var(--rt-hud-font);
  box-shadow: 0 0 0 1px rgba(244, 114, 182, 0.12) inset, 0 8px 14px rgba(217, 70, 239, 0.14);
  pointer-events: none;
}

.rt-home .rt-corner-tag::after {
  content: "";
  width: 8px;
  height: 8px;
  border-radius: 2px;
  border: 1px solid #c026d3;
  background: #f0abfc;
  box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.52) inset;
}

.rt-home .rt-corner-tag--blue {
  border-color: #67e8f9;
  background: linear-gradient(135deg, #ecfeff 0%, #e0f2fe 100%);
  color: #155e75;
  box-shadow: 0 0 0 1px rgba(34, 211, 238, 0.12) inset, 0 8px 14px rgba(6, 182, 212, 0.16);
}

.rt-home .rt-corner-tag--blue::after {
  border-color: #0891b2;
  background: #a5f3fc;
}

.rt-home .rt-corner-tag--gold {
  border-color: #fde047;
  background: linear-gradient(135deg, #fefce8 0%, #fef3c7 100%);
  color: #854d0e;
  box-shadow: 0 0 0 1px rgba(250, 204, 21, 0.12) inset, 0 8px 14px rgba(234, 179, 8, 0.16);
}

.rt-home .rt-corner-tag--gold::after {
  border-color: #ca8a04;
  background: #fde047;
}

.rt-home .rt-corner-tag--cyan {
  border-color: #7dd3fc;
  background: linear-gradient(135deg, #ecfeff 0%, #cffafe 100%);
  color: #0c4a6e;
  box-shadow: 0 8px 14px rgba(6, 182, 212, 0.16);
}

.rt-home .rt-corner-tag--cyan::after {
  border-color: #0891b2;
  background: #a5f3fc;
}

.rt-home[data-theme="dark"] .rt-corner-tag {
  background: linear-gradient(135deg, rgba(8, 13, 28, 0.94) 0%, rgba(30, 41, 59, 0.9) 100%);
  color: #e0f2fe;
  box-shadow: 0 0 0 1px rgba(125, 211, 252, 0.18) inset, 0 0 14px rgba(34, 211, 238, 0.16);
}

.rt-home[data-theme="dark"] .rt-corner-tag--gold {
  border-color: rgba(250, 204, 21, 0.72);
  color: #fde68a;
}

.rt-home[data-theme="dark"] .rt-corner-tag--blue,
.rt-home[data-theme="dark"] .rt-corner-tag--cyan {
  border-color: rgba(34, 211, 238, 0.7);
  color: #a5f3fc;
}

.rt-home[data-theme="dark"] .rt-corner-tag::after {
  box-shadow: 0 0 8px currentColor;
}

.rt-home .rt-profile-stack {
  margin-top: 12px;
  display: grid;
  gap: 12px;
}

.rt-home .rt-profile-block {
  border: 1px solid #dbe7f5;
  border-radius: 12px;
  background: linear-gradient(145deg, rgba(255, 255, 255, 0.92) 0%, rgba(245, 250, 255, 0.88) 100%);
  padding: 12px 12px 11px;
  box-shadow: 0 9px 16px rgba(148, 163, 184, 0.14);
  transition: transform .22s ease, box-shadow .24s ease, border-color .22s ease;
}

.rt-home .rt-profile-block:hover {
  transform: translateY(-3px) scale(1.008);
  border-color: rgba(244, 114, 182, 0.5);
  box-shadow: 0 0 16px rgba(244, 114, 182, 0.14), 0 16px 24px rgba(96, 165, 250, 0.2);
}

.rt-home .rt-profile-head {
  margin: 0 0 8px;
  font-size: 0.76rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #1e3a8a;
  font-weight: 800;
  font-family: var(--rt-hud-font);
}

.rt-home .rt-profile-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 8px;
}

.rt-home .rt-profile-list--intern {
  gap: 10px;
}

.rt-home .rt-profile-item {
  display: grid;
  grid-template-columns: 160px minmax(0, 1fr);
  gap: 12px;
  align-items: start;
  padding-top: 2px;
}

.rt-home .rt-profile-item + .rt-profile-item {
  border-top: 1px dashed #dbe7f5;
  padding-top: 10px;
}

.rt-home .rt-profile-item--logo {
  grid-template-columns: 160px minmax(0, 1fr) auto;
  align-items: center;
}

.rt-home .rt-profile-body {
  min-width: 0;
}

.rt-home .rt-profile-logo {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 6px 12px;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  background: #f8fafc;
  box-shadow: 0 1px 2px rgba(15, 23, 42, 0.05);
}

.rt-home .rt-logo-sep {
  width: 1px;
  align-self: stretch;
  margin: 2px 0;
  background: #dbe7f5;
}

.rt-home[data-theme="dark"] .rt-logo-sep {
  background: rgba(148, 163, 184, 0.3);
}

.rt-home .rt-profile-logo img {
  height: 26px;
  width: auto;
  max-width: 132px;
  object-fit: contain;
  display: block;
}

.rt-home .rt-profile-logo img.rt-logo-ubiquant {
  height: 20px;
}

.rt-home[data-theme="dark"] .rt-profile-logo {
  border-color: rgba(148, 163, 184, 0.35);
  background: rgba(226, 232, 240, 0.06);
  box-shadow: none;
}

.rt-home .rt-profile-date {
  color: #1e3a8a;
  font-size: 0.88rem;
  font-weight: 700;
  white-space: nowrap;
  font-family: var(--rt-hud-font);
}

.rt-home .rt-profile-main {
  margin: 0 0 4px;
  color: #0f172a;
  font-weight: 700;
  line-height: 1.45;
}

.rt-home .rt-profile-main a {
  color: #0f172a;
}

.rt-home .rt-profile-main a:hover {
  color: #1d4ed8;
}

.rt-home .rt-profile-sub {
  margin: 0;
  color: #475569;
  font-size: 0.9rem;
  line-height: 1.5;
}

.rt-home .rt-profile-role-line {
  margin-top: 2px;
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  align-items: center;
}

.rt-home .rt-profile-role {
  display: inline;
  color: #334155;
  font-size: 0.93rem;
}

.rt-home .rt-profile-item--intern {
  display: block;
  padding-top: 2px;
}

.rt-home .rt-profile-item--intern + .rt-profile-item--intern {
  border-top: 1px dashed #dbe7f5;
  padding-top: 10px;
}

.rt-home .rt-profile-top {
  display: flex;
  align-items: baseline;
  gap: 10px;
}

.rt-home .rt-profile-company {
  margin: 0;
  color: #0f172a;
  font-weight: 700;
  line-height: 1.45;
}

.rt-home .rt-profile-time {
  margin-left: auto;
  color: #1e3a8a;
  font-size: 0.88rem;
  font-weight: 700;
  white-space: nowrap;
  text-align: right;
  font-family: var(--rt-hud-font);
}

.rt-home .rt-spotlight {
  display: inline-block;
  margin-left: 0;
  padding: 1px 7px;
  border-radius: 999px;
  border: 1px solid #fda4af;
  background: #fff1f2;
  color: #be123c;
  font-weight: 800;
}

.rt-home .rt-section-title {
  border: 0;
  padding: 0;
  margin: 22px 0 12px;
  color: var(--rt-ink);
  font-size: 1.16rem;
  display: flex;
  align-items: center;
  gap: 8px;
  font-family: var(--rt-hud-font);
  letter-spacing: 0.02em;
  position: relative;
}

.rt-home .rt-section-title::after {
  content: attr(data-hud);
  margin-left: auto;
  padding: 2px 8px;
  border: 1px solid rgba(244, 114, 182, 0.36);
  color: var(--rt-magenta);
  font-size: 0.58rem;
  font-weight: 800;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  background: linear-gradient(135deg, rgba(244, 114, 182, 0.07) 0%, rgba(34, 211, 238, 0.06) 100%);
  box-shadow: 0 0 12px rgba(244, 114, 182, 0.12);
}

.rt-home .rt-reveal {
  opacity: 0;
  transform: translateY(16px);
  transition: opacity .56s ease, transform .56s ease;
}

.rt-home .rt-reveal.is-inview {
  opacity: 1;
  transform: translateY(0);
}

.rt-home .rt-title-glitch {
  position: relative;
  display: inline-block;
  font-weight: 800;
  letter-spacing: 0.02em;
}

.rt-home .rt-title-glitch::before,
.rt-home .rt-title-glitch::after {
  content: attr(data-text);
  position: absolute;
  left: 0;
  top: 0;
  opacity: 0;
  pointer-events: none;
}

.rt-home .rt-title-glitch::before {
  color: #22d3ee;
  text-shadow: 0 0 12px rgba(34, 211, 238, 0.72);
}

.rt-home .rt-title-glitch::after {
  color: #f472b6;
  text-shadow: 0 0 12px rgba(244, 114, 182, 0.6);
}

.rt-home .rt-section-title:hover .rt-title-glitch::before {
  opacity: 0.75;
  animation: rt-glitch-a .36s steps(2, end) 1;
}

.rt-home .rt-section-title:hover .rt-title-glitch::after {
  opacity: 0.68;
  animation: rt-glitch-b .36s steps(2, end) 1;
}

.rt-home .rt-note {
  margin: 0 0 10px;
  color: #1f2937;
  font-size: 0.93rem;
}

.rt-home .rt-note strong {
  color: #0f172a;
  font-weight: 800;
}

.rt-home .rt-note-term {
  font-weight: 600;
}

.rt-home[data-theme="dark"] .rt-note strong {
  color: #f1f5f9;
}

.rt-home .rt-news-zone,
.rt-home .rt-awards-zone,
.rt-home .rt-pubs-zone {
  border-color: var(--rt-panel-border);
  background: var(--rt-panel-bg);
  box-shadow: var(--rt-panel-shadow);
}

.rt-home .rt-timeline li,
.rt-home .rt-award {
  border-color: var(--rt-panel-inner-border);
  background: var(--rt-item-bg);
}

.rt-home .rt-timeline {
  list-style: none;
  margin: 0;
  padding: 4px 2px 4px 24px;
  display: grid;
  gap: 12px;
  position: relative;
}

.rt-home .rt-scroll-win {
  max-height: 468px;
  overflow-y: auto;
  overflow-x: hidden;
  overscroll-behavior-y: auto;
  padding: 0 8px 0 2px;
  scrollbar-width: thin;
  scrollbar-color: rgba(59, 130, 246, 0.55) transparent;
  -webkit-mask-image: linear-gradient(180deg, transparent 0, #000 14px, #000 calc(100% - 22px), transparent 100%);
          mask-image: linear-gradient(180deg, transparent 0, #000 14px, #000 calc(100% - 22px), transparent 100%);
}

.rt-home .rt-news-scroll {
  max-height: 535px;
}

.rt-home .rt-scroll-win::-webkit-scrollbar {
  width: 7px;
}

.rt-home .rt-scroll-win::-webkit-scrollbar-track {
  background: transparent;
}

.rt-home .rt-scroll-win::-webkit-scrollbar-thumb {
  background: linear-gradient(180deg, rgba(56, 189, 248, 0.7), rgba(59, 130, 246, 0.7));
  border-radius: 999px;
}

.rt-home .rt-scroll-win::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(180deg, rgba(56, 189, 248, 0.95), rgba(59, 130, 246, 0.95));
}

.rt-home .rt-timeline::before {
  content: "";
  position: absolute;
  left: 8px;
  top: 8px;
  bottom: 8px;
  width: 2px;
  border-radius: 999px;
  background: linear-gradient(180deg, rgba(56, 189, 248, 0.22) 0%, rgba(59, 130, 246, 0.88) 45%, rgba(14, 165, 233, 0.25) 100%);
  box-shadow: 0 0 10px rgba(56, 189, 248, 0.5);
}

.rt-home .rt-timeline::after {
  content: "";
  position: absolute;
  left: 7px;
  width: 4px;
  height: 50px;
  border-radius: 999px;
  background: linear-gradient(180deg, rgba(224, 242, 254, 0) 0%, rgba(224, 242, 254, 0.95) 50%, rgba(224, 242, 254, 0) 100%);
  box-shadow: 0 0 14px rgba(125, 211, 252, 0.82);
  animation: rt-rail-flow 5.8s linear infinite;
}

.rt-home .rt-news-zone {
  position: relative;
  border-radius: 16px;
  padding: 14px;
  margin-bottom: 6px;
  overflow: hidden;
  isolation: isolate;
  background: var(--rt-panel-bg);
  border: 1px solid var(--rt-panel-border);
  box-shadow: var(--rt-panel-shadow);
}

.rt-home .rt-news-zone::before {
  content: "";
  position: absolute;
  width: 280px;
  height: 280px;
  border-radius: 999px;
  top: -130px;
  right: -90px;
  background: radial-gradient(circle, rgba(37, 99, 235, 0.3) 0%, rgba(37, 99, 235, 0) 68%);
  filter: blur(4px);
  animation: rt-news-float 9s ease-in-out infinite;
  z-index: -1;
}

.rt-home .rt-news-zone::after {
  content: "";
  position: absolute;
  width: 220px;
  height: 220px;
  border-radius: 999px;
  bottom: -110px;
  left: -70px;
  background: radial-gradient(circle, rgba(14, 165, 233, 0.26) 0%, rgba(14, 165, 233, 0) 72%);
  filter: blur(3px);
  animation: rt-news-float 12s ease-in-out infinite reverse;
  z-index: -1;
}

.rt-home .rt-news-zone .rt-note {
  margin-bottom: 12px;
}

.rt-home .rt-timeline li {
  background: var(--rt-item-bg);
  border: 1px solid var(--rt-panel-inner-border);
  border-radius: 12px;
  padding: 12px 14px;
  position: relative;
  display: grid;
  grid-template-columns: 116px minmax(0, 1fr);
  column-gap: 12px;
  align-items: start;
  box-shadow: 0 10px 18px rgba(148, 163, 184, 0.14);
  transition: transform .22s ease, box-shadow .25s ease, border-color .25s ease;
  backdrop-filter: blur(5px);
  cursor: pointer;
}

.rt-home .rt-timeline li:hover {
  transform: translateY(-3px) scale(1.018);
  box-shadow: 0 0 18px rgba(244, 114, 182, 0.14), 0 18px 30px rgba(96, 165, 250, 0.22);
  border-color: rgba(244, 114, 182, 0.48);
}

.rt-home .rt-timeline li:active {
  transform: translateY(-1px) scale(1.01);
}

.rt-home .rt-timeline li::before {
  content: "";
  position: absolute;
  left: -21px;
  top: 50%;
  width: 12px;
  height: 12px;
  border-radius: 999px;
  transform: translateY(-50%);
  border: 2px solid #38bdf8;
  background: #e0f2fe;
  box-shadow: 0 0 0 2px rgba(191, 219, 254, 0.45), 0 0 14px rgba(56, 189, 248, 0.78);
  animation: rt-node-pulse 2.4s ease-in-out infinite;
}

.rt-home .rt-timeline li::after {
  content: "";
  position: absolute;
  top: -18px;
  right: -14px;
  width: 84px;
  height: 84px;
  border-radius: 999px;
  background: radial-gradient(circle, rgba(191, 219, 254, 0.5) 0%, rgba(191, 219, 254, 0) 70%);
  opacity: 0;
  transition: opacity .25s ease;
}

.rt-home .rt-timeline li:hover::after {
  opacity: 1;
}

.rt-home .rt-timeline li:nth-child(2n)::before {
  animation-delay: .35s;
}

.rt-home .rt-timeline li:nth-child(3n)::before {
  animation-delay: .68s;
}

.rt-home .rt-time {
  display: inline-flex;
  align-items: center;
  justify-content: flex-start;
  min-height: 30px;
  font-size: 0.76rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--rt-blue);
  font-weight: 700;
  margin-bottom: 0;
  padding: 2px 10px;
  border-radius: 999px;
  border: 1px solid #bfdbfe;
  background: #eff6ff;
  font-family: var(--rt-hud-font);
}

.rt-home .rt-news-text {
  color: #334155;
  line-height: 1.52;
}

.rt-home .rt-news-text strong {
  color: #1d4ed8;
}

.rt-home .rt-award-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}

.rt-home .rt-awards-zone {
  position: relative;
  border-radius: 16px;
  padding: 14px;
  margin-bottom: 6px;
  overflow: hidden;
  isolation: isolate;
  background: var(--rt-panel-bg);
  border: 1px solid var(--rt-panel-border);
  box-shadow: var(--rt-panel-shadow);
}

.rt-home .rt-awards-zone::before {
  content: "";
  position: absolute;
  width: 260px;
  height: 260px;
  border-radius: 999px;
  top: -120px;
  right: -85px;
  background: radial-gradient(circle, rgba(251, 146, 60, 0.28) 0%, rgba(251, 146, 60, 0) 70%);
  filter: blur(3px);
  animation: rt-news-float 10s ease-in-out infinite;
  z-index: -1;
}

.rt-home .rt-awards-zone::after {
  content: "";
  position: absolute;
  width: 220px;
  height: 220px;
  border-radius: 999px;
  bottom: -100px;
  left: -70px;
  background: radial-gradient(circle, rgba(245, 158, 11, 0.24) 0%, rgba(245, 158, 11, 0) 72%);
  filter: blur(3px);
  animation: rt-news-float 12s ease-in-out infinite reverse;
  z-index: -1;
}

.rt-home .rt-award {
  border: 1px solid var(--rt-panel-inner-border);
  background: var(--rt-item-bg);
  border-radius: 12px;
  padding: 12px;
  transition: transform .22s ease, box-shadow .24s ease, border-color .22s ease;
  box-shadow: 0 10px 18px rgba(251, 146, 60, 0.10);
  backdrop-filter: blur(4px);
  cursor: pointer;
}

.rt-home .rt-award:hover {
  transform: translateY(-3px) scale(1.015);
  border-color: rgba(250, 204, 21, 0.72);
  box-shadow: 0 0 18px rgba(250, 204, 21, 0.16), 0 18px 28px rgba(251, 146, 60, 0.18);
}

.rt-home .rt-award strong {
  color: #7c2d12;
}

.rt-home .rt-service {
  border-left: 4px solid var(--rt-accent);
  background: #fff9f3;
  border-radius: 10px;
  padding: 10px 12px;
  color: #7c2d12;
  margin-top: 8px;
}

.rt-home .rt-award-collapse {
  margin-top: 12px;
  border: 1px dashed #f2c9ad;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.72);
  overflow: hidden;
}

.rt-home .rt-award-collapse summary {
  list-style: none;
  cursor: pointer;
  padding: 12px 14px;
  font-weight: 700;
  color: #9a3412;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  font-family: var(--rt-hud-font);
}

.rt-home .rt-award-collapse summary::-webkit-details-marker {
  display: none;
}

.rt-home .rt-award-collapse summary::after {
  content: "+";
  font-size: 1.1rem;
  line-height: 1;
  transition: transform .22s ease;
}

.rt-home .rt-award-collapse[open] summary::after {
  content: "-";
}

.rt-home .rt-award-list {
  margin: 0;
  padding: 0 14px 14px 24px;
}

.rt-home .rt-award-list li {
  margin: 0 0 8px;
  color: #7c2d12;
}

.rt-home .rt-pub-years {
  display: grid;
  gap: 18px;
  max-height: 520px;
}

.rt-home .rt-pubs-zone {
  position: relative;
  border-radius: 16px;
  padding: 14px;
  margin-bottom: 6px;
  overflow: hidden;
  isolation: isolate;
  background: var(--rt-panel-bg);
  border: 1px solid var(--rt-panel-border);
  box-shadow: var(--rt-panel-shadow);
}

.rt-home .rt-pubs-zone::before {
  content: "";
  position: absolute;
  width: 260px;
  height: 260px;
  border-radius: 999px;
  top: -120px;
  right: -85px;
  background: radial-gradient(circle, rgba(59, 130, 246, 0.28) 0%, rgba(59, 130, 246, 0) 70%);
  filter: blur(3px);
  animation: rt-news-float 10.5s ease-in-out infinite;
  z-index: -1;
}

.rt-home .rt-pubs-zone::after {
  content: "";
  position: absolute;
  width: 220px;
  height: 220px;
  border-radius: 999px;
  bottom: -100px;
  left: -70px;
  background: radial-gradient(circle, rgba(14, 165, 233, 0.24) 0%, rgba(14, 165, 233, 0) 72%);
  filter: blur(3px);
  animation: rt-news-float 11.8s ease-in-out infinite reverse;
  z-index: -1;
}

.rt-home .rt-pub-year {
  display: grid;
  grid-template-columns: 62px 1fr;
  gap: 14px;
  align-items: start;
}

.rt-home .rt-pub-year-label {
  position: sticky;
  top: 18px;
  display: flex;
  justify-content: flex-end;
  padding-top: 4px;
}

.rt-home .rt-pub-year-num {
  font-family: var(--rt-hud-font);
  font-size: 1.06rem;
  font-weight: 800;
  letter-spacing: 0.04em;
  color: #1d4ed8;
  padding: 2px 8px;
  border-right: 2px solid rgba(59, 130, 246, 0.5);
}

.rt-home[data-theme="dark"] .rt-pub-year-num {
  color: #7dd3fc;
  border-right-color: rgba(56, 189, 248, 0.55);
}

.rt-home .rt-pub-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 4px;
}

.rt-home .rt-pub-item {
  position: relative;
  padding: 11px 12px 11px 15px;
  border-radius: 10px;
  border: 1px solid transparent;
  transition: background .2s ease, border-color .2s ease, transform .2s ease;
}

.rt-home .rt-pub-item::before {
  content: "";
  position: absolute;
  left: 3px;
  top: 14px;
  bottom: 14px;
  width: 2px;
  border-radius: 2px;
  background: linear-gradient(180deg, rgba(59, 130, 246, 0.55), rgba(14, 165, 233, 0.25));
  opacity: 0.45;
  transition: opacity .2s ease, box-shadow .2s ease;
}

.rt-home .rt-pub-item:hover {
  background: var(--rt-item-bg);
  border-color: var(--rt-panel-inner-border);
  transform: translateX(2px);
}

.rt-home .rt-pub-item:hover::before {
  opacity: 1;
  box-shadow: 0 0 8px rgba(59, 130, 246, 0.45);
}

.rt-home .rt-pub-title {
  display: block;
  font-size: 0.98rem;
  line-height: 1.4;
  color: #0f172a;
  font-weight: 720;
  text-decoration: none;
  margin-bottom: 3px;
}

.rt-home .rt-pub-tags {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 7px;
}

.rt-home .rt-pub-title:hover {
  color: #1d4ed8;
  text-decoration: underline;
  text-underline-offset: 3px;
}

.rt-home[data-theme="dark"] .rt-pub-title {
  color: #e2e8f0;
}

.rt-home[data-theme="dark"] .rt-pub-title:hover {
  color: #7dd3fc;
}

.rt-home .rt-pub-badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  height: 19px;
  padding: 0 8px;
  border-radius: 999px;
  font-size: 0.62rem;
  font-weight: 800;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  font-family: var(--rt-hud-font);
  white-space: nowrap;
  transform: translateY(-1px);
}

.rt-home .rt-pub-badge--venue {
  border: 1px solid #c7d8eb;
  background: #f1f6fd;
  color: #1e40af;
}

.rt-home .rt-pub-badge--accepted {
  border: 1px solid #86efac;
  background: linear-gradient(135deg, #fefce8 0%, #dcfce7 100%);
  color: #166534;
}

.rt-home .rt-pub-badge--review {
  border: 1px solid #f0abfc;
  background: linear-gradient(135deg, #fdf4ff 0%, #cffafe 100%);
  color: #86198f;
}

.rt-home[data-theme="dark"] .rt-pub-badge--venue {
  border-color: rgba(125, 211, 252, 0.4);
  background: linear-gradient(135deg, rgba(30, 41, 59, 0.9) 0%, rgba(15, 23, 42, 0.94) 100%);
  color: #bae6fd;
}

.rt-home[data-theme="dark"] .rt-pub-badge--accepted {
  border-color: rgba(134, 239, 172, 0.55);
  background: linear-gradient(135deg, rgba(20, 83, 45, 0.5) 0%, rgba(15, 23, 42, 0.92) 100%);
  color: #86efac;
}

.rt-home[data-theme="dark"] .rt-pub-badge--review {
  border-color: rgba(244, 114, 182, 0.6);
  background: linear-gradient(135deg, rgba(88, 28, 135, 0.48) 0%, rgba(15, 23, 42, 0.92) 100%);
  color: #f9a8d4;
}

.rt-home .rt-pub-authors {
  margin: 0 0 5px;
  font-size: 0.8rem;
  line-height: 1.5;
  color: #475569;
}

.rt-home .rt-pub-authors strong {
  color: #0f172a;
  font-weight: 800;
}

.rt-home .rt-visitor-wrap {
  display: grid;
  grid-template-columns: 1fr;
  gap: 10px;
  max-width: 760px;
  margin: 6px auto 0;
}

.rt-home .rt-visitor-terminal {
  border: 1px solid rgba(56, 189, 248, 0.44);
  border-radius: 0;
  clip-path: polygon(0 0, calc(100% - 14px) 0, 100% 14px, 100% 100%, 0 100%);
  background: linear-gradient(145deg, rgba(8, 12, 24, 0.92) 0%, rgba(15, 23, 42, 0.86) 100%);
  box-shadow: 0 0 0 1px rgba(56, 189, 248, 0.16), inset 0 0 0 1px rgba(125, 211, 252, 0.18), 0 14px 26px rgba(2, 8, 23, 0.32);
  padding: 10px;
  overflow: hidden;
}

.rt-home .rt-visitor-terminal-body {
  display: grid;
  grid-template-columns: minmax(0, 1.1fr) minmax(220px, 0.9fr);
  gap: 10px;
  align-items: stretch;
  margin-top: 10px;
}

.rt-home .rt-console-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
  border: 1px solid rgba(56, 189, 248, 0.5);
  background: linear-gradient(135deg, rgba(2, 6, 23, 0.86) 0%, rgba(15, 23, 42, 0.78) 100%);
  border-radius: 8px;
  padding: 7px 9px;
  box-shadow: 0 0 0 1px rgba(125, 211, 252, 0.18) inset;
}

.rt-home .rt-console-chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  border: 1px solid rgba(125, 211, 252, 0.42);
  background: linear-gradient(135deg, rgba(30, 41, 59, 0.94) 0%, rgba(15, 23, 42, 0.9) 100%);
  color: #dbeafe;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 0.74rem;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  white-space: nowrap;
  font-family: var(--rt-hud-font);
}

.rt-home .rt-console-chip--online {
  border-color: rgba(74, 222, 128, 0.6);
  color: #bbf7d0;
}

.rt-home .rt-console-dot {
  width: 7px;
  height: 7px;
  border-radius: 999px;
  background: #4ade80;
  box-shadow: 0 0 8px rgba(74, 222, 128, 0.92);
  animation: rt-online-pulse 1.8s ease-in-out infinite;
}

.rt-home .rt-visitor-card {
  border: 1px solid rgba(56, 189, 248, 0.45);
  border-radius: 0;
  clip-path: polygon(0 0, calc(100% - 14px) 0, 100% 14px, 100% 100%, 0 100%);
  background: linear-gradient(145deg, rgba(15, 23, 42, 0.72) 0%, rgba(30, 41, 59, 0.66) 100%);
  padding: 10px;
  text-align: center;
  color: #dbeafe;
  position: relative;
  overflow: hidden;
  box-shadow: 0 0 0 1px rgba(56, 189, 248, 0.14), inset 0 0 0 1px rgba(125, 211, 252, 0.18);
  transition: transform .22s ease, box-shadow .24s ease, border-color .22s ease;
}

.rt-home .rt-visitor-card:hover {
  transform: translateY(-2px) scale(1.006);
  border-color: rgba(125, 211, 252, 0.95);
  box-shadow: 0 0 0 1px rgba(125, 211, 252, 0.3), inset 0 0 0 1px rgba(186, 230, 253, 0.22), 0 0 16px rgba(56, 189, 248, 0.18);
}

.rt-home .rt-visitor-card::before,
.rt-home .rt-service-card::before,
.rt-home .rt-counter-card::before {
  content: "";
  position: absolute;
  left: 12px;
  right: 12px;
  top: 10px;
  height: 2px;
  border-radius: 999px;
  background: linear-gradient(90deg, rgba(34, 211, 238, 0.24) 0%, rgba(224, 242, 254, 0.9) 48%, rgba(59, 130, 246, 0.24) 100%);
  box-shadow: 0 0 10px rgba(34, 211, 238, 0.45);
}

.rt-home .rt-map-caption {
  font-size: 0.78em;
  color: #93c5fd;
  margin-top: 6px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-family: var(--rt-hud-font);
}

.rt-home .rt-visitor-map {
  padding: 10px;
}

.rt-home .rt-map-embed {
  max-width: 360px;
  margin: 0 auto;
  border: 1px solid rgba(125, 211, 252, 0.3);
  border-radius: 8px;
  padding: 6px;
  background: linear-gradient(135deg, rgba(15, 23, 42, 0.62) 0%, rgba(15, 23, 42, 0.3) 100%);
}

.rt-home .rt-map-embed img,
.rt-home .rt-map-embed canvas,
.rt-home .rt-map-embed iframe {
  max-width: 100% !important;
  height: auto !important;
}

.rt-home .rt-visitor-bottom {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 10px;
}

.rt-home .rt-visitor-terminal .rt-visitor-bottom {
  grid-template-columns: 1fr;
}

.rt-home .rt-service-card {
  border: 1px solid rgba(56, 189, 248, 0.42);
  border-radius: 0;
  clip-path: polygon(0 0, calc(100% - 14px) 0, 100% 14px, 100% 100%, 0 100%);
  background: linear-gradient(145deg, rgba(15, 23, 42, 0.72) 0%, rgba(30, 41, 59, 0.66) 100%);
  color: #dbeafe;
  padding: 13px 12px;
  position: relative;
  overflow: hidden;
  box-shadow: 0 0 0 1px rgba(56, 189, 248, 0.14), inset 0 0 0 1px rgba(125, 211, 252, 0.18);
  transition: transform .22s ease, box-shadow .24s ease, border-color .22s ease;
}

.rt-home .rt-service-card:hover {
  transform: translateY(-2px) scale(1.006);
  border-color: rgba(125, 211, 252, 0.95);
  box-shadow: 0 0 0 1px rgba(125, 211, 252, 0.3), inset 0 0 0 1px rgba(186, 230, 253, 0.22), 0 0 16px rgba(56, 189, 248, 0.18);
}

.rt-home .rt-service-title {
  margin: 0 0 6px;
  font-size: 0.8rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #7dd3fc;
  font-weight: 800;
  font-family: var(--rt-hud-font);
}

.rt-home .rt-service-text {
  margin: 0;
  color: #dbeafe;
  line-height: 1.5;
  font-size: 0.93rem;
}

.rt-home .rt-counter-card {
  border: 1px solid rgba(56, 189, 248, 0.54);
  border-radius: 0;
  clip-path: polygon(0 0, calc(100% - 14px) 0, 100% 14px, 100% 100%, 0 100%);
  background: linear-gradient(135deg, rgba(2, 6, 23, 0.9) 0%, rgba(30, 58, 138, 0.72) 56%, rgba(37, 99, 235, 0.58) 100%);
  color: #eff6ff;
  text-align: center;
  padding: 13px 12px;
  position: relative;
  overflow: hidden;
  box-shadow: 0 0 0 1px rgba(56, 189, 248, 0.14), inset 0 0 0 1px rgba(125, 211, 252, 0.18);
  transition: transform .22s ease, box-shadow .24s ease;
}

.rt-home .rt-counter-card:hover {
  transform: translateY(-2px) scale(1.006);
  box-shadow: 0 0 0 1px rgba(125, 211, 252, 0.32), inset 0 0 0 1px rgba(186, 230, 253, 0.24), 0 0 18px rgba(56, 189, 248, 0.2);
}

.rt-home .rt-counter-title {
  font-size: 0.76rem;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  opacity: 0.85;
  font-family: var(--rt-hud-font);
}

.rt-home .rt-counter-value {
  font-size: 1.82rem;
  font-weight: 700;
  margin: 2px 0;
  font-family: var(--rt-hud-font);
}

.rt-home .rt-counter-label {
  font-size: 0.86rem;
  opacity: 0.85;
}

@keyframes rt-news-float {
  0% {
    transform: translate3d(0, 0, 0) scale(1);
  }
  50% {
    transform: translate3d(0, -12px, 0) scale(1.06);
  }
  100% {
    transform: translate3d(0, 0, 0) scale(1);
  }
}

@keyframes rt-wave {
  0% { transform: rotate(0deg) scale(1); filter: drop-shadow(0 0 0 rgba(14, 165, 233, 0)); }
  10% { transform: rotate(14deg) scale(1.03); filter: drop-shadow(0 0 6px rgba(14, 165, 233, 0.55)); }
  20% { transform: rotate(-8deg) scale(1.02); filter: drop-shadow(0 0 8px rgba(56, 189, 248, 0.48)); }
  30% { transform: rotate(12deg) scale(1.04); filter: drop-shadow(0 0 9px rgba(56, 189, 248, 0.52)); }
  40% { transform: rotate(-5deg) scale(1.02); filter: drop-shadow(0 0 7px rgba(14, 165, 233, 0.45)); }
  50% { transform: rotate(8deg) scale(1.03); filter: drop-shadow(0 0 8px rgba(56, 189, 248, 0.45)); }
  60% { transform: rotate(0deg) scale(1); filter: drop-shadow(0 0 4px rgba(14, 165, 233, 0.3)); }
  100% { transform: rotate(0deg) scale(1); filter: drop-shadow(0 0 0 rgba(14, 165, 233, 0)); }
}

@keyframes rt-glitch-a {
  0% { transform: translate(0, 0); clip-path: inset(0 0 0 0); }
  35% { transform: translate(-2px, -1px); clip-path: inset(15% 0 62% 0); }
  65% { transform: translate(2px, 1px); clip-path: inset(58% 0 14% 0); }
  100% { transform: translate(0, 0); clip-path: inset(0 0 0 0); }
}

@keyframes rt-glitch-b {
  0% { transform: translate(0, 0); clip-path: inset(0 0 0 0); }
  40% { transform: translate(2px, 1px); clip-path: inset(8% 0 68% 0); }
  70% { transform: translate(-2px, -1px); clip-path: inset(64% 0 10% 0); }
  100% { transform: translate(0, 0); clip-path: inset(0 0 0 0); }
}

@keyframes rt-rail-flow {
  0% { top: 6px; opacity: 0; }
  12% { opacity: 1; }
  88% { opacity: 1; }
  100% { top: calc(100% - 56px); opacity: 0; }
}

@keyframes rt-node-pulse {
  0% { box-shadow: 0 0 0 2px rgba(191, 219, 254, 0.38), 0 0 8px rgba(56, 189, 248, 0.52); }
  50% { box-shadow: 0 0 0 4px rgba(125, 211, 252, 0.24), 0 0 16px rgba(56, 189, 248, 0.9); }
  100% { box-shadow: 0 0 0 2px rgba(191, 219, 254, 0.38), 0 0 8px rgba(56, 189, 248, 0.52); }
}

@keyframes rt-online-pulse {
  0% { box-shadow: 0 0 4px rgba(74, 222, 128, 0.65); opacity: .75; }
  50% { box-shadow: 0 0 10px rgba(74, 222, 128, 1); opacity: 1; }
  100% { box-shadow: 0 0 4px rgba(74, 222, 128, 0.65); opacity: .75; }
}

@keyframes rt-cyber-scan {
  0% {
    transform: translateX(-35vw) rotate(-11deg);
    opacity: 0;
  }
  14% {
    opacity: 0.88;
  }
  65% {
    opacity: 0.35;
  }
  100% {
    transform: translateX(92vw) rotate(-11deg);
    opacity: 0;
  }
}

@keyframes rt-data-drift {
  0% {
    background-position: 0 0, 0 0, 0 0;
  }
  100% {
    background-position: 172px 0, 0 124px, 46px 46px;
  }
}

@media (max-width: 900px) {
  .rt-theme-toggle {
    right: 10px;
    top: 10px;
    padding: 3px;
  }

  .rt-theme-option {
    min-width: 50px;
    padding: 5px 8px;
    font-size: 0.68rem;
  }

  .rt-home .rt-jump-nav {
    display: flex;
    gap: 8px;
    overflow-x: auto;
    overscroll-behavior-x: contain;
    scroll-snap-type: x proximity;
    -webkit-overflow-scrolling: touch;
    padding: 16px 8px 12px;
  }

  .rt-home .rt-jump-nav::-webkit-scrollbar {
    height: 4px;
  }

  .rt-home .rt-jump-nav::-webkit-scrollbar-thumb {
    background: rgba(125, 211, 252, 0.55);
    border-radius: 999px;
  }

  .rt-home .rt-jump-item {
    flex: 0 0 auto;
    min-width: 132px;
    padding: 9px 10px;
    white-space: nowrap;
    scroll-snap-align: start;
  }

  .rt-home .rt-award-grid,
  .rt-home .rt-visitor-wrap,
  .rt-home .rt-visitor-bottom,
  .rt-home .rt-visitor-terminal-body {
    grid-template-columns: 1fr;
  }

  .rt-home .rt-profile-item {
    grid-template-columns: 1fr;
    gap: 4px;
  }

  .rt-home .rt-pub-year {
    grid-template-columns: 1fr;
    gap: 6px;
  }

  .rt-home .rt-pub-year-label {
    position: static;
    justify-content: flex-start;
    padding-top: 0;
  }

  .rt-home .rt-pub-year-num {
    border-right: 0;
    border-bottom: 2px solid rgba(59, 130, 246, 0.5);
    padding: 0 0 3px;
  }
}

@media (max-width: 640px) {
  .rt-home .rt-overview-card {
    padding: 15px 14px 14px;
  }

  .rt-home .rt-overview-title {
    font-size: 1.34rem;
  }

  .rt-home .rt-jump-item {
    min-width: 124px;
    font-size: 0.82rem;
  }

  .rt-home .rt-section-title::after {
    display: none;
  }

  .rt-home .rt-timeline li {
    grid-template-columns: 1fr;
    row-gap: 8px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .rt-cyber-bg,
  .rt-home .rt-news-zone::before,
  .rt-home .rt-news-zone::after,
  .rt-cyber-bg::before,
  .rt-cyber-bg::after {
    animation: none;
  }

  .rt-home .rt-timeline li {
    transition: none;
  }

  .rt-home .rt-timeline li:hover {
    transform: none;
  }

  .rt-home .rt-jump-item,
  .rt-home .rt-jump-item::before {
    transition: none;
  }

  .rt-home .rt-jump-item.is-active {
    transform: none;
  }

  .rt-home .rt-wave-hand {
    animation: none;
  }

  .rt-home .rt-timeline::after,
  .rt-home .rt-timeline li::before,
  .rt-home .rt-title-glitch::before,
  .rt-home .rt-title-glitch::after {
    animation: none;
  }

  .rt-home .rt-nav-progress-fill {
    transition: none;
  }

  .rt-home .rt-console-dot {
    animation: none;
  }

  .rt-home .rt-reveal {
    transition: none;
    opacity: 1;
    transform: none;
  }
}
</style>

<div class="rt-cyber-bg" aria-hidden="true"></div>
<div class="rt-film-layer" aria-hidden="true"></div>
<div class="rt-home">
  <div class="rt-theme-toggle" id="rt-theme-toggle" role="group" aria-label="Theme switch">
    <button class="rt-theme-option" type="button" data-theme-choice="light" aria-pressed="true">Light</button>
    <button class="rt-theme-option" type="button" data-theme-choice="dark" aria-pressed="false">Dark</button>
  </div>
  <nav class="rt-jump-nav" aria-label="Section Navigation">
    <span class="rt-nav-progress" aria-hidden="true"><span class="rt-nav-progress-fill"></span></span>
    <a class="rt-jump-item" href="#section-overview"><i class="fa fa-compass" aria-hidden="true"></i> Overview</a>
    <a class="rt-jump-item" href="#section-news"><i class="fa fa-bolt" aria-hidden="true"></i> News</a>
    <a class="rt-jump-item" href="#section-awards"><i class="fa fa-trophy" aria-hidden="true"></i> Awards</a>
    <a class="rt-jump-item" href="#section-pubs"><i class="fa fa-book" aria-hidden="true"></i> Publications</a>
    <a class="rt-jump-item" href="#section-visitor"><i class="fa fa-globe" aria-hidden="true"></i> Visitor</a>
  </nav>

  <section class="rt-top-intro" id="section-overview">
    <article class="rt-card rt-overview-card rt-tag-card rt-tag-pad rt-reveal">
      <span class="rt-corner-tag rt-corner-tag--blue">overview</span>
      <p class="rt-overview-name">Ruitong Liu</p>
      <p class="rt-intro-text">
        <span class="rt-welcome-line">Welcome to my homepage! <span class="rt-wave-hand" aria-hidden="true">👋</span></span><br>
        I am currently a master's student at the
        <a href="https://www.math.pku.edu.cn/index.htm">School of Mathematical Sciences</a>,
        <a href="https://www.pku.edu.cn/">Peking University</a>. My research primarily focuses on <strong>Large Language Models (LLMs)</strong> and <strong>Multimodal Large Language Models (MLLMs)</strong>, with particular interests in multimodal reasoning, reinforcement learning and alignment, AI agents, LLM knowledge editing, and formal reasoning. My current research centers on complex reasoning optimization, reinforcement learning framework design, LLM knowledge editing and augmentation, Lean4 prove, as well as reliable agent systems for real-world applications. I am also interested in World Models and am actively exploring this direction.<br> Now i am interning in Beijing. If you are interested in academic cooperation or exchanges in related fields, please feel free to contact me via email at any time!
      </p>
      <div class="rt-focus-row">
        <span class="rt-focus-pill">LLM/MLLM Training (Full-Stack)</span>
        <span class="rt-focus-pill">Agent</span>
        <span class="rt-focus-pill">Reasoning</span>
        <span class="rt-focus-pill">World Model</span>
        <span class="rt-focus-pill">Formal Math (Lean)</span>
        <span class="rt-focus-pill">Unify</span>
        <span class="rt-focus-pill">LLM Edit</span>
      </div>
      <div class="rt-chip-row">
        <a class="rt-chip" href="mailto:15668672116@163.com"><i class="fa fa-envelope" aria-hidden="true"></i> 15668672116@163.com</a>
        <a class="rt-chip" href="mailto:ruitong.jerry@gmail.com"><i class="fa fa-envelope-o" aria-hidden="true"></i> ruitong.jerry@gmail.com</a>
        <span class="rt-chip"><i class="fa fa-commenting" aria-hidden="true"></i> WeChat: ruitong_jerry</span>
      </div>
      <div class="rt-overview-divider"></div>
      <div class="rt-profile-stack">
        <section class="rt-profile-block rt-tag-card rt-tag-pad">
          <span class="rt-corner-tag rt-corner-tag--blue">education</span>
          <h3 class="rt-profile-head">Education</h3>
          <ul class="rt-profile-list">
            <li class="rt-profile-item">
              <div class="rt-profile-date">2026.09 - 2028.09</div>
              <div>
                <p class="rt-profile-main"><a href="https://www.math.pku.edu.cn/index.htm">School of Mathematical Sciences, Peking University</a></p>
                <p class="rt-profile-sub">Data Science and Big Data Technology (Graduate Studies, Planned)</p>
              </div>
            </li>
            <li class="rt-profile-item">
              <div class="rt-profile-date">2022.09 - 2026.07</div>
              <div>
                <p class="rt-profile-main"><a href="https://math.dlut.edu.cn/">School of Mathematical Sciences, Dalian University of Technology</a></p>
                <p class="rt-profile-sub">Mathematics and Applied Mathematics (B.S.)</p>
              </div>
            </li>
          </ul>
        </section>
        <section class="rt-profile-block rt-tag-card rt-tag-pad">
          <span class="rt-corner-tag rt-corner-tag--blue">intern</span>
          <h3 class="rt-profile-head">Intern</h3>
          <ul class="rt-profile-list rt-profile-list--intern">
            <li class="rt-profile-item rt-profile-item--logo">
              <div class="rt-profile-date">2026.02 - 2027.02</div>
              <div class="rt-profile-body">
                <p class="rt-profile-main"><a href="https://www.ubiquant.com/" target="_blank" rel="noopener noreferrer">Ubiquant</a> · Beijing</p>
              </div>
              <div class="rt-profile-logo">
                <img class="rt-logo-ubiquant" src="{{ '/images/logo-ubiquant.svg' | relative_url }}" alt="Ubiquant logo" loading="lazy">
              </div>
            </li>
            <li class="rt-profile-item rt-profile-item--logo">
              <div class="rt-profile-date">2025.09 - 2026.02</div>
              <div class="rt-profile-body">
                <p class="rt-profile-main"><a href="https://iaar.ac.cn/" target="_blank" rel="noopener noreferrer">IAAR</a> · Shanghai</p>
              </div>
              <div class="rt-profile-logo">
                <img src="{{ '/images/logo-originhub.png' | relative_url }}" alt="OriginHub (元枢智汇) logo" loading="lazy">
                <span class="rt-logo-sep" aria-hidden="true"></span>
                <img src="{{ '/images/logo-iaar.png' | relative_url }}" alt="IAAR logo" loading="lazy">
              </div>
            </li>
          </ul>
        </section>
      </div>
    </article>
  </section>

  <h2 class="rt-section-title rt-reveal" id="section-news" data-hud="LOG.01"><i class="fa fa-bolt" aria-hidden="true"></i><span class="rt-title-glitch" data-text="What's New">What's New</span></h2>
  <div class="rt-news-zone rt-tag-card rt-tag-pad rt-reveal">
    <span class="rt-corner-tag">news</span>
    <div class="rt-scroll-win rt-news-scroll">
    <ul class="rt-timeline">
      <li>
        <span class="rt-time">2026-11</span>
        <div class="rt-news-text">One paper was submitted to <strong>CVPR 2027</strong>.</div>
      </li>
      <li>
        <span class="rt-time">2026-09</span>
        <div class="rt-news-text">Three papers were submitted to <strong>ICLR 2027</strong>.</div>
      </li>
      <li>
        <span class="rt-time">2026-08</span>
        <div class="rt-news-text">🏆 Our team's specialized Prover achieved <strong>IMO Gold Medal</strong>-level performance, officially verified at <strong>IMO 2026</strong>!</div>
      </li>
      <li>
        <span class="rt-time">2026-07</span>
        <div class="rt-news-text">Two papers were submitted to <strong>AAAI 2027</strong>.</div>
      </li>
      <li>
        <span class="rt-time">2026-07</span>
        <div class="rt-news-text">Two papers were accepted by <strong>ACMMM 2026</strong>.</div>
      </li>
      <li>
        <span class="rt-time">2026-05</span>
        <div class="rt-news-text">One paper was submitted to <strong>TPAMI</strong>.</div>
      </li>
      <li>
        <span class="rt-time">2026-04</span>
        <div class="rt-news-text">Two papers were accepted by <strong>ACL 2026 (One Main, One Findings.)</strong>.</div>
      </li>
      <li>
        <span class="rt-time">2026-02</span>
        <div class="rt-news-text">A survey on LLM data preparation was accepted by <strong>JCST's 40th Anniversary Special Issue</strong>. Congratulations to all co-authors!</div>
      </li>
      <li>
        <span class="rt-time">2025-08</span>
        <div class="rt-news-text">One paper was submitted to <strong>TPAMI</strong>. Now Major Revision.</div>
      </li>
      <li>
        <span class="rt-time">2025-07</span>
        <div class="rt-news-text">I was pre-admitted to PKU through the postgraduate recommendation program (Bao Yan).</div>
      </li>
    </ul>
    </div>
  </div>

  <h2 class="rt-section-title rt-reveal" id="section-awards" data-hud="ACHV.02"><i class="fa fa-trophy" aria-hidden="true"></i><span class="rt-title-glitch" data-text="Awards">Awards</span></h2>
  <div class="rt-awards-zone rt-tag-card rt-tag-pad rt-reveal">
    <span class="rt-corner-tag rt-corner-tag--gold">awards</span>
    <div class="rt-award-grid">
      <article class="rt-award">
        <strong>2025 Model Excellent Communist Youth League Member</strong><br>
        Dalian University of Technology (only 7 undergraduates university-wide)
      </article>
      <article class="rt-award">
        <strong>2026 Liaoning Province Outstanding Graduate</strong><br>
        Provincial-level honor
      </article>
      <article class="rt-award">
        <strong>2024 Top 10 Volunteers</strong><br>
        Dalian University of Technology (all degree levels, only 10 students)
      </article>
      <article class="rt-award">
        <strong>2024 National Scholarship</strong><br>
        National-level competitive scholarship
      </article>
    </div>

    <details class="rt-award-collapse">
      <summary>Show All Awards & Honors</summary>
      <ul class="rt-award-list">
        <li>July 2026: Liaoning Province Outstanding Graduate (provincial-level honor)</li>
        <li>November 2025: Five-Star Volunteer, Dalian University of Technology (600+ volunteer hours in 3 years)</li>
        <li>October 2025: First-Class Academic Excellence Scholarship</li>
        <li>May 2025: Third Prize in the National Network Technology Track of the China University Computer Competition</li>
        <li>January 2025: Excellent League Cadre, School of Mathematical Sciences</li>
        <li>January 2025: Excellent Communist Youth League Member, Dalian University of Technology</li>
        <li>October 2024: Top 10 College Students, School of Mathematical Sciences (&lt;=2%)</li>
        <li>October 2024: Excellent Merit Student, Dalian University of Technology</li>
        <li>October 2024: Four individual scholarships (Spiritual Civilization, Social Work, Social Practice, Cultural &amp; Sports Activities)</li>
        <li>October 2024: First-Class Academic Excellence Scholarship</li>
        <li>September 2024: Top 10 Volunteers, School of Mathematical Sciences (&lt;=2%)</li>
        <li>July 2024: University-level Gold Award, China International Internet Plus Innovation &amp; Entrepreneurship Competition</li>
        <li>July 2024: Became a full member of CPC after one-year probation</li>
        <li>December 2023: Excellent Merit Student, Dalian University of Technology</li>
        <li>December 2023: Excellent Communist Youth League Member, Dalian University of Technology</li>
        <li>November 2023: Sunshine Education Scholarship</li>
        <li>November 2023: Practical team received a national-level award</li>
        <li>November 2023: Excellent Young Volunteer, Dalian University of Technology (&lt;=4%)</li>
        <li>October 2023: Four individual scholarships (Spiritual Civilization, Cultural &amp; Sports Activities, Scientific &amp; Technological Innovation, Social Practice)</li>
        <li>October 2023: Second-Class Academic Excellence Scholarship</li>
        <li>October 2023: Practical team won University-level Second Prize</li>
        <li>September 2023: Top 10 Volunteers, School of Mathematical Sciences (&lt;=2%)</li>
        <li>June 2023: First Prize, Dalian Mathematics Competition</li>
      </ul>
    </details>
  </div>

  <h2 class="rt-section-title rt-reveal" id="section-pubs" data-hud="PAPER.03"><i class="fa fa-book" aria-hidden="true"></i><span class="rt-title-glitch" data-text="Publications">Publications</span></h2>
  <p class="rt-note"><strong>*</strong>: <span class="rt-note-term">co-first authors</span>. &nbsp;<strong>#</strong>: <span class="rt-note-term">corresponding author</span>. &nbsp;<strong>&dagger;</strong>: <span class="rt-note-term">project leader</span>.</p>
  <div class="rt-pubs-zone rt-tag-card rt-tag-pad rt-reveal">
    <span class="rt-corner-tag rt-corner-tag--blue">publications</span>
    <div class="rt-pub-years rt-scroll-win">

      <section class="rt-pub-year">
        <div class="rt-pub-year-label"><span class="rt-pub-year-num">2027</span></div>
        <ol class="rt-pub-list">

          <li class="rt-pub-item">
            <span class="rt-pub-title">Toward Grounded Self-evolution of Vision-Language Models for Multi-Image Comparison</span>
            <p class="rt-pub-authors">Zihang Yu*, <strong>Ruitong Liu*&dagger;</strong>, Siyuan Li, Jiaxin Fang, Houlin Cheng, Zhenye Liu, Lai Wei, Wanling Guo, XinZe Yu, Shengchao Chen#</p>
            <div class="rt-pub-tags">
              <span class="rt-pub-badge rt-pub-badge--venue">CVPR 2027</span>
              <span class="rt-pub-badge rt-pub-badge--review">Under Review</span>
            </div>
          </li>

          <li class="rt-pub-item">
            <a class="rt-pub-title" href="https://arxiv.org/pdf/2610.14746">BridgeWAM: Bridging Video and Action Experts via Latent Bridge Queries</a>
            <p class="rt-pub-authors">Jiaxin Fang, <strong>Ruitong Liu</strong>, Zeyu Lai, Xingyu Wang, Mingyuan Jia, Pingyue Sheng, Weikang Wan, Mengdi Xu#, Yuxiang Gao#</p>
            <div class="rt-pub-tags">
              <span class="rt-pub-badge rt-pub-badge--venue">ICLR 2027</span>
              <span class="rt-pub-badge rt-pub-badge--review">Under Review</span>
            </div>
          </li>

          <li class="rt-pub-item">
            <a class="rt-pub-title" href="https://arxiv.org/abs/2611.02678">Reap: Uncovering Monte-carlo proof search with lightweight model</a>
            <p class="rt-pub-authors">Yutong Wang, Xuanzhi Ren, Tianyi Xu, <strong>Ruitong Liu</strong>, jd xu, Peihao Wu, Bryan Dai, Bin Dong</p>
            <div class="rt-pub-tags">
              <span class="rt-pub-badge rt-pub-badge--venue">ICLR 2027</span>
              <span class="rt-pub-badge rt-pub-badge--review">Under Review</span>
            </div>
          </li>

          <li class="rt-pub-item">
            <span class="rt-pub-title">From Prediction to Evidence: Authority-Aware Reasoning for Open-World Question Answering over Knowledge Graphs</span>
            <p class="rt-pub-authors">Yuqian Gao, Zuowei Zhang, <strong>Ruitong Liu</strong>, Jingyi Kang, Te Sun, Junxi Wang, Youyuan Zhang, Enhao Gu, Zhihao Chen, Siyuan Li#</p>
            <div class="rt-pub-tags">
              <span class="rt-pub-badge rt-pub-badge--venue">AAAI 2027</span>
              <span class="rt-pub-badge rt-pub-badge--review">Under Review</span>
            </div>
          </li>

        </ol>
      </section>

      <section class="rt-pub-year">
        <div class="rt-pub-year-label"><span class="rt-pub-year-num">2026</span></div>
        <ol class="rt-pub-list">

          <li class="rt-pub-item">
            <a class="rt-pub-title" href="https://openreview.net/forum?id=y2cvGUIjjT&referrer=%5Bthe%20profile%20of%20Ruitong%20Liu%5D(%2Fprofile%3Fid%3D~Ruitong_Liu4)">Evolving Beyond Snapshots: Harmonizing Structure and Sequence via Entity State Tuning for Temporal Knowledge Graph Forecasting</a>
            <p class="rt-pub-authors">Siyuan Li#*, Yunjia Wu*, yiyong xiao*, Huang Pingyang, Peize Li, <strong>Ruitong Liu#</strong>, Yan Wen, Te Sun</p>
            <div class="rt-pub-tags">
              <span class="rt-pub-badge rt-pub-badge--venue">ACL 2026 Main</span>
              <span class="rt-pub-badge rt-pub-badge--accepted">Accepted</span>
            </div>
          </li>
          
          <li class="rt-pub-item">
            <a class="rt-pub-title" href="https://openreview.net/forum?id=GUlV71sobA&referrer=%5Bthe%20profile%20of%20Ruitong%20Liu%5D(%2Fprofile%3Fid%3D~Ruitong_Liu4)">Rethinking Text-to-SQL: Dynamic Multi-turn SQL Interaction for Real-world Database Exploration</a>
            <p class="rt-pub-authors">Linzhuang Sun*, Tianyu Guo*, Hao Liang*, <strong>Ruitong Liu</strong>, Yuying Li, Qifeng Cai, Jingxuan Wei, Yuchen Wu, Bihui Yu, Xiangxiang Zhang, Wentao Zhang#, Bin CUI#</p>
            <div class="rt-pub-tags">
              <span class="rt-pub-badge rt-pub-badge--venue">ACL 2026 Findings</span>
              <span class="rt-pub-badge rt-pub-badge--accepted">Accepted</span>
            </div>
          </li>

          <li class="rt-pub-item">
            <a class="rt-pub-title" href="https://openreview.net/forum?id=zltUzE2TGX&referrer=%5Bthe%20profile%20of%20Ruitong%20Liu%5D(%2Fprofile%3Fid%3D~Ruitong_Liu4)">Guided Verifier: Collaborative Multimodal Reasoning via Dynamic Process Supervision</a>
            <p class="rt-pub-authors">Lingzhuang Sun*, <strong>Ruitong Liu*</strong>, Yuxia Zhu*, Xiaohan Xu, Jingxuan Wei, Xiangxiang Zhang, Bihui Yu, Wentao Zhang#</p>
            <div class="rt-pub-tags">
              <span class="rt-pub-badge rt-pub-badge--venue">ACMMM 2026</span>
              <span class="rt-pub-badge rt-pub-badge--accepted">Accepted</span>
            </div>
          </li>

          <li class="rt-pub-item">
            <a class="rt-pub-title" href="https://openreview.net/forum?id=J9Cb7BhwrD&referrer=%5Bthe%20profile%20of%20Ruitong%20Liu%5D(%2Fprofile%3Fid%3D~Ruitong_Liu4)">Canvas-of-Thought: Grounding Reasoning via Mutable Structured States</a>
            <p class="rt-pub-authors">Lingzhuang Sun*, Yuxia Zhu*, <strong>Ruitong Liu*</strong>, Hao Liang, Zheng Sun, Caijun Jia, Honghao He, Yuchen Wu, Siyuan Li, Jingxuan Wei, Xiangxiang Zhang, Bihui Yu, Wentao Zhang#</p>
            <div class="rt-pub-tags">
              <span class="rt-pub-badge rt-pub-badge--venue">ACMMM 2026</span>
              <span class="rt-pub-badge rt-pub-badge--accepted">Accepted</span>
            </div>
          </li>

          <li class="rt-pub-item">
            <a class="rt-pub-title" href="https://link.springer.com/article/10.1007/s11390-026-5948-8">Data Preparation for Large Language Models: A Survey</a>
            <p class="rt-pub-authors">Hao Liang, Zhen Hao Wong, <strong>Ruitong Liu</strong>, Yuhan Wang, Meiyi Qiang, Zhengyang Zhao, Chengyu Shen, Conghui He#, Wentao Zhang#, Bin Cui#</p>
            <div class="rt-pub-tags">
              <span class="rt-pub-badge rt-pub-badge--venue">JCST 40th Anniversary Special Issue</span>
              <span class="rt-pub-badge rt-pub-badge--accepted">Accepted</span>
            </div>
          </li>

          <li class="rt-pub-item">
            <a class="rt-pub-title" href="https://arxiv.org/pdf/2510.08966">Semantic-Condition Tuning: Fusing Graph Context with Large Language Models for Knowledge Graph Completion</a>
            <p class="rt-pub-authors"><strong>Ruitong Liu</strong>, Yan Wen, Te Sun, Yunjia Wu, Pingyang Huang, Zihang Yu, Siyuan Li</p>
            <div class="rt-pub-tags">
              <span class="rt-pub-badge rt-pub-badge--review">Under Review</span>
            </div>
          </li>

          <li class="rt-pub-item">
            <a class="rt-pub-title" href="https://arxiv.org/pdf/2506.23137">Flow-Modulated Scoring for Semantic-Aware Knowledge Graph Completion</a>
            <p class="rt-pub-authors">Siyuan Li, <strong>Ruitong Liu</strong>, Yan Wen, Te Sun, Andi Zhang, Yanbiao Ma#, Xiaoshuai Hao#</p>
            <div class="rt-pub-tags">
              <span class="rt-pub-badge rt-pub-badge--venue">TPAMI</span>
              <span class="rt-pub-badge rt-pub-badge--review">Under Review</span>
            </div>
          </li>

          <li class="rt-pub-item">
            <a class="rt-pub-title" href="https://arxiv.org/abs/2607.01978">Multimodal Knowledge Edit-Scoped Generalization for Online Recursive MLLM Editing</a>
            <p class="rt-pub-authors">Siyuan Li, Youyuan Zhang, <strong>Ruitong Liu</strong>, Junxi Wang, Jing Li#</p>
            <div class="rt-pub-tags">
              <span class="rt-pub-badge rt-pub-badge--venue">TPAMI</span>
              <span class="rt-pub-badge rt-pub-badge--review">Under Review</span>
            </div>
          </li>

        </ol>
      </section>

    </div>
  </div>

  <h2 class="rt-section-title rt-reveal" id="section-visitor" data-hud="TRACE.04"><i class="fa fa-globe" aria-hidden="true"></i><span class="rt-title-glitch" data-text="Visitor">Visitor</span></h2>
  <div class="rt-visitor-wrap rt-reveal">
    <div class="rt-visitor-terminal">
      <div class="rt-console-bar" aria-label="Visitor Console">
        <span class="rt-console-chip"><i class="fa fa-microchip" aria-hidden="true"></i> Runtime</span>
        <span class="rt-console-chip"><i class="fa fa-clock-o" aria-hidden="true"></i> <span id="rt-console-time">--:--:--</span></span>
        <span class="rt-console-chip rt-console-chip--online"><span class="rt-console-dot" aria-hidden="true"></span> Online</span>
      </div>
      <div class="rt-visitor-terminal-body">
        <div class="rt-visitor-card rt-visitor-map rt-tag-card rt-tag-pad">
          <span class="rt-corner-tag rt-corner-tag--cyan">map</span>
          <div class="rt-map-embed">
            <script type="text/javascript" id="clustrmaps" src="//clustrmaps.com/map_v2.js?d=wWuKIsCZO2yYZA7sXQVVhdoENIGHAUsZCAy6ZjG-Uhk&cl=ffffff&w=a"></script>
          </div>
          <div class="rt-map-caption">Visitor Geography</div>
        </div>
        <div class="rt-visitor-bottom">
          <div class="rt-service-card rt-tag-card rt-tag-pad">
            <span class="rt-corner-tag rt-corner-tag--gold">service</span>
            <div class="rt-service-title">Service</div>
            <p class="rt-service-text">Reviewer/PC Member: Transactions on Knowledge Discovery from Data (TKDD), Journal of Communications Software and Systems (JCOMSS)</p>
          </div>
          <div class="rt-counter-card rt-tag-card rt-tag-pad">
            <span class="rt-corner-tag rt-corner-tag--cyan">counter</span>
            <div class="rt-counter-title">Visit Counter</div>
            <div id="busuanzi_value_site_pv" data-offset="27" class="rt-counter-value">--</div>
            <div class="rt-counter-label">Page Views (PV)</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<script async src="//busuanzi.ibruce.info/busuanzi/2.3/busuanzi.pure.mini.js"></script>
<script>
(function () {
  var counterEl = document.getElementById('busuanzi_value_site_pv');
  if (!counterEl) {
    return;
  }
  var attempts = 0;
  var timer = setInterval(function () {
    attempts += 1;
    if (counterEl.getAttribute('data-offset-applied') === 'true') {
      clearInterval(timer);
      return;
    }
    var raw = (counterEl.textContent || '').replace(/,/g, '');
    var value = parseInt(raw, 10);
    if (Number.isNaN(value)) {
      if (attempts >= 20) {
        clearInterval(timer);
      }
      return;
    }
    var offset = parseInt(counterEl.getAttribute('data-offset') || '0', 10);
    counterEl.textContent = (value + offset).toLocaleString();
    counterEl.setAttribute('data-offset-applied', 'true');
    clearInterval(timer);
  }, 500);
})();
</script>
<script>
(function () {
  var homeEl = document.querySelector('.rt-home');
  var toggleWrap = document.getElementById('rt-theme-toggle');
  var toggleOptions = Array.prototype.slice.call(document.querySelectorAll('#rt-theme-toggle .rt-theme-option'));
  var prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var desktopMedia = window.matchMedia('(min-width: 1024px)');
  var storageKey = 'rt-home-theme';

  if (!homeEl || !toggleWrap || !toggleOptions.length) {
    return;
  }

  function readStoredTheme() {
    try {
      return localStorage.getItem(storageKey);
    } catch (err) {
      return null;
    }
  }

  function writeStoredTheme(theme) {
    try {
      localStorage.setItem(storageKey, theme);
    } catch (err) {
      return;
    }
  }

  function updateToggleUi(theme) {
    toggleOptions.forEach(function (option) {
      var isActive = option.getAttribute('data-theme-choice') === theme;
      option.classList.toggle('is-active', isActive);
      option.setAttribute('aria-pressed', isActive ? 'true' : 'false');
    });
    toggleWrap.setAttribute('data-active-theme', theme);
  }

  function applyTheme(theme) {
    var safeTheme = theme === 'dark' ? 'dark' : 'light';
    homeEl.setAttribute('data-theme', safeTheme);
    document.body.classList.toggle('rt-theme-dark', safeTheme === 'dark');
    updateToggleUi(safeTheme);
    writeStoredTheme(safeTheme);
  }

  var initialTheme = readStoredTheme() || 'light';
  applyTheme(initialTheme);

  function placeThemeToggle() {
    var sidebarUrls = document.querySelector('.sidebar .author__urls-wrapper');
    var navEl = homeEl.querySelector('.rt-jump-nav');

    if (desktopMedia.matches && sidebarUrls && sidebarUrls.parentNode) {
      if (toggleWrap.parentNode !== sidebarUrls.parentNode || toggleWrap.previousElementSibling !== sidebarUrls) {
        sidebarUrls.parentNode.insertBefore(toggleWrap, sidebarUrls.nextSibling);
      }
      toggleWrap.classList.add('rt-theme-toggle--sidebar');
      return;
    }

    if (navEl && toggleWrap.parentNode !== homeEl) {
      homeEl.insertBefore(toggleWrap, navEl);
    }
    toggleWrap.classList.remove('rt-theme-toggle--sidebar');
  }

  placeThemeToggle();

  toggleOptions.forEach(function (option) {
    option.addEventListener('click', function () {
      var choice = option.getAttribute('data-theme-choice');
      if (choice === 'light' || choice === 'dark') {
        applyTheme(choice);
      }
    });
  });

  if (typeof desktopMedia.addEventListener === 'function') {
    desktopMedia.addEventListener('change', placeThemeToggle);
  } else if (typeof desktopMedia.addListener === 'function') {
    desktopMedia.addListener(placeThemeToggle);
  }

  window.addEventListener('resize', placeThemeToggle);

  var revealTargets = Array.prototype.slice.call(document.querySelectorAll('.rt-home .rt-reveal'));
  if (!revealTargets.length) {
    return;
  }

  if (prefersReduced || !('IntersectionObserver' in window)) {
    revealTargets.forEach(function (el) {
      el.classList.add('is-inview');
    });
    return;
  }

  var observer = new IntersectionObserver(function (entries, obs) {
    entries.forEach(function (entry) {
      if (!entry.isIntersecting) {
        return;
      }
      entry.target.classList.add('is-inview');
      obs.unobserve(entry.target);
    });
  }, {
    threshold: 0.18,
    rootMargin: '0px 0px -8% 0px'
  });

  revealTargets.forEach(function (el) {
    observer.observe(el);
  });
})();
</script>
<script>
(function () {
  var navLinks = Array.prototype.slice.call(document.querySelectorAll('.rt-jump-nav .rt-jump-item[href^="#"]'));
  var progressFill = document.querySelector('.rt-jump-nav .rt-nav-progress-fill');
  if (!navLinks.length) {
    return;
  }

  var sections = navLinks
    .map(function (link) {
      var id = link.getAttribute('href');
      var el = id ? document.querySelector(id) : null;
      return el ? { link: link, el: el } : null;
    })
    .filter(Boolean);

  if (!sections.length) {
    return;
  }

  function setActive(targetLink) {
    sections.forEach(function (item) {
      var active = item.link === targetLink;
      item.link.classList.toggle('is-active', active);
      if (active) {
        item.link.setAttribute('aria-current', 'true');
      } else {
        item.link.removeAttribute('aria-current');
      }
    });
  }

  function updateActiveLink() {
    var trigger = 130;
    var current = sections[0];

    for (var i = 0; i < sections.length; i += 1) {
      var rect = sections[i].el.getBoundingClientRect();
      if (rect.top <= trigger) {
        current = sections[i];
      } else {
        break;
      }
    }

    if (current) {
      setActive(current.link);
    }
  }

  function updateScrollProgress() {
    if (!progressFill) {
      return;
    }
    var doc = document.documentElement;
    var scrollTop = window.pageYOffset || doc.scrollTop || 0;
    var maxScroll = Math.max(1, doc.scrollHeight - window.innerHeight);
    var ratio = Math.min(1, Math.max(0, scrollTop / maxScroll));
    progressFill.style.transform = 'scaleX(' + ratio + ')';
  }

  var ticking = false;
  function onScroll() {
    if (ticking) {
      return;
    }
    ticking = true;
    requestAnimationFrame(function () {
      updateActiveLink();
      updateScrollProgress();
      ticking = false;
    });
  }

  window.addEventListener('scroll', onScroll, { passive: true });
  window.addEventListener('resize', onScroll);
  window.addEventListener('hashchange', function () {
    setTimeout(updateActiveLink, 50);
  });

  updateActiveLink();
  updateScrollProgress();
})();
</script>
<script>
(function () {
  var timeEl = document.getElementById('rt-console-time');

  function updateConsoleTime() {
    if (!timeEl) {
      return;
    }
    var now = new Date();
    var dateText = now.toLocaleDateString('en-CA');
    var timeText = now.toLocaleTimeString('en-GB', { hour12: false });
    timeEl.textContent = dateText + ' ' + timeText;
  }

  if (timeEl) {
    updateConsoleTime();
    setInterval(updateConsoleTime, 1000);
  }
})();
</script>
<script>
/* Forward wheel scrolling to the whole page once an inner scroll window
   reaches its top/bottom edge, so it never traps the page scroll. */
(function () {
  var wins = document.querySelectorAll('.rt-scroll-win');
  Array.prototype.forEach.call(wins, function (win) {
    win.addEventListener('wheel', function (e) {
      var dy = e.deltaY;
      if (!dy) { return; }
      if (e.deltaMode === 1) { dy *= 16; }                 // lines -> px
      else if (e.deltaMode === 2) { dy *= win.clientHeight; } // pages -> px
      var atTop = win.scrollTop <= 0;
      var atBottom = Math.ceil(win.scrollTop + win.clientHeight) >= win.scrollHeight;
      if ((dy < 0 && atTop) || (dy > 0 && atBottom)) {
        e.preventDefault();
        window.scrollBy(0, dy);
      }
    }, { passive: false });
  });
})();
</script>
