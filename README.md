# Free-Dating-app
Completely Free dating app
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HeartLink — Find Your Match</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
/* ===== CSS VARIABLES & RESET ===== */
:root {
  --rose: #FF4E6A;
  --rose-light: #FF8FA3;
  --rose-dark: #D63653;
  --plum: #8B2FC9;
  --plum-light: #B366E8;
  --gold: #FFB347;
  --cream: #FFF8F5;
  --white: #FFFFFF;
  --text-dark: #1A0A12;
  --text-mid: #5A3A48;
  --text-soft: #9B7585;
  --border: rgba(255,78,106,0.15);
  --card-bg: rgba(255,255,255,0.85);
  --shadow-sm: 0 2px 12px rgba(139,47,201,0.08);
  --shadow-md: 0 8px 32px rgba(139,47,201,0.14);
  --shadow-lg: 0 20px 60px rgba(139,47,201,0.2);
  --grad-main: linear-gradient(135deg, #FF4E6A 0%, #8B2FC9 100%);
  --grad-soft: linear-gradient(135deg, #FFE8ED 0%, #EDD9FF 100%);
  --grad-bg: linear-gradient(160deg, #FFF0F3 0%, #F5EAFF 50%, #FFF0F3 100%);
  --radius-sm: 12px;
  --radius-md: 20px;
  --radius-lg: 32px;
  --radius-xl: 48px;
  --transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; font-size: 16px; }
body {
  font-family: 'DM Sans', sans-serif;
  background: var(--grad-bg);
  color: var(--text-dark);
  min-height: 100vh;
  overflow-x: hidden;
}
/* ===== UTILITY ===== */
.hidden { display: none !important; }
.page { display: none; min-height: 100vh; }
.page.active { display: block; }
.btn {
  display: inline-flex; align-items: center; justify-content: center; gap: 8px;
  padding: 14px 28px; border-radius: 50px; border: none; cursor: pointer;
  font-family: 'DM Sans', sans-serif; font-weight: 600; font-size: 15px;
  transition: var(--transition); text-decoration: none; white-space: nowrap;
}
.btn-primary {
  background: var(--grad-main); color: white;
  box-shadow: 0 4px 20px rgba(255,78,106,0.4);
}
.btn-primary:hover { transform: translateY(-2px); box-shadow: 0 8px 30px rgba(255,78,106,0.5); }
.btn-outline {
  background: transparent; color: var(--rose);
  border: 2px solid var(--rose);
}
.btn-outline:hover { background: var(--rose); color: white; transform: translateY(-2px); }
.btn-ghost {
  background: rgba(255,78,106,0.08); color: var(--rose);
}
.btn-ghost:hover { background: rgba(255,78,106,0.15); }
.btn-sm { padding: 8px 18px; font-size: 13px; }
.btn-lg { padding: 18px 40px; font-size: 17px; }
.card {
  background: var(--card-bg); backdrop-filter: blur(20px);
  border-radius: var(--radius-md); border: 1px solid var(--border);
  box-shadow: var(--shadow-md);
}
input, textarea, select {
  font-family: 'DM Sans', sans-serif; font-size: 15px;
  background: rgba(255,255,255,0.9); border: 1.5px solid var(--border);
  border-radius: var(--radius-sm); padding: 13px 16px;
  color: var(--text-dark); transition: var(--transition); width: 100%;
  outline: none;
}
input:focus, textarea:focus, select:focus {
  border-color: var(--rose); box-shadow: 0 0 0 3px rgba(255,78,106,0.12);
}
input::placeholder, textarea::placeholder { color: var(--text-soft); }
label { font-size: 13px; font-weight: 600; color: var(--text-mid); margin-bottom: 6px; display: block; letter-spacing: 0.5px; text-transform: uppercase; }
.form-group { margin-bottom: 20px; }
.error-msg { color: var(--rose); font-size: 13px; margin-top: 6px; display: none; }
.error-msg.show { display: block; }
.tag {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 6px 14px; border-radius: 50px; font-size: 13px; font-weight: 500;
  background: rgba(255,78,106,0.1); color: var(--rose); cursor: pointer;
  transition: var(--transition); border: 1.5px solid transparent;
}
.tag:hover, .tag.active { background: var(--rose); color: white; border-color: var(--rose); }
/* ===== FLOATING SHAPES (background decoration) ===== */
.bg-shapes { position: fixed; inset: 0; pointer-events: none; z-index: 0; overflow: hidden; }
.shape {
  position: absolute; border-radius: 50%;
  background: var(--grad-main); opacity: 0.04;
  animation: float 8s ease-in-out infinite;
}
.shape:nth-child(1) { width: 400px; height: 400px; top: -100px; right: -100px; animation-delay: 0s; }
.shape:nth-child(2) { width: 250px; height: 250px; bottom: 10%; left: -80px; animation-delay: 3s; }
.shape:nth-child(3) { width: 180px; height: 180px; top: 40%; right: 5%; animation-delay: 5s; }
@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-30px) rotate(10deg); }
}
/* ===== NAVBAR ===== */
.navbar {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  padding: 0 24px; height: 68px;
  display: flex; align-items: center; justify-content: space-between;
  background: rgba(255,248,245,0.92); backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border);
  transition: var(--transition);
}
.nav-logo {
  font-family: 'Playfair Display', serif; font-size: 24px; font-weight: 700;
  background: var(--grad-main); -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  background-clip: text; cursor: pointer; display: flex; align-items: center; gap: 8px;
}
.nav-logo .heart-icon { font-size: 22px; -webkit-text-fill-color: initial; }
.nav-links { display: flex; align-items: center; gap: 8px; }
.nav-link {
  padding: 8px 16px; border-radius: 50px; font-weight: 500; font-size: 14px;
  color: var(--text-mid); cursor: pointer; transition: var(--transition);
  display: flex; align-items: center; gap: 6px; position: relative;
}
.nav-link:hover { color: var(--rose); background: rgba(255,78,106,0.07); }
.nav-link.active { color: var(--rose); background: rgba(255,78,106,0.1); }
.notif-badge {
  position: absolute; top: 4px; right: 8px; width: 8px; height: 8px;
  background: var(--rose); border-radius: 50%; border: 2px solid var(--cream);
}
.nav-avatar {
  width: 36px; height: 36px; border-radius: 50%; object-fit: cover; cursor: pointer;
  border: 2px solid var(--rose); transition: var(--transition);
}
.nav-avatar:hover { transform: scale(1.1); }
.hamburger { display: none; flex-direction: column; gap: 5px; cursor: pointer; padding: 4px; }
.hamburger span { width: 24px; height: 2px; background: var(--text-dark); border-radius: 2px; transition: var(--transition); }
/* ===== HOME PAGE ===== */
#page-home { padding-top: 68px; }
.hero {
  min-height: calc(100vh - 68px);
  display: flex; align-items: center; justify-content: center;
  padding: 60px 24px; position: relative; z-index: 1;
}
.hero-content { text-align: center; max-width: 720px; }
.hero-badge {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 8px 20px; border-radius: 50px; background: rgba(255,78,106,0.1);
  color: var(--rose); font-size: 13px; font-weight: 600; margin-bottom: 28px;
  border: 1px solid rgba(255,78,106,0.2); animation: fadeUp 0.6s ease both;
}
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
.hero h1 {
  font-family: 'Playfair Display', serif; font-size: clamp(44px, 8vw, 80px);
  line-height: 1.08; color: var(--text-dark); margin-bottom: 24px;
  animation: fadeUp 0.6s 0.1s ease both;
}
.hero h1 em { font-style: italic; background: var(--grad-main); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
.hero p {
  font-size: 18px; color: var(--text-soft); line-height: 1.7; margin-bottom: 40px;
  animation: fadeUp 0.6s 0.2s ease both;
}
.hero-actions { display: flex; gap: 16px; justify-content: center; flex-wrap: wrap; animation: fadeUp 0.6s 0.3s ease both; }
.hero-stats {
  display: flex; gap: 40px; justify-content: center; margin-top: 60px;
  animation: fadeUp 0.6s 0.4s ease both;
}
.stat { text-align: center; }
.stat-num { font-family: 'Playfair Display', serif; font-size: 36px; font-weight: 700; background: var(--grad-main); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
.stat-label { font-size: 13px; color: var(--text-soft); margin-top: 4px; }
.floating-cards {
  position: absolute; inset: 0; pointer-events: none; z-index: -1;
  overflow: hidden;
}
.float-card {
  position: absolute; width: 120px; background: var(--card-bg);
  border-radius: var(--radius-md); border: 1px solid var(--border);
  box-shadow: var(--shadow-md); padding: 14px; text-align: center;
  animation: floatCard 6s ease-in-out infinite;
}
.float-card img { width: 52px; height: 52px; border-radius: 50%; object-fit: cover; margin-bottom: 6px; }
.float-card .fc-name { font-size: 12px; font-weight: 600; }
.float-card .fc-match { font-size: 11px; color: var(--rose); }
.float-card:nth-child(1) { left: 5%; top: 20%; animation-delay: 0s; }
.float-card:nth-child(2) { right: 5%; top: 25%; animation-delay: 2s; }
.float-card:nth-child(3) { left: 8%; bottom: 20%; animation-delay: 4s; }
.float-card:nth-child(4) { right: 8%; bottom: 25%; animation-delay: 1s; }
@keyframes floatCard {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-16px); }
}
/* Features section */
.features { padding: 80px 24px; position: relative; z-index: 1; }
.section-title { text-align: center; margin-bottom: 60px; }
.section-title h2 { font-family: 'Playfair Display', serif; font-size: clamp(32px, 5vw, 48px); margin-bottom: 12px; }
.section-title p { color: var(--text-soft); font-size: 17px; }
.features-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 24px; max-width: 1100px; margin: 0 auto; }
.feature-card {
  padding: 32px; border-radius: var(--radius-md);
  background: var(--card-bg); border: 1px solid var(--border);
  box-shadow: var(--shadow-sm); transition: var(--transition);
  position: relative; overflow: hidden;
}
.feature-card::before {
  content: ''; position: absolute; top: 0; left: 0; right: 0; height: 3px;
  background: var(--grad-main); transform: scaleX(0); transition: var(--transition);
}
.feature-card:hover { transform: translateY(-6px); box-shadow: var(--shadow-md); }
.feature-card:hover::before { transform: scaleX(1); }
.feature-icon { font-size: 36px; margin-bottom: 16px; }
.feature-card h3 { font-size: 20px; font-weight: 700; margin-bottom: 10px; }
.feature-card p { color: var(--text-soft); font-size: 14px; line-height: 1.65; }
/* Profiles showcase */
.profiles-section { padding: 80px 24px; position: relative; z-index: 1; }
.profiles-scroll { display: flex; gap: 20px; overflow-x: auto; padding-bottom: 16px; max-width: 1100px; margin: 0 auto; scrollbar-width: none; }
.profiles-scroll::-webkit-scrollbar { display: none; }
.profile-preview-card {
  flex: 0 0 220px; border-radius: var(--radius-md); overflow: hidden;
  position: relative; cursor: pointer; transition: var(--transition);
}
.profile-preview-card:hover { transform: scale(1.04); }
.profile-preview-card img { width: 100%; height: 300px; object-fit: cover; }
.profile-preview-overlay {
  position: absolute; bottom: 0; left: 0; right: 0;
  background: linear-gradient(to top, rgba(0,0,0,0.85) 0%, transparent 100%);
  padding: 20px 16px 16px; color: white;
}
.profile-preview-overlay h4 { font-size: 18px; font-weight: 700; }
.profile-preview-overlay p { font-size: 13px; opacity: 0.8; }
/* CTA section */
.cta-section {
  padding: 100px 24px; text-align: center; position: relative; z-index: 1;
  background: var(--grad-main); margin: 0 24px 80px; border-radius: var(--radius-lg);
  box-shadow: var(--shadow-lg); color: white;
}
.cta-section h2 { font-family: 'Playfair Display', serif; font-size: clamp(32px, 5vw, 52px); margin-bottom: 16px; }
.cta-section p { font-size: 18px; opacity: 0.85; margin-bottom: 36px; }
.btn-white { background: white; color: var(--rose); }
.btn-white:hover { transform: translateY(-3px); box-shadow: 0 12px 40px rgba(0,0,0,0.2); }
/* Footer */
footer { padding: 40px 24px; text-align: center; color: var(--text-soft); font-size: 14px; position: relative; z-index: 1; }
/* ===== AUTH PAGES ===== */
#page-auth { padding-top: 68px; display: flex; align-items: center; justify-content: center; min-height: 100vh; padding: 100px 24px 60px; }
.auth-container { width: 100%; max-width: 440px; }
.auth-card { padding: 48px 40px; }
.auth-header { text-align: center; margin-bottom: 36px; }
.auth-header h2 { font-family: 'Playfair Display', serif; font-size: 32px; margin-bottom: 8px; }
.auth-header p { color: var(--text-soft); font-size: 15px; }
.auth-tabs { display: flex; background: rgba(255,78,106,0.07); border-radius: 50px; padding: 4px; margin-bottom: 32px; }
.auth-tab {
  flex: 1; text-align: center; padding: 10px; border-radius: 50px;
  cursor: pointer; font-weight: 600; font-size: 14px; transition: var(--transition); color: var(--text-soft);
}
.auth-tab.active { background: var(--grad-main); color: white; box-shadow: 0 4px 14px rgba(255,78,106,0.35); }
.auth-form { display: none; }
.auth-form.active { display: block; }
.auth-divider { display: flex; align-items: center; gap: 12px; margin: 24px 0; color: var(--text-soft); font-size: 13px; }
.auth-divider::before, .auth-divider::after { content: ''; flex: 1; height: 1px; background: var(--border); }
.social-btn {
  width: 100%; padding: 13px; border-radius: var(--radius-sm); border: 1.5px solid var(--border);
  background: white; cursor: pointer; font-family: 'DM Sans', sans-serif; font-size: 14px;
  font-weight: 500; display: flex; align-items: center; justify-content: center; gap: 10px;
  transition: var(--transition); color: var(--text-dark); margin-bottom: 12px;
}
.social-btn:hover { border-color: var(--rose); transform: translateY(-1px); }
.auth-switch { text-align: center; margin-top: 20px; font-size: 14px; color: var(--text-soft); }
.auth-switch a { color: var(--rose); font-weight: 600; cursor: pointer; }
.pw-wrapper { position: relative; }
.pw-toggle {
  position: absolute; right: 14px; top: 50%; transform: translateY(-50%);
  cursor: pointer; color: var(--text-soft); font-size: 18px; user-select: none;
}
/* ===== DASHBOARD ===== */
#page-dashboard { padding-top: 68px; }
.app-layout { display: flex; min-height: calc(100vh - 68px); }
.sidebar {
  width: 260px; flex-shrink: 0; padding: 24px 16px;
  border-right: 1px solid var(--border); background: rgba(255,255,255,0.6);
  backdrop-filter: blur(20px); position: sticky; top: 68px; height: calc(100vh - 68px);
  overflow-y: auto; z-index: 10;
}
.sidebar-user { display: flex; align-items: center; gap: 12px; padding: 16px; border-radius: var(--radius-md); background: var(--grad-soft); margin-bottom: 20px; cursor: pointer; transition: var(--transition); }
.sidebar-user:hover { transform: translateX(4px); }
.sidebar-avatar { width: 48px; height: 48px; border-radius: 50%; object-fit: cover; border: 2px solid var(--rose); }
.sidebar-user-info h4 { font-size: 15px; font-weight: 700; }
.sidebar-user-info p { font-size: 12px; color: var(--text-soft); }
.sidebar-online { display: flex; align-items: center; gap: 5px; font-size: 12px; color: #22c55e; font-weight: 500; }
.sidebar-online::before { content: ''; width: 7px; height: 7px; background: #22c55e; border-radius: 50%; }
.sidebar-nav { display: flex; flex-direction: column; gap: 4px; }
.sidebar-item {
  display: flex; align-items: center; gap: 12px; padding: 12px 16px;
  border-radius: var(--radius-sm); cursor: pointer; transition: var(--transition);
  color: var(--text-mid); font-weight: 500; font-size: 14px; position: relative;
}
.sidebar-item:hover { background: rgba(255,78,106,0.07); color: var(--rose); }
.sidebar-item.active { background: rgba(255,78,106,0.1); color: var(--rose); font-weight: 600; }
.sidebar-item .icon { font-size: 20px; width: 24px; text-align: center; }
.sidebar-badge { margin-left: auto; background: var(--rose); color: white; font-size: 11px; font-weight: 700; padding: 2px 7px; border-radius: 50px; }
.main-content { flex: 1; padding: 32px; overflow-y: auto; }
/* Dashboard panels */
.dash-panel { display: none; }
.dash-panel.active { display: block; }
/* Discover panel */
.discover-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 24px; flex-wrap: gap; gap: 12px; }
.discover-header h2 { font-family: 'Playfair Display', serif; font-size: 28px; }
.filter-bar {
  background: var(--card-bg); border: 1px solid var(--border); border-radius: var(--radius-md);
  padding: 20px 24px; margin-bottom: 24px; display: flex; gap: 20px; flex-wrap: wrap; align-items: flex-end;
}
.filter-group { display: flex; flex-direction: column; gap: 6px; min-width: 140px; }
.filter-group label { font-size: 12px; font-weight: 600; color: var(--text-soft); text-transform: uppercase; letter-spacing: 0.5px; }
.filter-group select, .filter-group input[type="range"] { width: 100%; }
.range-val { font-size: 13px; font-weight: 700; color: var(--rose); margin-top: 4px; }
.swipe-mode { display: flex; flex-direction: column; align-items: center; gap: 24px; }
.swipe-card-stack { position: relative; width: 340px; height: 520px; }
.swipe-card {
  position: absolute; inset: 0; border-radius: var(--radius-lg); overflow: hidden;
  box-shadow: var(--shadow-lg); cursor: grab; transition: var(--transition);
  user-select: none;
}
.swipe-card:active { cursor: grabbing; }
.swipe-card.behind { transform: scale(0.95) translateY(16px); z-index: 0; }
.swipe-card.front { z-index: 1; }
.swipe-card.animate-left { animation: swipeLeft 0.4s ease forwards; }
.swipe-card.animate-right { animation: swipeRight 0.4s ease forwards; }
@keyframes swipeLeft {
  to { transform: translateX(-150%) rotate(-20deg); opacity: 0; }
}
@keyframes swipeRight {
  to { transform: translateX(150%) rotate(20deg); opacity: 0; }
}
.swipe-card img { width: 100%; height: 100%; object-fit: cover; }
.swipe-card-info {
  position: absolute; bottom: 0; left: 0; right: 0;
  background: linear-gradient(to top, rgba(0,0,0,0.9) 0%, transparent 100%);
  padding: 32px 24px 24px; color: white;
}
.swipe-card-info h3 { font-size: 26px; font-weight: 700; margin-bottom: 4px; }
.swipe-card-info .age { font-size: 20px; opacity: 0.85; }
.swipe-card-info .location { font-size: 14px; opacity: 0.7; margin-top: 4px; }
.swipe-card-info .bio { font-size: 14px; margin-top: 8px; opacity: 0.85; }
.swipe-card-tags { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 12px; }
.swipe-card-tag { padding: 4px 12px; border-radius: 50px; background: rgba(255,255,255,0.2); backdrop-filter: blur(10px); font-size: 12px; font-weight: 500; }
.swipe-actions { display: flex; gap: 20px; align-items: center; }
.swipe-btn {
  width: 60px; height: 60px; border-radius: 50%; border: none; cursor: pointer;
  display: flex; align-items: center; justify-content: center; font-size: 24px;
  transition: var(--transition); box-shadow: var(--shadow-md);
}
.swipe-btn:hover { transform: scale(1.15); }
.swipe-btn.pass { background: white; color: #9B7585; }
.swipe-btn.like { background: var(--grad-main); color: white; width: 72px; height: 72px; font-size: 28px; }
.swipe-btn.super { background: white; color: var(--gold); }
.like-overlay, .pass-overlay {
  position: absolute; top: 30px; padding: 8px 24px; border-radius: 8px; border: 3px solid;
  font-size: 28px; font-weight: 900; letter-spacing: 2px; opacity: 0; transition: opacity 0.2s;
  transform: rotate(-10deg); z-index: 10;
}
.like-overlay { right: 20px; color: #22c55e; border-color: #22c55e; transform: rotate(15deg); }
.pass-overlay { left: 20px; color: var(--rose); border-color: var(--rose); transform: rotate(-15deg); }
/* Grid mode */
.grid-mode { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 20px; }
.grid-card { border-radius: var(--radius-md); overflow: hidden; position: relative; cursor: pointer; transition: var(--transition); box-shadow: var(--shadow-sm); }
.grid-card:hover { transform: translateY(-6px); box-shadow: var(--shadow-md); }
.grid-card img { width: 100%; height: 280px; object-fit: cover; display: block; }
.grid-card-body { padding: 16px; background: white; }
.grid-card-body h4 { font-size: 16px; font-weight: 700; margin-bottom: 4px; }
.grid-card-body p { font-size: 13px; color: var(--text-soft); }
.grid-card-actions { display: flex; gap: 8px; margin-top: 12px; }
.view-toggle { display: flex; background: rgba(255,78,106,0.07); border-radius: 50px; padding: 4px; }
.view-btn { padding: 8px 16px; border-radius: 50px; cursor: pointer; font-size: 13px; font-weight: 600; color: var(--text-soft); transition: var(--transition); }
.view-btn.active { background: var(--grad-main); color: white; }
/* Matches panel */
.matches-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 20px; }
.match-card { border-radius: var(--radius-md); overflow: hidden; box-shadow: var(--shadow-sm); background: white; text-align: center; transition: var(--transition); cursor: pointer; }
.match-card:hover { transform: translateY(-5px); box-shadow: var(--shadow-md); }
.match-card img { width: 100%; height: 200px; object-fit: cover; }
.match-card-body { padding: 16px; }
.match-card-body h4 { font-weight: 700; font-size: 16px; margin-bottom: 4px; }
.match-card-body p { font-size: 13px; color: var(--text-soft); margin-bottom: 12px; }
.match-heart { color: var(--rose); font-size: 22px; animation: heartbeat 1.2s ease infinite; }
@keyframes heartbeat {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.2); }
}
/* Chat panel */
.chat-layout { display: flex; gap: 0; height: calc(100vh - 132px); background: white; border-radius: var(--radius-md); box-shadow: var(--shadow-md); overflow: hidden; border: 1px solid var(--border); }
.chat-list { width: 300px; flex-shrink: 0; border-right: 1px solid var(--border); overflow-y: auto; }
.chat-list-header { padding: 20px; border-bottom: 1px solid var(--border); font-weight: 700; font-size: 17px; }
.chat-item { display: flex; align-items: center; gap: 12px; padding: 16px 20px; cursor: pointer; transition: var(--transition); position: relative; }
.chat-item:hover { background: rgba(255,78,106,0.05); }
.chat-item.active { background: rgba(255,78,106,0.08); }
.chat-item-avatar { position: relative; flex-shrink: 0; }
.chat-item-avatar img { width: 46px; height: 46px; border-radius: 50%; object-fit: cover; }
.chat-online-dot { position: absolute; bottom: 2px; right: 2px; width: 10px; height: 10px; background: #22c55e; border-radius: 50%; border: 2px solid white; }
.chat-item-info { flex: 1; min-width: 0; }
.chat-item-info h5 { font-size: 14px; font-weight: 700; margin-bottom: 3px; }
.chat-item-info p { font-size: 12px; color: var(--text-soft); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.chat-item-time { font-size: 11px; color: var(--text-soft); flex-shrink: 0; }
.chat-unread { position: absolute; right: 16px; bottom: 16px; background: var(--rose); color: white; font-size: 10px; font-weight: 700; width: 18px; height: 18px; border-radius: 50%; display: flex; align-items: center; justify-content: center; }
.chat-main { flex: 1; display: flex; flex-direction: column; }
.chat-main-header { padding: 16px 24px; border-bottom: 1px solid var(--border); display: flex; align-items: center; gap: 12px; }
.chat-main-header img { width: 42px; height: 42px; border-radius: 50%; object-fit: cover; }
.chat-main-header-info h4 { font-weight: 700; font-size: 15px; }
.chat-main-header-info p { font-size: 12px; color: #22c55e; font-weight: 500; }
.chat-messages { flex: 1; overflow-y: auto; padding: 24px; display: flex; flex-direction: column; gap: 16px; background: var(--cream); }
.msg { display: flex; gap: 10px; align-items: flex-end; }
.msg.sent { flex-direction: row-reverse; }
.msg-avatar { width: 32px; height: 32px; border-radius: 50%; object-fit: cover; flex-shrink: 0; }
.msg-bubble {
  max-width: 65%; padding: 12px 16px; border-radius: 18px; font-size: 14px; line-height: 1.5;
  position: relative;
}
.msg.received .msg-bubble { background: white; border-radius: 4px 18px 18px 18px; box-shadow: var(--shadow-sm); color: var(--text-dark); }
.msg.sent .msg-bubble { background: var(--grad-main); color: white; border-radius: 18px 4px 18px 18px; }
.msg-time { font-size: 11px; color: var(--text-soft); margin-top: 4px; text-align: right; }
.msg.sent .msg-time { text-align: left; }
.chat-input-bar { padding: 16px 24px; border-top: 1px solid var(--border); display: flex; gap: 12px; align-items: center; background: white; }
.chat-input { flex: 1; padding: 12px 18px; border-radius: 50px; border: 1.5px solid var(--border); font-size: 14px; }
.chat-send-btn { width: 46px; height: 46px; border-radius: 50%; border: none; background: var(--grad-main); color: white; font-size: 18px; cursor: pointer; display: flex; align-items: center; justify-content: center; transition: var(--transition); flex-shrink: 0; }
.chat-send-btn:hover { transform: scale(1.1); box-shadow: 0 4px 16px rgba(255,78,106,0.4); }
.chat-empty { flex: 1; display: flex; align-items: center; justify-content: center; flex-direction: column; gap: 16px; color: var(--text-soft); }
.chat-empty .big-icon { font-size: 60px; opacity: 0.3; }
/* Profile panel */
.profile-layout { max-width: 800px; margin: 0 auto; }
.profile-header-card { padding: 32px; margin-bottom: 24px; display: flex; gap: 28px; align-items: flex-start; flex-wrap: wrap; }
.profile-avatar-container { position: relative; flex-shrink: 0; }
.profile-avatar-lg { width: 120px; height: 120px; border-radius: 50%; object-fit: cover; border: 4px solid var(--rose); }
.avatar-edit-btn {
  position: absolute; bottom: 4px; right: 4px; width: 32px; height: 32px;
  border-radius: 50%; background: var(--rose); color: white; border: 3px solid white;
  display: flex; align-items: center; justify-content: center; cursor: pointer;
  font-size: 13px; transition: var(--transition);
}
.avatar-edit-btn:hover { transform: scale(1.15); }
.profile-header-info { flex: 1; }
.profile-header-info h2 { font-family: 'Playfair Display', serif; font-size: 28px; margin-bottom: 4px; }
.profile-header-info .subtext { color: var(--text-soft); font-size: 15px; margin-bottom: 16px; }
.profile-completion { margin-top: 8px; }
.completion-label { font-size: 13px; color: var(--text-soft); margin-bottom: 6px; }
.completion-bar { height: 6px; background: rgba(255,78,106,0.1); border-radius: 50px; overflow: hidden; }
.completion-fill { height: 100%; background: var(--grad-main); border-radius: 50px; transition: width 0.6s ease; }
.section-card { padding: 28px; margin-bottom: 20px; }
.section-card h3 { font-size: 18px; font-weight: 700; margin-bottom: 20px; display: flex; align-items: center; gap: 8px; }
.interests-picker { display: flex; gap: 10px; flex-wrap: wrap; }
.photo-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
.photo-slot { aspect-ratio: 1; border-radius: var(--radius-sm); overflow: hidden; cursor: pointer; position: relative; background: rgba(255,78,106,0.05); border: 2px dashed var(--border); display: flex; align-items: center; justify-content: center; color: var(--text-soft); font-size: 24px; transition: var(--transition); }
.photo-slot img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
.photo-slot:hover { border-color: var(--rose); color: var(--rose); }
/* Settings panel */
.settings-sections { max-width: 700px; }
.settings-item { display: flex; align-items: center; justify-content: space-between; padding: 18px 0; border-bottom: 1px solid var(--border); gap: 16px; }
.settings-item:last-child { border-bottom: none; }
.settings-item-info h4 { font-weight: 600; font-size: 15px; margin-bottom: 3px; }
.settings-item-info p { font-size: 13px; color: var(--text-soft); }
.toggle { width: 46px; height: 26px; background: var(--border); border-radius: 50px; position: relative; cursor: pointer; transition: var(--transition); flex-shrink: 0; }
.toggle.on { background: var(--rose); }
.toggle::after { content: ''; position: absolute; width: 20px; height: 20px; background: white; border-radius: 50%; top: 3px; left: 3px; transition: var(--transition); box-shadow: 0 2px 4px rgba(0,0,0,0.2); }
.toggle.on::after { transform: translateX(20px); }
/* ===== MATCH NOTIFICATION ===== */
.match-popup {
  position: fixed; inset: 0; z-index: 1000; display: flex; align-items: center; justify-content: center;
  background: rgba(0,0,0,0.7); backdrop-filter: blur(8px); opacity: 0; pointer-events: none; transition: opacity 0.3s;
}
.match-popup.show { opacity: 1; pointer-events: all; }
.match-popup-inner {
  background: var(--grad-main); border-radius: var(--radius-xl); padding: 48px 40px; text-align: center;
  color: white; max-width: 380px; width: 90%; transform: scale(0.8); transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.match-popup.show .match-popup-inner { transform: scale(1); }
.match-avatars { display: flex; align-items: center; justify-content: center; gap: 0; margin-bottom: 28px; }
.match-avatar { width: 90px; height: 90px; border-radius: 50%; border: 4px solid white; object-fit: cover; }
.match-avatar:first-child { margin-right: -16px; z-index: 1; }
.match-avatar:last-child { margin-left: -16px; z-index: 0; }
.match-heart-big { font-size: 40px; z-index: 2; position: relative; animation: heartbeat 1s ease infinite; filter: drop-shadow(0 0 10px rgba(255,255,255,0.5)); }
.match-popup h2 { font-family: 'Playfair Display', serif; font-size: 36px; margin-bottom: 8px; }
.match-popup p { opacity: 0.85; margin-bottom: 28px; font-size: 16px; }
.match-popup-actions { display: flex; gap: 12px; justify-content: center; }
/* ===== NOTIFICATIONS ===== */
.notif-container { position: fixed; top: 80px; right: 24px; z-index: 500; display: flex; flex-direction: column; gap: 10px; }
.notif {
  background: white; border-radius: var(--radius-md); padding: 16px 20px; box-shadow: var(--shadow-lg);
  border-left: 4px solid var(--rose); max-width: 320px; display: flex; align-items: center; gap: 12px;
  animation: slideIn 0.4s cubic-bezier(0.34, 1.56, 0.64, 1); font-size: 14px;
}
@keyframes slideIn { from { transform: translateX(120%); opacity: 0; } to { transform: translateX(0); opacity: 1; } }
.notif-icon { font-size: 22px; flex-shrink: 0; }
.notif-text h5 { font-weight: 700; font-size: 14px; margin-bottom: 2px; }
.notif-text p { color: var(--text-soft); font-size: 13px; }
/* ===== RESPONSIVE ===== */
@media (max-width: 768px) {
  .sidebar { display: none; }
  .main-content { padding: 20px 16px; }
  .swipe-card-stack { width: 300px; height: 460px; }
  .chat-list { display: none; }
  .chat-list.mobile-show { display: block; width: 100%; }
  .auth-card { padding: 32px 24px; }
  .hero h1 { font-size: 42px; }
  .hero-stats { gap: 24px; }
  .float-card { display: none; }
  .hamburger { display: flex; }
  .nav-links > .nav-link:not(.nav-link-auth) { display: none; }
  .mobile-nav {
    position: fixed; top: 68px; left: 0; right: 0; bottom: 0; z-index: 99;
    background: rgba(255,248,245,0.97); backdrop-filter: blur(20px);
    display: flex; flex-direction: column; padding: 20px; gap: 8px;
    transform: translateX(-100%); transition: transform 0.3s ease;
  }
  .mobile-nav.open { transform: translateX(0); }
  .mobile-nav-item { padding: 16px; border-radius: var(--radius-sm); font-size: 17px; font-weight: 600; cursor: pointer; color: var(--text-dark); display: flex; align-items: center; gap: 12px; }
  .mobile-nav-item:hover { background: rgba(255,78,106,0.07); color: var(--rose); }
  .filter-bar { flex-direction: column; }
  .profile-header-card { flex-direction: column; align-items: center; text-align: center; }
}
/* ===== DARK MODE ===== */
body.dark {
  --cream: #12080F; --card-bg: rgba(30,14,24,0.9); --border: rgba(255,78,106,0.2);
  --text-dark: #F5E6ED; --text-mid: #C9A0B4; --text-soft: #9B7585;
  --grad-bg: linear-gradient(160deg, #12080F 0%, #1A0A1E 50%, #12080F 100%);
}
body.dark .navbar { background: rgba(18,8,15,0.92); }
body.dark input, body.dark textarea, body.dark select { background: rgba(255,255,255,0.05); color: var(--text-dark); }
body.dark .chat-main { background: #1A0A1E; }
body.dark .chat-messages { background: #12080F; }
body.dark .msg.received .msg-bubble { background: #1A0A1E; color: var(--text-dark); }
body.dark .chat-input-bar, body.dark .chat-main-header, body.dark .chat-list, body.dark .chat-list-header { background: #1A0A1E; }
body.dark .notif { background: #1A0A1E; }
body.dark .match-popup-inner { background: var(--grad-main); }
body.dark .sidebar { background: rgba(18,8,15,0.8); }
body.dark .grid-card-body, body.dark .match-card { background: #1A0A1E; }
body.dark .social-btn { background: rgba(255,255,255,0.05); color: var(--text-dark); }
</style>
</head>
<body>

<!-- Background shapes -->
<div class="bg-shapes">
  <div class="shape"></div>
  <div class="shape"></div>
  <div class="shape"></div>
</div>

<!-- Notifications container -->
<div class="notif-container" id="notifContainer"></div>

<!-- Match popup -->
<div class="match-popup" id="matchPopup">
  <div class="match-popup-inner">
    <div class="match-avatars">
      <img id="matchYourAvatar" src="" alt="You" class="match-avatar">
      <span class="match-heart-big">💖</span>
      <img id="matchTheirAvatar" src="" alt="Match" class="match-avatar">
    </div>
    <h2>It's a Match!</h2>
    <p id="matchName">You and Sofia both liked each other 💕</p>
    <div class="match-popup-actions">
      <button class="btn btn-white" onclick="closeMatch(); navigateTo('chat')">Send Message</button>
      <button class="btn btn-outline" style="border-color:white;color:white" onclick="closeMatch()">Keep Swiping</button>
    </div>
  </div>
</div>

<!-- Mobile nav overlay -->
<div class="mobile-nav" id="mobileNav">
  <div class="mobile-nav-item" onclick="goToPage('home'); toggleMobileNav()">🏠 Home</div>
  <div class="mobile-nav-item" onclick="goToPage('dashboard'); toggleMobileNav()">✨ Discover</div>
  <div class="mobile-nav-item" onclick="goToPage('auth'); toggleMobileNav()">👤 Sign In</div>
</div>

<!-- NAVBAR -->
<nav class="navbar" id="navbar">
  <div class="nav-logo" onclick="goToPage('home')">
    <span class="heart-icon">💗</span> HeartLink
  </div>
  <div class="nav-links" id="navLinks">
    <!-- Auth nav (shown when logged out) -->
    <div id="navAuthLinks" class="nav-link-auth" style="display:flex;gap:8px;align-items:center">
      <button class="btn btn-ghost btn-sm" onclick="goToPage('auth', 'login')">Sign In</button>
      <button class="btn btn-primary btn-sm" onclick="goToPage('auth', 'signup')">Join Free</button>
    </div>
    <!-- App nav (shown when logged in) -->
    <div id="navAppLinks" style="display:none;gap:4px;align-items:center;display:flex">
      <div class="nav-link active" id="navDiscover" onclick="navigateTo('discover')">✨ Discover</div>
      <div class="nav-link" id="navMatches" onclick="navigateTo('matches')">
        💞 Matches <span class="notif-badge" id="matchesBadge">3</span>
      </div>
      <div class="nav-link" id="navChat" onclick="navigateTo('chat')">
        💬 Chat <span class="notif-badge" id="chatBadge">2</span>
      </div>
      <div class="nav-link" id="navProfile" onclick="navigateTo('profile')">👤 Profile</div>
      <img class="nav-avatar" id="navAvatar" src="" alt="You" onclick="navigateTo('profile')">
    </div>
    <div class="hamburger" onclick="toggleMobileNav()">
      <span></span><span></span><span></span>
    </div>
  </div>
</nav>

<!-- ===== HOME PAGE ===== -->
<div id="page-home" class="page active">
  <section class="hero">
    <div class="floating-cards">
      <div class="float-card"><img src="https://i.pravatar.cc/100?img=5" alt=""><div class="fc-name">Sofia, 24</div><div class="fc-match">98% Match</div></div>
      <div class="float-card"><img src="https://i.pravatar.cc/100?img=8" alt=""><div class="fc-name">Marco, 28</div><div class="fc-match">95% Match</div></div>
      <div class="float-card"><img src="https://i.pravatar.cc/100?img=16" alt=""><div class="fc-name">Aria, 26</div><div class="fc-match">92% Match</div></div>
      <div class="float-card"><img src="https://i.pravatar.cc/100?img=12" alt=""><div class="fc-name">Leo, 31</div><div class="fc-match">89% Match</div></div>
    </div>
    <div class="hero-content">
      <div class="hero-badge">💗 Over 2 million happy couples</div>
      <h1>Find Your <em>Perfect</em> Match</h1>
      <p>HeartLink connects you with real people who share your passions, values, and spark. Your love story begins here.</p>
      <div class="hero-actions">
        <button class="btn btn-primary btn-lg" onclick="goToPage('auth', 'signup')">✨ Start for Free</button>
        <button class="btn btn-outline btn-lg" onclick="goToPage('auth', 'login')">Sign In</button>
      </div>
      <div class="hero-stats">
        <div class="stat"><div class="stat-num">2M+</div><div class="stat-label">Members</div></div>
        <div class="stat"><div class="stat-num">180K+</div><div class="stat-label">Matches Made</div></div>
        <div class="stat"><div class="stat-num">95%</div><div class="stat-label">Satisfaction</div></div>
      </div>
    </div>
  </section>

  <section class="features">
    <div class="section-title">
      <h2>Why HeartLink Works</h2>
      <p>Thoughtful features built around real connections</p>
    </div>
    <div class="features-grid">
      <div class="feature-card">
        <div class="feature-icon">🧠</div>
        <h3>Smart Matching</h3>
        <p>Our algorithm learns your preferences and surfaced genuinely compatible people — not just pretty faces.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">🔒</div>
        <h3>Private & Secure</h3>
        <p>Your data is never sold. Control who sees your profile with granular privacy settings.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">💬</div>
        <h3>Real Conversations</h3>
        <p>Once matched, dive into rich chat with ice-breaker prompts and voice messages.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">📍</div>
        <h3>Nearby Matches</h3>
        <p>Discover people in your city or expand your search anywhere in the world.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">✅</div>
        <h3>Verified Profiles</h3>
        <p>Photo verification keeps the community authentic and trust-worthy.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">⚡</div>
        <h3>Premium Boosts</h3>
        <p>Supercharge your visibility and see who liked you with HeartLink Premium.</p>
      </div>
    </div>
  </section>

  <section class="profiles-section">
    <div class="section-title"><h2>Meet Some Members</h2><p>Real people waiting to connect</p></div>
    <div class="profiles-scroll">
      <div class="profile-preview-card" onclick="goToPage('auth','signup')"><img src="https://i.pravatar.cc/300?img=5" alt="Sofia"><div class="profile-preview-overlay"><h4>Sofia, 24</h4><p>📍 New York · Artist</p></div></div>
      <div class="profile-preview-card" onclick="goToPage('auth','signup')"><img src="https://i.pravatar.cc/300?img=8" alt="Marco"><div class="profile-preview-overlay"><h4>Marco, 28</h4><p>📍 Chicago · Chef</p></div></div>
      <div class="profile-preview-card" onclick="goToPage('auth','signup')"><img src="https://i.pravatar.cc/300?img=16" alt="Aria"><div class="profile-preview-overlay"><h4>Aria, 26</h4><p>📍 LA · Musician</p></div></div>
      <div class="profile-preview-card" onclick="goToPage('auth','signup')"><img src="https://i.pravatar.cc/300?img=12" alt="Leo"><div class="profile-preview-overlay"><h4>Leo, 31</h4><p>📍 Boston · Dev</p></div></div>
      <div class="profile-preview-card" onclick="goToPage('auth','signup')"><img src="https://i.pravatar.cc/300?img=25" alt="Maya"><div class="profile-preview-overlay"><h4>Maya, 27</h4><p>📍 Austin · Writer</p></div></div>
      <div class="profile-preview-card" onclick="goToPage('auth','signup')"><img src="https://i.pravatar.cc/300?img=33" alt="Jake"><div class="profile-preview-overlay"><h4>Jake, 29</h4><p>📍 Miami · Trainer</p></div></div>
    </div>
  </section>

  <div style="padding:0 24px 80px">
    <div class="cta-section">
      <h2>Ready to Find Love?</h2>
      <p>Join millions who found their person on HeartLink</p>
      <button class="btn btn-white btn-lg" onclick="goToPage('auth','signup')">💖 Create Free Profile</button>
    </div>
  </div>
  <footer>© 2025 HeartLink · Made with 💗 · Privacy · Terms · Help</footer>
</div>

<!-- ===== AUTH PAGE ===== -->
<div id="page-auth" class="page">
  <div class="auth-container">
    <div class="card auth-card">
      <div class="auth-header">
        <div style="font-size:40px;margin-bottom:8px">💗</div>
        <h2>Welcome to HeartLink</h2>
        <p>Your next chapter starts here</p>
      </div>
      <div class="auth-tabs">
        <div class="auth-tab active" id="tabLogin" onclick="switchAuthTab('login')">Sign In</div>
        <div class="auth-tab" id="tabSignup" onclick="switchAuthTab('signup')">Join Free</div>
      </div>

      <!-- LOGIN FORM -->
      <div class="auth-form active" id="formLogin">
        <div class="social-btn" onclick="demoLogin()">
          <span>🌐</span> Continue with Google
        </div>
        <div class="social-btn" onclick="demoLogin()">
          <span>🍎</span> Continue with Apple
        </div>
        <div class="auth-divider">or use email</div>
        <div class="form-group">
          <label>Email Address</label>
          <input type="email" id="loginEmail" placeholder="you@example.com" autocomplete="email">
          <div class="error-msg" id="loginEmailErr">Please enter a valid email</div>
        </div>
        <div class="form-group">
          <label>Password</label>
          <div class="pw-wrapper">
            <input type="password" id="loginPassword" placeholder="Your password" autocomplete="current-password">
            <span class="pw-toggle" onclick="togglePw('loginPassword')">👁</span>
          </div>
          <div class="error-msg" id="loginPwErr">Password is required</div>
        </div>
        <div style="text-align:right;margin-bottom:20px"><a style="color:var(--rose);font-size:13px;cursor:pointer;font-weight:600">Forgot password?</a></div>
        <button class="btn btn-primary" style="width:100%;padding:16px" onclick="handleLogin()">Sign In ✨</button>
        <div class="auth-switch">Don't have an account? <a onclick="switchAuthTab('signup')">Join Free</a></div>
        <div style="margin-top:16px;text-align:center;font-size:13px;color:var(--text-soft)">
          <strong>Demo:</strong> any email + any password (6+ chars)
        </div>
      </div>

      <!-- SIGNUP FORM -->
      <div class="auth-form" id="formSignup">
        <div class="form-group">
          <label>Full Name</label>
          <input type="text" id="signupName" placeholder="Your name">
          <div class="error-msg" id="signupNameErr">Name is required</div>
        </div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px">
          <div class="form-group">
            <label>Age</label>
            <input type="number" id="signupAge" placeholder="Age" min="18" max="100">
            <div class="error-msg" id="signupAgeErr">Must be 18+</div>
          </div>
          <div class="form-group">
            <label>Gender</label>
            <select id="signupGender">
              <option value="">Select...</option>
              <option>Woman</option><option>Man</option><option>Non-binary</option><option>Other</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label>Email</label>
          <input type="email" id="signupEmail" placeholder="you@example.com">
          <div class="error-msg" id="signupEmailErr">Enter a valid email</div>
        </div>
        <div class="form-group">
          <label>Password</label>
          <div class="pw-wrapper">
            <input type="password" id="signupPassword" placeholder="At least 6 characters">
            <span class="pw-toggle" onclick="togglePw('signupPassword')">👁</span>
          </div>
          <div class="error-msg" id="signupPwErr">Password must be 6+ characters</div>
        </div>
        <button class="btn btn-primary" style="width:100%;padding:16px" onclick="handleSignup()">Create My Profile 💖</button>
        <div class="auth-switch">Already a member? <a onclick="switchAuthTab('login')">Sign In</a></div>
        <p style="font-size:12px;color:var(--text-soft);text-align:center;margin-top:12px">By joining, you agree to our Terms & Privacy Policy</p>
      </div>
    </div>
  </div>
</div>

<!-- ===== DASHBOARD PAGE ===== -->
<div id="page-dashboard" class="page">
  <div class="app-layout">
    <!-- Sidebar -->
    <aside class="sidebar">
      <div class="sidebar-user" onclick="navigateTo('profile')">
        <img class="sidebar-avatar" id="sidebarAvatar" src="" alt="You">
        <div class="sidebar-user-info">
          <h4 id="sidebarName">Alex</h4>
          <div class="sidebar-online">Online now</div>
        </div>
      </div>
      <div class="sidebar-nav">
        <div class="sidebar-item active" id="sidebarDiscover" onclick="navigateTo('discover')"><span class="icon">✨</span> Discover</div>
        <div class="sidebar-item" id="sidebarMatches" onclick="navigateTo('matches')"><span class="icon">💞</span> Matches <span class="sidebar-badge" id="matchCountBadge">3</span></div>
        <div class="sidebar-item" id="sidebarChat" onclick="navigateTo('chat')"><span class="icon">💬</span> Messages <span class="sidebar-badge">2</span></div>
        <div class="sidebar-item" id="sidebarProfile" onclick="navigateTo('profile')"><span class="icon">👤</span> Profile</div>
        <div class="sidebar-item" id="sidebarSettings" onclick="navigateTo('settings')"><span class="icon">⚙️</span> Settings</div>
        <div style="border-top:1px solid var(--border);margin:12px 0"></div>
        <div class="sidebar-item" style="background:rgba(255,78,106,0.06);border:1px solid rgba(255,78,106,0.15)"><span class="icon">⚡</span> Premium <span style="font-size:10px;background:var(--grad-main);color:white;padding:2px 8px;border-radius:50px;margin-left:auto">PRO</span></div>
        <div class="sidebar-item" onclick="handleLogout()"><span class="icon">🚪</span> Log Out</div>
      </div>
    </aside>

    <!-- Main area -->
    <main class="main-content">

      <!-- DISCOVER PANEL -->
      <div class="dash-panel active" id="panelDiscover">
        <div class="discover-header">
          <h2>Discover People</h2>
          <div style="display:flex;gap:10px;align-items:center">
            <div class="view-toggle">
              <div class="view-btn active" id="btnSwipe" onclick="setView('swipe')">❤️ Swipe</div>
              <div class="view-btn" id="btnGrid" onclick="setView('grid')">🔲 Grid</div>
            </div>
          </div>
        </div>

        <!-- Filters -->
        <div class="filter-bar card">
          <div class="filter-group">
            <label>Looking for</label>
            <select id="filterGender"><option>Everyone</option><option>Women</option><option>Men</option><option>Non-binary</option></select>
          </div>
          <div class="filter-group">
            <label>Age range</label>
            <input type="range" id="filterAge" min="18" max="60" value="40" oninput="document.getElementById('filterAgeVal').textContent='18–'+this.value">
            <div class="range-val">18–<span id="filterAgeVal">40</span></div>
          </div>
          <div class="filter-group">
            <label>Location</label>
            <select id="filterLocation"><option>Nearby</option><option>My City</option><option>Anywhere</option></select>
          </div>
          <div class="filter-group">
            <label>Interests</label>
            <select id="filterInterest"><option>Any</option><option>Art</option><option>Music</option><option>Sports</option><option>Travel</option><option>Food</option></select>
          </div>
          <button class="btn btn-primary btn-sm" onclick="showNotif('🔍','Filters Applied','Showing updated results')">Apply</button>
        </div>

        <!-- Swipe view -->
        <div id="swipeView" class="swipe-mode">
          <div class="swipe-card-stack" id="swipeStack">
            <!-- Cards rendered by JS -->
          </div>
          <div class="swipe-actions">
            <button class="swipe-btn pass" onclick="swipeCard('left')" title="Pass">✕</button>
            <button class="swipe-btn like" onclick="swipeCard('right')" title="Like">♥</button>
            <button class="swipe-btn super" onclick="swipeCard('super')" title="Super Like">★</button>
          </div>
          <p style="font-size:13px;color:var(--text-soft);text-align:center">Swipe right to like · left to pass · ★ to super like</p>
        </div>

        <!-- Grid view -->
        <div id="gridView" class="grid-mode" style="display:none">
          <!-- Grid cards rendered by JS -->
        </div>
      </div>

      <!-- MATCHES PANEL -->
      <div class="dash-panel" id="panelMatches">
        <h2 style="font-family:'Playfair Display',serif;font-size:28px;margin-bottom:8px">Your Matches 💞</h2>
        <p style="color:var(--text-soft);margin-bottom:24px">People who liked you back — say hello!</p>
        <div class="matches-grid" id="matchesGrid"><!-- rendered by JS --></div>
      </div>

      <!-- CHAT PANEL -->
      <div class="dash-panel" id="panelChat">
        <div class="chat-layout" id="chatLayout">
          <div class="chat-list" id="chatList">
            <div class="chat-list-header">Messages 💬</div>
            <!-- rendered by JS -->
          </div>
          <div class="chat-main" id="chatMain">
            <div class="chat-empty">
              <div class="big-icon">💬</div>
              <p>Select a conversation</p>
            </div>
          </div>
        </div>
      </div>

      <!-- PROFILE PANEL -->
      <div class="dash-panel" id="panelProfile">
        <div class="profile-layout">
          <div class="card profile-header-card">
            <div class="profile-avatar-container">
              <img class="profile-avatar-lg" id="profileAvatar" src="" alt="Profile">
              <div class="avatar-edit-btn" onclick="document.getElementById('avatarUpload').click()">✏️</div>
              <input type="file" id="avatarUpload" accept="image/*" style="display:none" onchange="handleAvatarUpload(event)">
            </div>
            <div class="profile-header-info">
              <h2 id="profileNameDisplay">Alex Johnson</h2>
              <div class="subtext" id="profileSubtext">25 · New York · Looking for connection</div>
              <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:8px" id="profileTagsDisplay"></div>
              <div class="profile-completion">
                <div class="completion-label">Profile completion: <strong id="completionPct">70%</strong></div>
                <div class="completion-bar"><div class="completion-fill" id="completionFill" style="width:70%"></div></div>
              </div>
            </div>
          </div>

          <div class="card section-card">
            <h3>✍️ About Me</h3>
            <div class="form-group">
              <label>Display Name</label>
              <input type="text" id="editName" placeholder="Your name" oninput="updateProfilePreview()">
            </div>
            <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:16px">
              <div class="form-group"><label>Age</label><input type="number" id="editAge" placeholder="Age" oninput="updateProfilePreview()"></div>
              <div class="form-group"><label>Gender</label><select id="editGender" onchange="updateProfilePreview()"><option>Woman</option><option>Man</option><option>Non-binary</option></select></div>
              <div class="form-group"><label>Location</label><input type="text" id="editLocation" placeholder="City" oninput="updateProfilePreview()"></div>
            </div>
            <div class="form-group">
              <label>Bio</label>
              <textarea id="editBio" rows="4" placeholder="Tell people about yourself..." oninput="updateProfilePreview()"></textarea>
            </div>
          </div>

          <div class="card section-card">
            <h3>🎨 Interests</h3>
            <div class="interests-picker" id="interestsPicker">
              <!-- rendered by JS -->
            </div>
          </div>

          <div class="card section-card">
            <h3>📸 Photos</h3>
            <div class="photo-grid" id="photoGrid">
              <!-- rendered by JS -->
            </div>
          </div>

          <div style="display:flex;gap:12px;flex-wrap:wrap">
            <button class="btn btn-primary" onclick="saveProfile()">Save Changes ✨</button>
            <button class="btn btn-ghost" onclick="navigateTo('settings')">⚙️ Settings</button>
          </div>
        </div>
      </div>

      <!-- SETTINGS PANEL -->
      <div class="dash-panel" id="panelSettings">
        <div class="settings-sections">
          <h2 style="font-family:'Playfair Display',serif;font-size:28px;margin-bottom:24px">Settings ⚙️</h2>

          <div class="card section-card">
            <h3>🔔 Notifications</h3>
            <div class="settings-item">
              <div class="settings-item-info"><h4>New Matches</h4><p>Get notified when someone likes you back</p></div>
              <div class="toggle on" onclick="this.classList.toggle('on')"></div>
            </div>
            <div class="settings-item">
              <div class="settings-item-info"><h4>New Messages</h4><p>Alert when a match messages you</p></div>
              <div class="toggle on" onclick="this.classList.toggle('on')"></div>
            </div>
            <div class="settings-item">
              <div class="settings-item-info"><h4>Profile Views</h4><p>Know who's been checking you out</p></div>
              <div class="toggle" onclick="this.classList.toggle('on')"></div>
            </div>
          </div>

          <div class="card section-card">
            <h3>🔍 Discovery</h3>
            <div class="settings-item">
              <div class="settings-item-info"><h4>Show Me in Discovery</h4><p>Others can find your profile</p></div>
              <div class="toggle on" onclick="this.classList.toggle('on')"></div>
            </div>
            <div class="settings-item">
              <div class="settings-item-info"><h4>Distance</h4><p>Maximum distance to show matches</p></div>
              <select style="width:120px"><option>25 mi</option><option>50 mi</option><option>100 mi</option><option>Anywhere</option></select>
            </div>
          </div>

          <div class="card section-card">
            <h3>🎨 Appearance</h3>
            <div class="settings-item">
              <div class="settings-item-info"><h4>Dark Mode</h4><p>Switch to a darker interface</p></div>
              <div class="toggle" id="darkToggle" onclick="toggleDark()"></div>
            </div>
          </div>

          <div class="card section-card">
            <h3>⚡ HeartLink Premium</h3>
            <div style="background:var(--grad-soft);border-radius:var(--radius-sm);padding:20px;margin-bottom:16px">
              <div style="font-size:24px;margin-bottom:8px">👑</div>
              <h4 style="font-weight:700;margin-bottom:8px">Unlock Premium Features</h4>
              <ul style="color:var(--text-soft);font-size:14px;list-style:none;display:flex;flex-direction:column;gap:6px">
                <li>✓ See who liked you</li><li>✓ Unlimited likes</li><li>✓ 5 Super Likes/day</li><li>✓ Profile Boost</li>
              </ul>
            </div>
            <button class="btn btn-primary" onclick="showNotif('⚡','Premium','Coming soon — stay tuned!')">Upgrade to Premium ⚡</button>
          </div>

          <div class="card section-card">
            <h3>🔐 Account</h3>
            <div class="settings-item">
              <div class="settings-item-info"><h4>Change Password</h4><p>Update your login credentials</p></div>
              <button class="btn btn-ghost btn-sm">Change</button>
            </div>
            <div class="settings-item">
              <div class="settings-item-info"><h4>Log Out</h4><p>Sign out of your account</p></div>
              <button class="btn btn-outline btn-sm" onclick="handleLogout()">Log Out</button>
            </div>
            <div class="settings-item">
              <div class="settings-item-info"><h4 style="color:var(--rose)">Delete Account</h4><p>Permanently remove your profile</p></div>
              <button class="btn btn-sm" style="background:rgba(255,78,106,0.1);color:var(--rose)">Delete</button>
            </div>
          </div>
        </div>
      </div>

    </main>
  </div>
</div>

<script>
// ===== STATE =====
let appState = {
  isLoggedIn: false,
  currentUser: null,
  currentPanel: 'discover',
  swipeIndex: 0,
  viewMode: 'swipe',
  likedProfiles: [],
  matches: [],
  selectedChat: null,
  interests: [],
  darkMode: false,
  messages: {},
};

// ===== DEMO DATA =====
const demoProfiles = [
  { id:1, name:'Sofia', age:24, gender:'Woman', location:'New York', bio:'Artist by day, wine by night 🍷 Let's go to museums and get lost.', img:'https://i.pravatar.cc/400?img=5', interests:['Art','Travel','Wine'], distance:'2 miles away' },
  { id:2, name:'Marco', age:28, gender:'Man', location:'Chicago', bio:'Chef who loves feeding people and exploring new cultures 🍳', img:'https://i.pravatar.cc/400?img=8', interests:['Cooking','Travel','Music'], distance:'5 miles away' },
  { id:3, name:'Aria', age:26, gender:'Woman', location:'Los Angeles', bio:'Musician. I write songs about interesting people I meet 🎸', img:'https://i.pravatar.cc/400?img=16', interests:['Music','Hiking','Photography'], distance:'8 miles away' },
  { id:4, name:'Leo', age:31, gender:'Man', location:'Boston', bio:'Software dev who also makes sourdough bread. Balance 🍞', img:'https://i.pravatar.cc/400?img=12', interests:['Tech','Cooking','Books'], distance:'3 miles away' },
  { id:5, name:'Maya', age:27, gender:'Woman', location:'Austin', bio:'Writer, coffee addict, and lover of long conversations ✍️', img:'https://i.pravatar.cc/400?img=25', interests:['Writing','Coffee','Books'], distance:'12 miles away' },
  { id:6, name:'Jake', age:29, gender:'Man', location:'Miami', bio:'Personal trainer turned yoga enthusiast. Beach every morning 🌊', img:'https://i.pravatar.cc/400?img=33', interests:['Fitness','Yoga','Beach'], distance:'6 miles away' },
  { id:7, name:'Priya', age:25, gender:'Woman', location:'Seattle', bio:'UX designer who sketches on napkins and loves hiking trails 🏔️', img:'https://i.pravatar.cc/400?img=44', interests:['Design','Hiking','Art'], distance:'9 miles away' },
  { id:8, name:'Chris', age:32, gender:'Man', location:'Denver', bio:'Mountain climber, amateur photographer, dog dad 🐕', img:'https://i.pravatar.cc/400?img=53', interests:['Hiking','Photography','Dogs'], distance:'15 miles away' },
];

const demoMatches = [
  { id:101, name:'Sofia', age:24, location:'New York', img:'https://i.pravatar.cc/200?img=5', lastMsg:'Hey! I loved your profile 😊', time:'2m', unread:2 },
  { id:102, name:'Aria', age:26, location:'Los Angeles', img:'https://i.pravatar.cc/200?img=16', lastMsg:'Are you free this weekend?', time:'1h', unread:1 },
  { id:103, name:'Maya', age:27, location:'Austin', img:'https://i.pravatar.cc/200?img=25', lastMsg:'That book you recommended is amazing!', time:'3h', unread:0 },
];

const demoConvos = {
  101: [
    { sent:false, text:'Hey! I loved your profile 😊', time:'2:10 PM' },
    { sent:true, text:'Thanks Sofia! Yours too, your paintings are incredible!', time:'2:12 PM' },
    { sent:false, text:'Aww thank you 🥰 I just finished a new piece actually', time:'2:13 PM' },
    { sent:true, text:'Would love to see it sometime! Are you in NY often?', time:'2:15 PM' },
    { sent:false, text:'Yes! Maybe we could grab coffee and I can show you around my gallery?', time:'2:16 PM' },
  ],
  102: [
    { sent:false, text:'Are you free this weekend?', time:'Yesterday' },
    { sent:true, text:'Maybe Saturday! What do you have in mind?', time:'Yesterday' },
  ],
  103: [
    { sent:true, text:'Have you read The Midnight Library? I think you\'d love it', time:'3h ago' },
    { sent:false, text:'That book you recommended is amazing!', time:'2h ago' },
  ],
};

const interestOptions = ['Art','Music','Travel','Food','Hiking','Books','Fitness','Photography','Cooking','Tech','Coffee','Movies','Gaming','Yoga','Dogs','Wine','Dancing','Poetry'];

const avatarColors = ['#FF4E6A','#8B2FC9','#FFB347','#22c55e','#3b82f6'];

// ===== PAGE ROUTING =====
function goToPage(page, tab) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('page-' + (page === 'dashboard' ? 'dashboard' : page === 'home' ? 'home' : 'auth')).classList.add('active');
  if (page === 'auth' && tab) switchAuthTab(tab);
  window.scrollTo(0, 0);
}

function navigateTo(panel) {
  // Update active nav
  ['discover','matches','chat','profile','settings'].forEach(p => {
    const el = document.getElementById('sidebar'+p.charAt(0).toUpperCase()+p.slice(1));
    if (el) el.classList.toggle('active', p === panel);
    const navEl = document.getElementById('nav'+p.charAt(0).toUpperCase()+p.slice(1));
    if (navEl) navEl.classList.toggle('active', p === panel);
  });
  // Show correct panel
  document.querySelectorAll('.dash-panel').forEach(p => p.classList.remove('active'));
  const panelEl = document.getElementById('panel'+panel.charAt(0).toUpperCase()+panel.slice(1));
  if (panelEl) panelEl.classList.add('active');
  appState.currentPanel = panel;
  goToPage('dashboard');
}

// ===== AUTH =====
function switchAuthTab(tab) {
  ['login','signup'].forEach(t => {
    document.getElementById('tab'+t.charAt(0).toUpperCase()+t.slice(1)).classList.toggle('active', t===tab);
    document.getElementById('form'+t.charAt(0).toUpperCase()+t.slice(1)).classList.toggle('active', t===tab);
  });
}

function validateEmail(e) { return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(e); }

function showErr(id, show) {
  document.getElementById(id).classList.toggle('show', show);
}

function handleLogin() {
  const email = document.getElementById('loginEmail').value.trim();
  const pw = document.getElementById('loginPassword').value;
  let ok = true;
  if (!validateEmail(email)) { showErr('loginEmailErr', true); ok = false; } else showErr('loginEmailErr', false);
  if (!pw) { showErr('loginPwErr', true); ok = false; } else showErr('loginPwErr', false);
  if (!ok) return;
  loginUser(email.split('@')[0]);
}

function handleSignup() {
  const name = document.getElementById('signupName').value.trim();
  const age = parseInt(document.getElementById('signupAge').value);
  const email = document.getElementById('signupEmail').value.trim();
  const pw = document.getElementById('signupPassword').value;
  let ok = true;
  if (!name) { showErr('signupNameErr', true); ok = false; } else showErr('signupNameErr', false);
  if (!age || age < 18) { showErr('signupAgeErr', true); ok = false; } else showErr('signupAgeErr', false);
  if (!validateEmail(email)) { showErr('signupEmailErr', true); ok = false; } else showErr('signupEmailErr', false);
  if (pw.length < 6) { showErr('signupPwErr', true); ok = false; } else showErr('signupPwErr', false);
  if (!ok) return;
  appState.currentUser = { name, age, email, gender: document.getElementById('signupGender').value || 'Prefer not to say', location: 'New York', bio: '' };
  populateProfileForm();
  loginUser(name);
}

function demoLogin() { loginUser('Alex'); }

function loginUser(name) {
  if (!appState.currentUser) {
    appState.currentUser = { name, age: 25, email: name+'@heartlink.app', gender: 'Person', location: 'New York', bio: 'Adventurer, coffee lover, and optimist ☀️', interests: ['Travel','Coffee','Art'] };
  }
  appState.isLoggedIn = true;
  appState.matches = [...demoMatches];
  // Set avatars
  const avatarUrl = 'https://i.pravatar.cc/150?img=3';
  ['navAvatar','sidebarAvatar','profileAvatar'].forEach(id => {
    const el = document.getElementById(id);
    if (el) el.src = avatarUrl;
  });
  document.getElementById('sidebarName').textContent = appState.currentUser.name;
  document.getElementById('navAuthLinks').style.display = 'none';
  document.getElementById('navAppLinks').style.display = 'flex';
  populateProfileForm();
  renderSwipeCards();
  renderGridCards();
  renderMatches();
  renderChatList();
  renderInterestsPicker();
  renderPhotoGrid();
  updateProfilePreview();
  navigateTo('discover');
  showNotif('💖', 'Welcome back!', 'Ready to find your match?');
  // Schedule a demo notification
  setTimeout(() => showNotif('💞', 'New Match!', 'Sofia liked you back!'), 4000);
}

function handleLogout() {
  appState.isLoggedIn = false;
  appState.currentUser = null;
  document.getElementById('navAuthLinks').style.display = 'flex';
  document.getElementById('navAppLinks').style.display = 'none';
  goToPage('home');
  showNotif('👋', 'Logged Out', 'Come back soon!');
}

// ===== SWIPE SYSTEM =====
let swipeProfiles = [...demoProfiles];

function renderSwipeCards() {
  const stack = document.getElementById('swipeStack');
  stack.innerHTML = '';
  const visible = swipeProfiles.slice(appState.swipeIndex, appState.swipeIndex + 2);
  visible.reverse().forEach((p, i) => {
    const card = document.createElement('div');
    card.className = 'swipe-card ' + (i === visible.length - 1 ? 'front' : 'behind');
    card.id = 'swipeCard' + p.id;
    card.innerHTML = `
      <div class="like-overlay" id="likeOverlay${p.id}">LIKE</div>
      <div class="pass-overlay" id="passOverlay${p.id}">NOPE</div>
      <img src="${p.img}" alt="${p.name}">
      <div class="swipe-card-info">
        <h3>${p.name} <span class="age">${p.age}</span></h3>
        <div class="location">📍 ${p.distance}</div>
        <div class="bio">${p.bio}</div>
        <div class="swipe-card-tags">${p.interests.map(t=>`<span class="swipe-card-tag">${t}</span>`).join('')}</div>
      </div>`;
    // Drag to swipe
    let startX, dragging = false;
    card.addEventListener('mousedown', e => { startX = e.clientX; dragging = true; });
    document.addEventListener('mousemove', e => {
      if (!dragging || !card.classList.contains('front')) return;
      const dx = e.clientX - startX;
      card.style.transform = `translateX(${dx}px) rotate(${dx * 0.05}deg)`;
      document.getElementById('likeOverlay'+p.id).style.opacity = Math.max(0, dx / 80);
      document.getElementById('passOverlay'+p.id).style.opacity = Math.max(0, -dx / 80);
    });
    document.addEventListener('mouseup', e => {
      if (!dragging || !card.classList.contains('front')) { dragging = false; return; }
      dragging = false;
      const dx = e.clientX - startX;
      card.style.transform = '';
      if (dx > 80) swipeCard('right');
      else if (dx < -80) swipeCard('left');
      else { document.getElementById('likeOverlay'+p.id).style.opacity=0; document.getElementById('passOverlay'+p.id).style.opacity=0; }
    });
    // Touch
    card.addEventListener('touchstart', e => { startX = e.touches[0].clientX; });
    card.addEventListener('touchmove', e => {
      if (!card.classList.contains('front')) return;
      const dx = e.touches[0].clientX - startX;
      card.style.transform = `translateX(${dx}px) rotate(${dx*0.05}deg)`;
      document.getElementById('likeOverlay'+p.id).style.opacity = Math.max(0, dx/80);
      document.getElementById('passOverlay'+p.id).style.opacity = Math.max(0, -dx/80);
    });
    card.addEventListener('touchend', e => {
      const dx = e.changedTouches[0].clientX - startX;
      card.style.transform='';
      if (dx>80) swipeCard('right'); else if(dx<-80) swipeCard('left');
    });
    stack.appendChild(card);
  });
}

function swipeCard(dir) {
  if (appState.swipeIndex >= swipeProfiles.length) return;
  const profile = swipeProfiles[appState.swipeIndex];
  const card = document.querySelector('.swipe-card.front');
  if (!card) return;
  if (dir === 'right' || dir === 'super') {
    card.classList.add('animate-right');
    const isMatch = Math.random() > 0.4;
    if (isMatch) {
      setTimeout(() => showMatchPopup(profile), 500);
    } else {
      showNotif('❤️', 'Liked!', `You liked ${profile.name}`);
    }
  } else {
    card.classList.add('animate-left');
  }
  appState.swipeIndex++;
  setTimeout(() => {
    if (appState.swipeIndex < swipeProfiles.length) renderSwipeCards();
    else {
      document.getElementById('swipeStack').innerHTML = `<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;height:100%;gap:16px;color:var(--text-soft)"><div style="font-size:60px">🌸</div><p style="font-size:18px;font-weight:600">You've seen everyone!</p><button class="btn btn-primary btn-sm" onclick="appState.swipeIndex=0;renderSwipeCards()">Start Over</button></div>`;
    }
  }, 400);
}

function showMatchPopup(profile) {
  document.getElementById('matchYourAvatar').src = 'https://i.pravatar.cc/100?img=3';
  document.getElementById('matchTheirAvatar').src = profile.img;
  document.getElementById('matchName').textContent = `You and ${profile.name} both liked each other 💕`;
  document.getElementById('matchPopup').classList.add('show');
  // Add to matches
  if (!appState.matches.find(m => m.name === profile.name)) {
    appState.matches.unshift({ id: Date.now(), name: profile.name, age: profile.age, location: profile.location, img: profile.img, lastMsg: 'New match! Say hello 👋', time: 'just now', unread: 0 });
    document.getElementById('matchCountBadge').textContent = appState.matches.length;
    renderMatches(); renderChatList();
  }
}
function closeMatch() { document.getElementById('matchPopup').classList.remove('show'); }

// Grid view
function renderGridCards() {
  const grid = document.getElementById('gridView');
  grid.innerHTML = demoProfiles.map(p => `
    <div class="grid-card">
      <img src="${p.img}" alt="${p.name}">
      <div class="grid-card-body">
        <h4>${p.name}, ${p.age}</h4>
        <p>📍 ${p.distance}</p>
        <div class="grid-card-actions">
          <button class="btn btn-primary btn-sm" onclick="swipeCard('right');showNotif('❤️','Liked!','You liked ${p.name}')">♥ Like</button>
          <button class="btn btn-ghost btn-sm" onclick="showNotif('👤','Profile','Viewing ${p.name}')">View</button>
        </div>
      </div>
    </div>`).join('');
}

function setView(mode) {
  appState.viewMode = mode;
  document.getElementById('swipeView').style.display = mode === 'swipe' ? 'flex' : 'none';
  document.getElementById('gridView').style.display = mode === 'grid' ? 'grid' : 'none';
  document.getElementById('btnSwipe').classList.toggle('active', mode==='swipe');
  document.getElementById('btnGrid').classList.toggle('active', mode==='grid');
}

// ===== MATCHES =====
function renderMatches() {
  const grid = document.getElementById('matchesGrid');
  grid.innerHTML = appState.matches.map(m => `
    <div class="match-card" onclick="openChat(${m.id})">
      <img src="${m.img}" alt="${m.name}">
      <div class="match-card-body">
        <div class="match-heart">💗</div>
        <h4>${m.name}, ${m.age}</h4>
        <p>📍 ${m.location}</p>
        <button class="btn btn-primary btn-sm" style="width:100%">Say Hello 👋</button>
      </div>
    </div>`).join('');
}

// ===== CHAT =====
function renderChatList() {
  const list = document.getElementById('chatList');
  list.innerHTML = `<div class="chat-list-header">Messages 💬</div>` + appState.matches.map(m => `
    <div class="chat-item ${appState.selectedChat === m.id ? 'active':''}" onclick="openChat(${m.id})" id="chatItem${m.id}">
      <div class="chat-item-avatar">
        <img src="${m.img}" alt="${m.name}">
        <div class="chat-online-dot"></div>
      </div>
      <div class="chat-item-info">
        <h5>${m.name}</h5>
        <p>${m.lastMsg}</p>
      </div>
      <div>
        <div class="chat-item-time">${m.time}</div>
        ${m.unread ? `<div class="chat-unread">${m.unread}</div>` : ''}
      </div>
    </div>`).join('');
}

function openChat(matchId) {
  appState.selectedChat = matchId;
  const match = appState.matches.find(m => m.id === matchId);
  if (!match) return;
  navigateTo('chat');
  renderChatList();
  if (!demoConvos[matchId]) demoConvos[matchId] = [];
  const messages = demoConvos[matchId];
  const myAvatar = 'https://i.pravatar.cc/50?img=3';
  document.getElementById('chatMain').innerHTML = `
    <div class="chat-main-header">
      <img src="${match.img}" alt="${match.name}">
      <div class="chat-main-header-info">
        <h4>${match.name}, ${match.age}</h4>
        <p>● Online now</p>
      </div>
    </div>
    <div class="chat-messages" id="chatMsgs">
      ${messages.map(m => `
        <div class="msg ${m.sent?'sent':'received'}">
          ${!m.sent ? `<img class="msg-avatar" src="${match.img}" alt="">` : ''}
          <div>
            <div class="msg-bubble">${m.text}</div>
            <div class="msg-time">${m.time}</div>
          </div>
          ${m.sent ? `<img class="msg-avatar" src="${myAvatar}" alt="">` : ''}
        </div>`).join('')}
    </div>
    <div class="chat-input-bar">
      <span style="font-size:20px;cursor:pointer" onclick="showNotif('😊','Emoji','Coming soon!')">😊</span>
      <input class="chat-input" id="chatInputField" placeholder="Message ${match.name}..." onkeydown="if(event.key==='Enter')sendMessage(${matchId})">
      <button class="chat-send-btn" onclick="sendMessage(${matchId})">➤</button>
    </div>`;
  const msgs = document.getElementById('chatMsgs');
  if (msgs) msgs.scrollTop = msgs.scrollHeight;
  // Mark as read
  match.unread = 0; renderChatList();
  document.getElementById('chatBadge').textContent = appState.matches.reduce((a,m)=>a+(m.unread||0),0)||'';
}

function sendMessage(matchId) {
  const input = document.getElementById('chatInputField');
  const text = input.value.trim();
  if (!text) return;
  input.value = '';
  const now = new Date();
  const time = now.toLocaleTimeString('en',{hour:'2-digit',minute:'2-digit'});
  if (!demoConvos[matchId]) demoConvos[matchId] = [];
  demoConvos[matchId].push({ sent: true, text, time });
  const msgs = document.getElementById('chatMsgs');
  const myAvatar = 'https://i.pravatar.cc/50?img=3';
  msgs.innerHTML += `<div class="msg sent"><div><div class="msg-bubble">${text}</div><div class="msg-time">${time}</div></div><img class="msg-avatar" src="${myAvatar}" alt=""></div>`;
  msgs.scrollTop = msgs.scrollHeight;
  // Auto-reply
  const match = appState.matches.find(m => m.id === matchId);
  const replies = ["That's so interesting! 😊","I totally agree with that!","Haha yes! 😄","Tell me more!","I feel the same way ✨","You're so funny 😂","Absolutely! When are you free?"];
  setTimeout(() => {
    const reply = replies[Math.floor(Math.random()*replies.length)];
    demoConvos[matchId].push({ sent:false, text:reply, time });
    msgs.innerHTML += `<div class="msg received"><img class="msg-avatar" src="${match.img}" alt=""><div><div class="msg-bubble">${reply}</div><div class="msg-time">${time}</div></div></div>`;
    msgs.scrollTop = msgs.scrollHeight;
    showNotif('💬', match.name, reply);
  }, 1500 + Math.random()*1500);
}

// ===== PROFILE =====
function populateProfileForm() {
  const u = appState.currentUser;
  if (!u) return;
  document.getElementById('editName').value = u.name || '';
  document.getElementById('editAge').value = u.age || '';
  document.getElementById('editLocation').value = u.location || '';
  document.getElementById('editBio').value = u.bio || '';
  appState.interests = u.interests || ['Travel','Coffee'];
}

function renderInterestsPicker() {
  const picker = document.getElementById('interestsPicker');
  picker.innerHTML = interestOptions.map(i => `<div class="tag ${appState.interests.includes(i)?'active':''}" onclick="toggleInterest('${i}',this)">${i}</div>`).join('');
}

function toggleInterest(interest, el) {
  el.classList.toggle('active');
  if (appState.interests.includes(interest)) {
    appState.interests = appState.interests.filter(i => i !== interest);
  } else if (appState.interests.length < 8) {
    appState.interests.push(interest);
  } else {
    el.classList.remove('active');
    showNotif('ℹ️','Max Interests','You can select up to 8 interests');
  }
  updateCompletion();
}

function renderPhotoGrid() {
  const grid = document.getElementById('photoGrid');
  const photos = ['https://i.pravatar.cc/200?img=3','','','','',''];
  grid.innerHTML = photos.map((p,i) => `
    <div class="photo-slot" onclick="showNotif('📸','Photos','Photo upload coming soon!')">
      ${p ? `<img src="${p}" alt="photo">` : `<span>${i===0?'📷':'+'}</span>`}
    </div>`).join('');
}

function updateProfilePreview() {
  const name = document.getElementById('editName').value || 'Your Name';
  const age = document.getElementById('editAge').value || '?';
  const loc = document.getElementById('editLocation').value || 'Location';
  const gender = document.getElementById('editGender').value || '';
  document.getElementById('profileNameDisplay').textContent = name;
  document.getElementById('profileSubtext').textContent = `${age} · ${loc} · ${gender}`;
  const tagsDivs = appState.interests.map(i => `<span class="tag active" style="pointer-events:none">${i}</span>`).join('');
  document.getElementById('profileTagsDisplay').innerHTML = tagsDivs;
  updateCompletion();
}

function updateCompletion() {
  const fields = [
    document.getElementById('editName').value,
    document.getElementById('editAge').value,
    document.getElementById('editBio').value,
    document.getElementById('editLocation').value,
    appState.interests.length > 0 ? 'yes' : '',
  ];
  const filled = fields.filter(Boolean).length;
  const pct = Math.round((filled / fields.length) * 100);
  document.getElementById('completionPct').textContent = pct + '%';
  document.getElementById('completionFill').style.width = pct + '%';
}

function saveProfile() {
  const u = appState.currentUser;
  u.name = document.getElementById('editName').value || u.name;
  u.age = document.getElementById('editAge').value || u.age;
  u.location = document.getElementById('editLocation').value || u.location;
  u.bio = document.getElementById('editBio').value || u.bio;
  u.interests = [...appState.interests];
  document.getElementById('sidebarName').textContent = u.name;
  showNotif('✅', 'Profile Saved!', 'Your changes look great');
}

function handleAvatarUpload(e) {
  const file = e.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = ev => {
    const url = ev.target.result;
    ['navAvatar','sidebarAvatar','profileAvatar'].forEach(id => {
      const el = document.getElementById(id);
      if (el) el.src = url;
    });
    showNotif('📸', 'Photo Updated!', 'Looking great!');
  };
  reader.readAsDataURL(file);
}

// ===== NOTIFICATIONS =====
function showNotif(icon, title, msg) {
  const container = document.getElementById('notifContainer');
  const notif = document.createElement('div');
  notif.className = 'notif';
  notif.innerHTML = `<div class="notif-icon">${icon}</div><div class="notif-text"><h5>${title}</h5><p>${msg}</p></div>`;
  container.appendChild(notif);
  setTimeout(() => { notif.style.opacity='0'; notif.style.transform='translateX(120%)'; setTimeout(()=>notif.remove(), 300); }, 4000);
}

// ===== DARK MODE =====
function toggleDark() {
  appState.darkMode = !appState.darkMode;
  document.body.classList.toggle('dark', appState.darkMode);
  document.getElementById('darkToggle').classList.toggle('on', appState.darkMode);
}

// ===== UTILS =====
function togglePw(id) {
  const el = document.getElementById(id);
  el.type = el.type === 'password' ? 'text' : 'password';
}

function toggleMobileNav() {
  document.getElementById('mobileNav').classList.toggle('open');
}

// Close mobile nav on outside click
document.addEventListener('click', e => {
  const nav = document.getElementById('mobileNav');
  if (nav.classList.contains('open') && !nav.contains(e.target) && !e.target.closest('.hamburger')) {
    nav.classList.remove('open');
  }
});

// ===== INIT =====
window.addEventListener('DOMContentLoaded', () => {
  // Initial render already done via goToPage('home')
  document.getElementById('navAppLinks').style.display = 'none';
});
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HeartLink — Find Your Match</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
/* ===== CSS VARIABLES & RESET ===== */
:root {
  --rose: #FF4E6A;
  --rose-light: #FF8FA3;
  --rose-dark: #D63653;
  --plum: #8B2FC9;
  --plum-light: #B366E8;
  --gold: #FFB347;
  --cream: #FFF8F5;
  --white: #FFFFFF;
  --text-dark: #1A0A12;
  --text-mid: #5A3A48;
  --text-soft: #9B7585;
  --border: rgba(255,78,106,0.15);
  --card-bg: rgba(255,255,255,0.85);
  --shadow-sm: 0 2px 12px rgba(139,47,201,0.08);
  --shadow-md: 0 8px 32px rgba(139,47,201,0.14);
  --shadow-lg: 0 20px 60px rgba(139,47,201,0.2);
  --grad-main: linear-gradient(135deg, #FF4E6A 0%, #8B2FC9 100%);
  --grad-soft: linear-gradient(135deg, #FFE8ED 0%, #EDD9FF 100%);
  --grad-bg: linear-gradient(160deg, #FFF0F3 0%, #F5EAFF 50%, #FFF0F3 100%);
  --radius-sm: 12px;
  --radius-md: 20px;
  --radius-lg: 32px;
  --radius-xl: 48px;
  --transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; font-size: 16px; }
body {
  font-family: 'DM Sans', sans-serif;
  background: var(--grad-bg);
  color: var(--text-dark);
  min-height: 100vh;
  overflow-x: hidden;
}
/* ===== UTILITY ===== */
.hidden { display: none !important; }
.page { display: none; min-height: 100vh; }
.page.active { display: block; }
.btn {
  display: inline-flex; align-items: center; justify-content: center; gap: 8px;
  padding: 14px 28px; border-radius: 50px; border: none; cursor: pointer;
  font-family: 'DM Sans', sans-serif; font-weight: 600; font-size: 15px;
  transition: var(--transition); text-decoration: none; white-space: nowrap;
}
.btn-primary {
  background: var(--grad-main); color: white;
  box-shadow: 0 4px 20px rgba(255,78,106,0.4);
}
.btn-primary:hover { transform: translateY(-2px); box-shadow: 0 8px 30px rgba(255,78,106,0.5); }
.btn-outline {
  background: transparent; color: var(--rose);
  border: 2px solid var(--rose);
}
.btn-outline:hover { background: var(--rose); color: white; transform: translateY(-2px); }
.btn-ghost {
  background: rgba(255,78,106,0.08); color: var(--rose);
}
.btn-ghost:hover { background: rgba(255,78,106,0.15); }
.btn-sm { padding: 8px 18px; font-size: 13px; }
.btn-lg { padding: 18px 40px; font-size: 17px; }
.card {
  background: var(--card-bg); backdrop-filter: blur(20px);
  border-radius: var(--radius-md); border: 1px solid var(--border);
  box-shadow: var(--shadow-md);
}
input, textarea, select {
  font-family: 'DM Sans', sans-serif; font-size: 15px;
  background: rgba(255,255,255,0.9); border: 1.5px solid var(--border);
  border-radius: var(--radius-sm); padding: 13px 16px;
  color: var(--text-dark); transition: var(--transition); width: 100%;
  outline: none;
}
input:focus, textarea:focus, select:focus {
  border-color: var(--rose); box-shadow: 0 0 0 3px rgba(255,78,106,0.12);
}
input::placeholder, textarea::placeholder { color: var(--text-soft); }
label { font-size: 13px; font-weight: 600; color: var(--text-mid); margin-bottom: 6px; display: block; letter-spacing: 0.5px; text-transform: uppercase; }
.form-group { margin-bottom: 20px; }
.error-msg { color: var(--rose); font-size: 13px; margin-top: 6px; display: none; }
.error-msg.show { display: block; }
.tag {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 6px 14px; border-radius: 50px; font-size: 13px; font-weight: 500;
  background: rgba(255,78,106,0.1); color: var(--rose); cursor: pointer;
  transition: var(--transition); border: 1.5px solid transparent;
}
.tag:hover, .tag.active { background: var(--rose); color: white; border-color: var(--rose); }
/* ===== FLOATING SHAPES (background decoration) ===== */
.bg-shapes { position: fixed; inset: 0; pointer-events: none; z-index: 0; overflow: hidden; }
.shape {
  position: absolute; border-radius: 50%;
  background: var(--grad-main); opacity: 0.04;
  animation: float 8s ease-in-out infinite;
}
.shape:nth-child(1) { width: 400px; height: 400px; top: -100px; right: -100px; animation-delay: 0s; }
.shape:nth-child(2) { width: 250px; height: 250px; bottom: 10%; left: -80px; animation-delay: 3s; }
.shape:nth-child(3) { width: 180px; height: 180px; top: 40%; right: 5%; animation-delay: 5s; }
@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-30px) rotate(10deg); }
}
/* ===== NAVBAR ===== */
.navbar {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  padding: 0 24px; height: 68px;
  display: flex; align-items: center; justify-content: space-between;
  background: rgba(255,248,245,0.92); backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border);
  transition: var(--transition);
}
.nav-logo {
  font-family: 'Playfair Display', serif; font-size: 24px; font-weight: 700;
  background: var(--grad-main); -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  background-clip: text; cursor: pointer; display: flex; align-items: center; gap: 8px;
}
.nav-logo .heart-icon { font-size: 22px; -webkit-text-fill-color: initial; }
.nav-links { display: flex; align-items: center; gap: 8px; }
.nav-link {
  padding: 8px 16px; border-radius: 50px; font-weight: 500; font-size: 14px;
  color: var(--text-mid); cursor: pointer; transition: var(--transition);
  display: flex; align-items: center; gap: 6px; position: relative;
}
.nav-link:hover { color: var(--rose); background: rgba(255,78,106,0.07); }
.nav-link.active { color: var(--rose); background: rgba(255,78,106,0.1); }
.notif-badge {
  position: absolute; top: 4px; right: 8px; width: 8px; height: 8px;
  background: var(--rose); border-radius: 50%; border: 2px solid var(--cream);
}
.nav-avatar {
  width: 36px; height: 36px; border-radius: 50%; object-fit: cover; cursor: pointer;
  border: 2px solid var(--rose); transition: var(--transition);
}
.nav-avatar:hover { transform: scale(1.1); }
.hamburger { display: none; flex-direction: column; gap: 5px; cursor: pointer; padding: 4px; }
.hamburger span { width: 24px; height: 2px; background: var(--text-dark); border-radius: 2px; transition: var(--transition); }
/* ===== HOME PAGE ===== */
#page-home { padding-top: 68px; }
.hero {
  min-height: calc(100vh - 68px);
  display: flex; align-items: center; justify-content: center;
  padding: 60px 24px; position: relative; z-index: 1;
}
.hero-content { text-align: center; max-width: 720px; }
.hero-badge {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 8px 20px; border-radius: 50px; background: rgba(255,78,106,0.1);
  color: var(--rose); font-size: 13px; font-weight: 600; margin-bottom: 28px;
  border: 1px solid rgba(255,78,106,0.2); animation: fadeUp 0.6s ease both;
}
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
.hero h1 {
  font-family: 'Playfair Display', serif; font-size: clamp(44px, 8vw, 80px);
  line-height: 1.08; color: var(--text-dark); margin-bottom: 24px;
  animation: fadeUp 0.6s 0.1s ease both;
}
.hero h1 em { font-style: italic; background: var(--grad-main); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
.hero p {
  font-size: 18px; color: var(--text-soft); line-height: 1.7; margin-bottom: 40px;
  animation: fadeUp 0.6s 0.2s ease both;
}
.hero-actions { display: flex; gap: 16px; justify-content: center; flex-wrap: wrap; animation: fadeUp 0.6s 0.3s ease both; }
.hero-stats {
  display: flex; gap: 40px; justify-content: center; margin-top: 60px;
  animation: fadeUp 0.6s 0.4s ease both;
}
.stat { text-align: center; }
.stat-num { font-family: 'Playfair Display', serif; font-size: 36px; font-weight: 700; background: var(--grad-main); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
.stat-label { font-size: 13px; color: var(--text-soft); margin-top: 4px; }
.floating-cards {
  position: absolute; inset: 0; pointer-events: none; z-index: -1;
  overflow: hidden;
}
.float-card {
  position: absolute; width: 120px; background: var(--card-bg);
  border-radius: var(--radius-md); border: 1px solid var(--border);
  box-shadow: var(--shadow-md); padding: 14px; text-align: center;
  animation: floatCard 6s ease-in-out infinite;
}
.float-card img { width: 52px; height: 52px; border-radius: 50%; object-fit: cover; margin-bottom: 6px; }
.float-card .fc-name { font-size: 12px; font-weight: 600; }
.float-card .fc-match { font-size: 11px; color: var(--rose); }
.float-card:nth-child(1) { left: 5%; top: 20%; animation-delay: 0s; }
.float-card:nth-child(2) { right: 5%; top: 25%; animation-delay: 2s; }
.float-card:nth-child(3) { left: 8%; bottom: 20%; animation-delay: 4s; }
.float-card:nth-child(4) { right: 8%; bottom: 25%; animation-delay: 1s; }
@keyframes floatCard {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-16px); }
}
/* Features section */
.features { padding: 80px 24px; position: relative; z-index: 1; }
.section-title { text-align: center; margin-bottom: 60px; }
.section-title h2 { font-family: 'Playfair Display', serif; font-size: clamp(32px, 5vw, 48px); margin-bottom: 12px; }
.section-title p { color: var(--text-soft); font-size: 17px; }
.features-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 24px; max-width: 1100px; margin: 0 auto; }
.feature-card {
  padding: 32px; border-radius: var(--radius-md);
  background: var(--card-bg); border: 1px solid var(--border);
  box-shadow: var(--shadow-sm); transition: var(--transition);
  position: relative; overflow: hidden;
}
.feature-card::before {
  content: ''; position: absolute; top: 0; left: 0; right: 0; height: 3px;
  background: var(--grad-main); transform: scaleX(0); transition: var(--transition);
}
.feature-card:hover { transform: translateY(-6px); box-shadow: var(--shadow-md); }
.feature-card:hover::before { transform: scaleX(1); }
.feature-icon { font-size: 36px; margin-bottom: 16px; }
.feature-card h3 { font-size: 20px; font-weight: 700; margin-bottom: 10px; }
.feature-card p { color: var(--text-soft); font-size: 14px; line-height: 1.65; }
/* Profiles showcase */
.profiles-section { padding: 80px 24px; position: relative; z-index: 1; }
.profiles-scroll { display: flex; gap: 20px; overflow-x: auto; padding-bottom: 16px; max-width: 1100px; margin: 0 auto; scrollbar-width: none; }
.profiles-scroll::-webkit-scrollbar { display: none; }
.profile-preview-card {
  flex: 0 0 220px; border-radius: var(--radius-md); overflow: hidden;
  position: relative; cursor: pointer; transition: var(--transition);
}
.profile-preview-card:hover { transform: scale(1.04); }
.profile-preview-card img { width: 100%; height: 300px; object-fit: cover; }
.profile-preview-overlay {
  position: absolute; bottom: 0; left: 0; right: 0;
  background: linear-gradient(to top, rgba(0,0,0,0.85) 0%, transparent 100%);
  padding: 20px 16px 16px; color: white;
}
.profile-preview-overlay h4 { font-size: 18px; font-weight: 700; }
.profile-preview-overlay p { font-size: 13px; opacity: 0.8; }
/* CTA section */
.cta-section {
  padding: 100px 24px; text-align: center; position: relative; z-index: 1;
  background: var(--grad-main); margin: 0 24px 80px; border-radius: var(--radius-lg);
  box-shadow: var(--shadow-lg); color: white;
}
.cta-section h2 { font-family: 'Playfair Display', serif; font-size: clamp(32px, 5vw, 52px); margin-bottom: 16px; }
.cta-section p { font-size: 18px; opacity: 0.85; margin-bottom: 36px; }
.btn-white { background: white; color: var(--rose); }
.btn-white:hover { transform: translateY(-3px); box-shadow: 0 12px 40px rgba(0,0,0,0.2); }
/* Footer */
footer { padding: 40px 24px; text-align: center; color: var(--text-soft); font-size: 14px; position: relative; z-index: 1; }
/* ===== AUTH PAGES ===== */
#page-auth { padding-top: 68px; display: flex; align-items: center; justify-content: center; min-height: 100vh; padding: 100px 24px 60px; }
.auth-container { width: 100%; max-width: 440px; }
.auth-card { padding: 48px 40px; }
.auth-header { text-align: center; margin-bottom: 36px; }
.auth-header h2 { font-family: 'Playfair Display', serif; font-size: 32px; margin-bottom: 8px; }
.auth-header p { color: var(--text-soft); font-size: 15px; }
.auth-tabs { display: flex; background: rgba(255,78,106,0.07); border-radius: 50px; padding: 4px; margin-bottom: 32px; }
.auth-tab {
  flex: 1; text-align: center; padding: 10px; border-radius: 50px;
  cursor: pointer; font-weight: 600; font-size: 14px; transition: var(--transition); color: var(--text-soft);
}
.auth-tab.active { background: var(--grad-main); color: white; box-shadow: 0 4px 14px rgba(255,78,106,0.35); }
.auth-form { display: none; }
.auth-form.active { display: block; }
.auth-divider { display: flex; align-items: center; gap: 12px; margin: 24px 0; color: var(--text-soft); font-size: 13px; }
.auth-divider::before, .auth-divider::after { content: ''; flex: 1; height: 1px; background: var(--border); }
.social-btn {
  width: 100%; padding: 13px; border-radius: var(--radius-sm); border: 1.5px solid var(--border);
  background: white; cursor: pointer; font-family: 'DM Sans', sans-serif; font-size: 14px;
  font-weight: 500; display: flex; align-items: center; justify-content: center; gap: 10px;
  transition: var(--transition); color: var(--text-dark); margin-bottom: 12px;
}
.social-btn:hover { border-color: var(--rose); transform: translateY(-1px); }
.auth-switch { text-align: center; margin-top: 20px; font-size: 14px; color: var(--text-soft); }
.auth-switch a { color: var(--rose); font-weight: 600; cursor: pointer; }
.pw-wrapper { position: relative; }
.pw-toggle {
  position: absolute; right: 14px; top: 50%; transform: translateY(-50%);
  cursor: pointer; color: var(--text-soft); font-size: 18px; user-select: none;
}
/* ===== DASHBOARD ===== */
#page-dashboard { padding-top: 68px; }
.app-layout { display: flex; min-height: calc(100vh - 68px); }
.sidebar {
  width: 260px; flex-shrink: 0; padding: 24px 16px;
  border-right: 1px solid var(--border); background: rgba(255,255,255,0.6);
  backdrop-filter: blur(20px); position: sticky; top: 68px; height: calc(100vh - 68px);
  overflow-y: auto; z-index: 10;
}
.sidebar-user { display: flex; align-items: center; gap: 12px; padding: 16px; border-radius: var(--radius-md); background: var(--grad-soft); margin-bottom: 20px; cursor: pointer; transition: var(--transition); }
.sidebar-user:hover { transform: translateX(4px); }
.sidebar-avatar { width: 48px; height: 48px; border-radius: 50%; object-fit: cover; border: 2px solid var(--rose); }
.sidebar-user-info h4 { font-size: 15px; font-weight: 700; }
.sidebar-user-info p { font-size: 12px; color: var(--text-soft); }
.sidebar-online { display: flex; align-items: center; gap: 5px; font-size: 12px; color: #22c55e; font-weight: 500; }
.sidebar-online::before { content: ''; width: 7px; height: 7px; background: #22c55e; border-radius: 50%; }
.sidebar-nav { display: flex; flex-direction: column; gap: 4px; }
.sidebar-item {
  display: flex; align-items: center; gap: 12px; padding: 12px 16px;
  border-radius: var(--radius-sm); cursor: pointer; transition: var(--transition);
  color: var(--text-mid); font-weight: 500; font-size: 14px; position: relative;
}
.sidebar-item:hover { background: rgba(255,78,106,0.07); color: var(--rose); }
.sidebar-item.active { background: rgba(255,78,106,0.1); color: var(--rose); font-weight: 600; }
.sidebar-item .icon { font-size: 20px; width: 24px; text-align: center; }
.sidebar-badge { margin-left: auto; background: var(--rose); color: white; font-size: 11px; font-weight: 700; padding: 2px 7px; border-radius: 50px; }
.main-content { flex: 1; padding: 32px; overflow-y: auto; }
/* Dashboard panels */
.dash-panel { display: none; }
.dash-panel.active { display: block; }
/* Discover panel */
.discover-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 24px; flex-wrap: gap; gap: 12px; }
.discover-header h2 { font-family: 'Playfair Display', serif; font-size: 28px; }
.filter-bar {
  background: var(--card-bg); border: 1px solid var(--border); border-radius: var(--radius-md);
  padding: 20px 24px; margin-bottom: 24px; display: flex; gap: 20px; flex-wrap: wrap; align-items: flex-end;
}
.filter-group { display: flex; flex-direction: column; gap: 6px; min-width: 140px; }
.filter-group label { font-size: 12px; font-weight: 600; color: var(--text-soft); text-transform: uppercase; letter-spacing: 0.5px; }
.filter-group select, .filter-group input[type="range"] { width: 100%; }
.range-val { font-size: 13px; font-weight: 700; color: var(--rose); margin-top: 4px; }
.swipe-mode { display: flex; flex-direction: column; align-items: center; gap: 24px; }
.swipe-card-stack { position: relative; width: 340px; height: 520px; }
.swipe-card {
  position: absolute; inset: 0; border-radius: var(--radius-lg); overflow: hidden;
  box-shadow: var(--shadow-lg); cursor: grab; transition: var(--transition);
  user-select: none;
}
.swipe-card:active { cursor: grabbing; }
.swipe-card.behind { transform: scale(0.95) translateY(16px); z-index: 0; }
.swipe-card.front { z-index: 1; }
.swipe-card.animate-left { animation: swipeLeft 0.4s ease forwards; }
.swipe-card.animate-right { animation: swipeRight 0.4s ease forwards; }
@keyframes swipeLeft {
  to { transform: translateX(-150%) rotate(-20deg); opacity: 0; }
}
@keyframes swipeRight {
  to { transform: translateX(150%) rotate(20deg); opacity: 0; }
}
.swipe-card img { width: 100%; height: 100%; object-fit: cover; }
.swipe-card-info {
  position: absolute; bottom: 0; left: 0; right: 0;
  background: linear-gradient(to top, rgba(0,0,0,0.9) 0%, transparent 100%);
  padding: 32px 24px 24px; color: white;
}
.swipe-card-info h3 { font-size: 26px; font-weight: 700; margin-bottom: 4px; }
.swipe-card-info .age { font-size: 20px; opacity: 0.85; }
.swipe-card-info .location { font-size: 14px; opacity: 0.7; margin-top: 4px; }
.swipe-card-info .bio { font-size: 14px; margin-top: 8px; opacity: 0.85; }
.swipe-card-tags { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 12px; }
.swipe-card-tag { padding: 4px 12px; border-radius: 50px; background: rgba(255,255,255,0.2); backdrop-filter: blur(10px); font-size: 12px; font-weight: 500; }
.swipe-actions { display: flex; gap: 20px; align-items: center; }
.swipe-btn {
  width: 60px; height: 60px; border-radius: 50%; border: none; cursor: pointer;
  display: flex; align-items: center; justify-content: center; font-size: 24px;
  transition: var(--transition); box-shadow: var(--shadow-md);
}
.swipe-btn:hover { transform: scale(1.15); }
.swipe-btn.pass { background: white; color: #9B7585; }
.swipe-btn.like { background: var(--grad-main); color: white; width: 72px; height: 72px; font-size: 28px; }
.swipe-btn.super { background: white; color: var(--gold); }
.like-overlay, .pass-overlay {
  position: absolute; top: 30px; padding: 8px 24px; border-radius: 8px; border: 3px solid;
  font-size: 28px; font-weight: 900; letter-spacing: 2px; opacity: 0; transition: opacity 0.2s;
  transform: rotate(-10deg); z-index: 10;
}
.like-overlay { right: 20px; color: #22c55e; border-color: #22c55e; transform: rotate(15deg); }
.pass-overlay { left: 20px; color: var(--rose); border-color: var(--rose); transform: rotate(-15deg); }
/* Grid mode */
.grid-mode { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 20px; }
.grid-card { border-radius: var(--radius-md); overflow: hidden; position: relative; cursor: pointer; transition: var(--transition); box-shadow: var(--shadow-sm); }
.grid-card:hover { transform: translateY(-6px); box-shadow: var(--shadow-md); }
.grid-card img { width: 100%; height: 280px; object-fit: cover; display: block; }
.grid-card-body { padding: 16px; background: white; }
.grid-card-body h4 { font-size: 16px; font-weight: 700; margin-bottom: 4px; }
.grid-card-body p { font-size: 13px; color: var(--text-soft); }
.grid-card-actions { display: flex; gap: 8px; margin-top: 12px; }
.view-toggle { display: flex; background: rgba(255,78,106,0.07); border-radius: 50px; padding: 4px; }
.view-btn { padding: 8px 16px; border-radius: 50px; cursor: pointer; font-size: 13px; font-weight: 600; color: var(--text-soft); transition: var(--transition); }
.view-btn.active { background: var(--grad-main); color: white; }
/* Matches panel */
.matches-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 20px; }
.match-card { border-radius: var(--radius-md); overflow: hidden; box-shadow: var(--shadow-sm); background: white; text-align: center; transition: var(--transition); cursor: pointer; }
.match-card:hover { transform: translateY(-5px); box-shadow: var(--shadow-md); }
.match-card img { width: 100%; height: 200px; object-fit: cover; }
.match-card-body { padding: 16px; }
.match-card-body h4 { font-weight: 700; font-size: 16px; margin-bottom: 4px; }
.match-card-body p { font-size: 13px; color: var(--text-soft); margin-bottom: 12px; }
.match-heart { color: var(--rose); font-size: 22px; animation: heartbeat 1.2s ease infinite; }
@keyframes heartbeat {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.2); }
}
/* Chat panel */
.chat-layout { display: flex; gap: 0; height: calc(100vh - 132px); background: white; border-radius: var(--radius-md); box-shadow: var(--shadow-md); overflow: hidden; border: 1px solid var(--border); }
.chat-list { width: 300px; flex-shrink: 0; border-right: 1px solid var(--border); overflow-y: auto; }
.chat-list-header { padding: 20px; border-bottom: 1px solid var(--border); font-weight: 700; font-size: 17px; }
.chat-item { display: flex; align-items: center; gap: 12px; padding: 16px 20px; cursor: pointer; transition: var(--transition); position: relative; }
.chat-item:hover { background: rgba(255,78,106,0.05); }
.chat-item.active { background: rgba(255,78,106,0.08); }
.chat-item-avatar { position: relative; flex-shrink: 0; }
.chat-item-avatar img { width: 46px; height: 46px; border-radius: 50%; object-fit: cover; }
.chat-online-dot { position: absolute; bottom: 2px; right: 2px; width: 10px; height: 10px; background: #22c55e; border-radius: 50%; border: 2px solid white; }
.chat-item-info { flex: 1; min-width: 0; }
.chat-item-info h5 { font-size: 14px; font-weight: 700; margin-bottom: 3px; }
.chat-item-info p { font-size: 12px; color: var(--text-soft); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.chat-item-time { font-size: 11px; color: var(--text-soft); flex-shrink: 0; }
.chat-unread { position: absolute; right: 16px; bottom: 16px; background: var(--rose); color: white; font-size: 10px; font-weight: 700; width: 18px; height: 18px; border-radius: 50%; display: flex; align-items: center; justify-content: center; }
.chat-main { flex: 1; display: flex; flex-direction: column; }
.chat-main-header { padding: 16px 24px; border-bottom: 1px solid var(--border); display: flex; align-items: center; gap: 12px; }
.chat-main-header img { width: 42px; height: 42px; border-radius: 50%; object-fit: cover; }
.chat-main-header-info h4 { font-weight: 700; font-size: 15px; }
.chat-main-header-info p { font-size: 12px; color: #22c55e; font-weight: 500; }
.chat-messages { flex: 1; overflow-y: auto; padding: 24px; display: flex; flex-direction: column; gap: 16px; background: var(--cream); }
.msg { display: flex; gap: 10px; align-items: flex-end; }
.msg.sent { flex-direction: row-reverse; }
.msg-avatar { width: 32px; height: 32px; border-radius: 50%; object-fit: cover; flex-shrink: 0; }
.msg-bubble {
  max-width: 65%; padding: 12px 16px; border-radius: 18px; font-size: 14px; line-height: 1.5;
  position: relative;
}
.msg.received .msg-bubble { background: white; border-radius: 4px 18px 18px 18px; box-shadow: var(--shadow-sm); color: var(--text-dark); }
.msg.sent .msg-bubble { background: var(--grad-main); color: white; border-radius: 18px 4px 18px 18px; }
.msg-time { font-size: 11px; color: var(--text-soft); margin-top: 4px; text-align: right; }
.msg.sent .msg-time { text-align: left; }
.chat-input-bar { padding: 16px 24px; border-top: 1px solid var(--border); display: flex; gap: 12px; align-items: center; background: white; }
.chat-input { flex: 1; padding: 12px 18px; border-radius: 50px; border: 1.5px solid var(--border); font-size: 14px; }
.chat-send-btn { width: 46px; height: 46px; border-radius: 50%; border: none; background: var(--grad-main); color: white; font-size: 18px; cursor: pointer; display: flex; align-items: center; justify-content: center; transition: var(--transition); flex-shrink: 0; }
.chat-send-btn:hover { transform: scale(1.1); box-shadow: 0 4px 16px rgba(255,78,106,0.4); }
.chat-empty { flex: 1; display: flex; align-items: center; justify-content: center; flex-direction: column; gap: 16px; color: var(--text-soft); }
.chat-empty .big-icon { font-size: 60px; opacity: 0.3; }
/* Profile panel */
.profile-layout { max-width: 800px; margin: 0 auto; }
.profile-header-card { padding: 32px; margin-bottom: 24px; display: flex; gap: 28px; align-items: flex-start; flex-wrap: wrap; }
.profile-avatar-container { position: relative; flex-shrink: 0; }
.profile-avatar-lg { width: 120px; height: 120px; border-radius: 50%; object-fit: cover; border: 4px solid var(--rose); }
.avatar-edit-btn {
  position: absolute; bottom: 4px; right: 4px; width: 32px; height: 32px;
  border-radius: 50%; background: var(--rose); color: white; border: 3px solid white;
  display: flex; align-items: center; justify-content: center; cursor: pointer;
  font-size: 13px; transition: var(--transition);
}
.avatar-edit-btn:hover { transform: scale(1.15); }
.profile-header-info { flex: 1; }
.profile-header-info h2 { font-family: 'Playfair Display', serif; font-size: 28px; margin-bottom: 4px; }
.profile-header-info .subtext { color: var(--text-soft); font-size: 15px; margin-bottom: 16px; }
.profile-completion { margin-top: 8px; }
.completion-label { font-size: 13px; color: var(--text-soft); margin-bottom: 6px; }
.completion-bar { height: 6px; background: rgba(255,78,106,0.1); border-radius: 50px; overflow: hidden; }
.completion-fill { height: 100%; background: var(--grad-main); border-radius: 50px; transition: width 0.6s ease; }
.section-card { padding: 28px; margin-bottom: 20px; }
.section-card h3 { font-size: 18px; font-weight: 700; margin-bottom: 20px; display: flex; align-items: center; gap: 8px; }
.interests-picker { display: flex; gap: 10px; flex-wrap: wrap; }
.photo-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
.photo-slot { aspect-ratio: 1; border-radius: var(--radius-sm); overflow: hidden; cursor: pointer; position: relative; background: rgba(255,78,106,0.05); border: 2px dashed var(--border); display: flex; align-items: center; justify-content: center; color: var(--text-soft); font-size: 24px; transition: var(--transition); }
.photo-slot img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
.photo-slot:hover { border-color: var(--rose); color: var(--rose); }
/* Settings panel */
.settings-sections { max-width: 700px; }
.settings-item { display: flex; align-items: center; justify-content: space-between; padding: 18px 0; border-bottom: 1px solid var(--border); gap: 16px; }
.settings-item:last-child { border-bottom: none; }
.settings-item-info h4 { font-weight: 600; font-size: 15px; margin-bottom: 3px; }
.settings-item-info p { font-size: 13px; color: var(--text-soft); }
.toggle { width: 46px; height: 26px; background: var(--border); border-radius: 50px; position: relative; cursor: pointer; transition: var(--transition); flex-shrink: 0; }
.toggle.on { background: var(--rose); }
.toggle::after { content: ''; position: absolute; width: 20px; height: 20px; background: white; border-radius: 50%; top: 3px; left: 3px; transition: var(--transition); box-shadow: 0 2px 4px rgba(0,0,0,0.2); }
.toggle.on::after { transform: translateX(20px); }
/* ===== MATCH NOTIFICATION ===== */
.match-popup {
  position: fixed; inset: 0; z-index: 1000; display: flex; align-items: center; justify-content: center;
  background: rgba(0,0,0,0.7); backdrop-filter: blur(8px); opacity: 0; pointer-events: none; transition: opacity 0.3s;
}
.match-popup.show { opacity: 1; pointer-events: all; }
.match-popup-inner {
  background: var(--grad-main); border-radius: var(--radius-xl); padding: 48px 40px; text-align: center;
  color: white; max-width: 380px; width: 90%; transform: scale(0.8); transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.match-popup.show .match-popup-inner { transform: scale(1); }
.match-avatars { display: flex; align-items: center; justify-content: center; gap: 0; margin-bottom: 28px; }
.match-avatar { width: 90px; height: 90px; border-radius: 50%; border: 4px solid white; object-fit: cover; }
.match-avatar:first-child { margin-right: -16px; z-index: 1; }
.match-avatar:last-child { margin-left: -16px; z-index: 0; }
.match-heart-big { font-size: 40px; z-index: 2; position: relative; animation: heartbeat 1s ease infinite; filter: drop-shadow(0 0 10px rgba(255,255,255,0.5)); }
.match-popup h2 { font-family: 'Playfair Display', serif; font-size: 36px; margin-bottom: 8px; }
.match-popup p { opacity: 0.85; margin-bottom: 28px; font-size: 16px; }
.match-popup-actions { display: flex; gap: 12px; justify-content: center; }
/* ===== NOTIFICATIONS ===== */
.notif-container { position: fixed; top: 80px; right: 24px; z-index: 500; display: flex; flex-direction: column; gap: 10px; }
.notif {
  background: white; border-radius: var(--radius-md); padding: 16px 20px; box-shadow: var(--shadow-lg);
  border-left: 4px solid var(--rose); max-width: 320px; display: flex; align-items: center; gap: 12px;
  animation: slideIn 0.4s cubic-bezier(0.34, 1.56, 0.64, 1); font-size: 14px;
}
@keyframes slideIn { from { transform: translateX(120%); opacity: 0; } to { transform: translateX(0); opacity: 1; } }
.notif-icon { font-size: 22px; flex-shrink: 0; }
.notif-text h5 { font-weight: 700; font-size: 14px; margin-bottom: 2px; }
.notif-text p { color: var(--text-soft); font-size: 13px; }
/* ===== RESPONSIVE ===== */
@media (max-width: 768px) {
  .sidebar { display: none; }
  .main-content { padding: 20px 16px; }
  .swipe-card-stack { width: 300px; height: 460px; }
  .chat-list { display: none; }
  .chat-list.mobile-show { display: block; width: 100%; }
  .auth-card { padding: 32px 24px; }
  .hero h1 { font-size: 42px; }
  .hero-stats { gap: 24px; }
  .float-card { display: none; }
  .hamburger { display: flex; }
  .nav-links > .nav-link:not(.nav-link-auth) { display: none; }
  .mobile-nav {
    position: fixed; top: 68px; left: 0; right: 0; bottom: 0; z-index: 99;
    background: rgba(255,248,245,0.97); backdrop-filter: blur(20px);
    display: flex; flex-direction: column; padding: 20px; gap: 8px;
    transform: translateX(-100%); transition: transform 0.3s ease;
  }
  .mobile-nav.open { transform: translateX(0); }
  .mobile-nav-item { padding: 16px; border-radius: var(--radius-sm); font-size: 17px; font-weight: 600; cursor: pointer; color: var(--text-dark); display: flex; align-items: center; gap: 12px; }
  .mobile-nav-item:hover { background: rgba(255,78,106,0.07); color: var(--rose); }
  .filter-bar { flex-direction: column; }
  .profile-header-card { flex-direction: column; align-items: center; text-align: center; }
}
/* ===== DARK MODE ===== */
body.dark {
  --cream: #12080F; --card-bg: rgba(30,14,24,0.9); --border: rgba(255,78,106,0.2);
  --text-dark: #F5E6ED; --text-mid: #C9A0B4; --text-soft: #9B7585;
  --grad-bg: linear-gradient(160deg, #12080F 0%, #1A0A1E 50%, #12080F 100%);
}
body.dark .navbar { background: rgba(18,8,15,0.92); }
body.dark input, body.dark textarea, body.dark select { background: rgba(255,255,255,0.05); color: var(--text-dark); }
body.dark .chat-main { background: #1A0A1E; }
body.dark .chat-messages { background: #12080F; }
body.dark .msg.received .msg-bubble { background: #1A0A1E; color: var(--text-dark); }
body.dark .chat-input-bar, body.dark .chat-main-header, body.dark .chat-list, body.dark .chat-list-header { background: #1A0A1E; }
body.dark .notif { background: #1A0A1E; }
body.dark .match-popup-inner { background: var(--grad-main); }
body.dark .sidebar { background: rgba(18,8,15,0.8); }
body.dark .grid-card-body, body.dark .match-card { background: #1A0A1E; }
body.dark .social-btn { background: rgba(255,255,255,0.05); color: var(--text-dark); }
</style>
</head>
<body>

<!-- Background shapes -->
<div class="bg-shapes">
  <div class="shape"></div>
  <div class="shape"></div>
  <div class="shape"></div>
</div>

<!-- Notifications container -->
<div class="notif-container" id="notifContainer"></div>

<!-- Match popup -->
<div class="match-popup" id="matchPopup">
  <div class="match-popup-inner">
    <div class="match-avatars">
      <img id="matchYourAvatar" src="" alt="You" class="match-avatar">
      <span class="match-heart-big">💖</span>
      <img id="matchTheirAvatar" src="" alt="Match" class="match-avatar">
    </div>
    <h2>It's a Match!</h2>
    <p id="matchName">You and Sofia both liked each other 💕</p>
    <div class="match-popup-actions">
      <button class="btn btn-white" onclick="closeMatch(); navigateTo('chat')">Send Message</button>
      <button class="btn btn-outline" style="border-color:white;color:white" onclick="closeMatch()">Keep Swiping</button>
    </div>
  </div>
</div>

<!-- Mobile nav overlay -->
<div class="mobile-nav" id="mobileNav">
  <div class="mobile-nav-item" onclick="goToPage('home'); toggleMobileNav()">🏠 Home</div>
  <div class="mobile-nav-item" onclick="goToPage('dashboard'); toggleMobileNav()">✨ Discover</div>
  <div class="mobile-nav-item" onclick="goToPage('auth'); toggleMobileNav()">👤 Sign In</div>
</div>

<!-- NAVBAR -->
<nav class="navbar" id="navbar">
  <div class="nav-logo" onclick="goToPage('home')">
    <span class="heart-icon">💗</span> HeartLink
  </div>
  <div class="nav-links" id="navLinks">
    <!-- Auth nav (shown when logged out) -->
    <div id="navAuthLinks" class="nav-link-auth" style="display:flex;gap:8px;align-items:center">
      <button class="btn btn-ghost btn-sm" onclick="goToPage('auth', 'login')">Sign In</button>
      <button class="btn btn-primary btn-sm" onclick="goToPage('auth', 'signup')">Join Free</button>
    </div>
    <!-- App nav (shown when logged in) -->
    <div id="navAppLinks" style="display:none;gap:4px;align-items:center;display:flex">
      <div class="nav-link active" id="navDiscover" onclick="navigateTo('discover')">✨ Discover</div>
      <div class="nav-link" id="navMatches" onclick="navigateTo('matches')">
        💞 Matches <span class="notif-badge" id="matchesBadge">3</span>
      </div>
      <div class="nav-link" id="navChat" onclick="navigateTo('chat')">
        💬 Chat <span class="notif-badge" id="chatBadge">2</span>
      </div>
      <div class="nav-link" id="navProfile" onclick="navigateTo('profile')">👤 Profile</div>
      <img class="nav-avatar" id="navAvatar" src="" alt="You" onclick="navigateTo('profile')">
    </div>
    <div class="hamburger" onclick="toggleMobileNav()">
      <span></span><span></span><span></span>
    </div>
  </div>
</nav>

<!-- ===== HOME PAGE ===== -->
<div id="page-home" class="page active">
  <section class="hero">
    <div class="floating-cards">
      <div class="float-card"><img src="https://i.pravatar.cc/100?img=5" alt=""><div class="fc-name">Sofia, 24</div><div class="fc-match">98% Match</div></div>
      <div class="float-card"><img src="https://i.pravatar.cc/100?img=8" alt=""><div class="fc-name">Marco, 28</div><div class="fc-match">95% Match</div></div>
      <div class="float-card"><img src="https://i.pravatar.cc/100?img=16" alt=""><div class="fc-name">Aria, 26</div><div class="fc-match">92% Match</div></div>
      <div class="float-card"><img src="https://i.pravatar.cc/100?img=12" alt=""><div class="fc-name">Leo, 31</div><div class="fc-match">89% Match</div></div>
    </div>
    <div class="hero-content">
      <div class="hero-badge">💗 Over 2 million happy couples</div>
      <h1>Find Your <em>Perfect</em> Match</h1>
      <p>HeartLink connects you with real people who share your passions, values, and spark. Your love story begins here.</p>
      <div class="hero-actions">
        <button class="btn btn-primary btn-lg" onclick="goToPage('auth', 'signup')">✨ Start for Free</button>
        <button class="btn btn-outline btn-lg" onclick="goToPage('auth', 'login')">Sign In</button>
      </div>
      <div class="hero-stats">
        <div class="stat"><div class="stat-num">2M+</div><div class="stat-label">Members</div></div>
        <div class="stat"><div class="stat-num">180K+</div><div class="stat-label">Matches Made</div></div>
        <div class="stat"><div class="stat-num">95%</div><div class="stat-label">Satisfaction</div></div>
      </div>
    </div>
  </section>

  <section class="features">
    <div class="section-title">
      <h2>Why HeartLink Works</h2>
      <p>Thoughtful features built around real connections</p>
    </div>
    <div class="features-grid">
      <div class="feature-card">
        <div class="feature-icon">🧠</div>
        <h3>Smart Matching</h3>
        <p>Our algorithm learns your preferences and surfaced genuinely compatible people — not just pretty faces.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">🔒</div>
        <h3>Private & Secure</h3>
        <p>Your data is never sold. Control who sees your profile with granular privacy settings.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">💬</div>
        <h3>Real Conversations</h3>
        <p>Once matched, dive into rich chat with ice-breaker prompts and voice messages.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">📍</div>
        <h3>Nearby Matches</h3>
        <p>Discover people in your city or expand your search anywhere in the world.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">✅</div>
        <h3>Verified Profiles</h3>
        <p>Photo verification keeps the community authentic and trust-worthy.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">⚡</div>
        <h3>Premium Boosts</h3>
        <p>Supercharge your visibility and see who liked you with HeartLink Premium.</p>
      </div>
    </div>
  </section>

  <section class="profiles-section">
    <div class="section-title"><h2>Meet Some Members</h2><p>Real people waiting to connect</p></div>
    <div class="profiles-scroll">
      <div class="profile-preview-card" onclick="goToPage('auth','signup')"><img src="https://i.pravatar.cc/300?img=5" alt="Sofia"><div class="profile-preview-overlay"><h4>Sofia, 24</h4><p>📍 New York · Artist</p></div></div>
      <div class="profile-preview-card" onclick="goToPage('auth','signup')"><img src="https://i.pravatar.cc/300?img=8" alt="Marco"><div class="profile-preview-overlay"><h4>Marco, 28</h4><p>📍 Chicago · Chef</p></div></div>
      <div class="profile-preview-card" onclick="goToPage('auth','signup')"><img src="https://i.pravatar.cc/300?img=16" alt="Aria"><div class="profile-preview-overlay"><h4>Aria, 26</h4><p>📍 LA · Musician</p></div></div>
      <div class="profile-preview-card" onclick="goToPage('auth','signup')"><img src="https://i.pravatar.cc/300?img=12" alt="Leo"><div class="profile-preview-overlay"><h4>Leo, 31</h4><p>📍 Boston · Dev</p></div></div>
      <div class="profile-preview-card" onclick="goToPage('auth','signup')"><img src="https://i.pravatar.cc/300?img=25" alt="Maya"><div class="profile-preview-overlay"><h4>Maya, 27</h4><p>📍 Austin · Writer</p></div></div>
      <div class="profile-preview-card" onclick="goToPage('auth','signup')"><img src="https://i.pravatar.cc/300?img=33" alt="Jake"><div class="profile-preview-overlay"><h4>Jake, 29</h4><p>📍 Miami · Trainer</p></div></div>
    </div>
  </section>

  <div style="padding:0 24px 80px">
    <div class="cta-section">
      <h2>Ready to Find Love?</h2>
      <p>Join millions who found their person on HeartLink</p>
      <button class="btn btn-white btn-lg" onclick="goToPage('auth','signup')">💖 Create Free Profile</button>
    </div>
  </div>
  <footer>© 2025 HeartLink · Made with 💗 · Privacy · Terms · Help</footer>
</div>

<!-- ===== AUTH PAGE ===== -->
<div id="page-auth" class="page">
  <div class="auth-container">
    <div class="card auth-card">
      <div class="auth-header">
        <div style="font-size:40px;margin-bottom:8px">💗</div>
        <h2>Welcome to HeartLink</h2>
        <p>Your next chapter starts here</p>
      </div>
      <div class="auth-tabs">
        <div class="auth-tab active" id="tabLogin" onclick="switchAuthTab('login')">Sign In</div>
        <div class="auth-tab" id="tabSignup" onclick="switchAuthTab('signup')">Join Free</div>
      </div>

      <!-- LOGIN FORM -->
      <div class="auth-form active" id="formLogin">
        <div class="social-btn" onclick="demoLogin()">
          <span>🌐</span> Continue with Google
        </div>
        <div class="social-btn" onclick="demoLogin()">
          <span>🍎</span> Continue with Apple
        </div>
        <div class="auth-divider">or use email</div>
        <div class="form-group">
          <label>Email Address</label>
          <input type="email" id="loginEmail" placeholder="you@example.com" autocomplete="email">
          <div class="error-msg" id="loginEmailErr">Please enter a valid email</div>
        </div>
        <div class="form-group">
          <label>Password</label>
          <div class="pw-wrapper">
            <input type="password" id="loginPassword" placeholder="Your password" autocomplete="current-password">
            <span class="pw-toggle" onclick="togglePw('loginPassword')">👁</span>
          </div>
          <div class="error-msg" id="loginPwErr">Password is required</div>
        </div>
        <div style="text-align:right;margin-bottom:20px"><a style="color:var(--rose);font-size:13px;cursor:pointer;font-weight:600">Forgot password?</a></div>
        <button class="btn btn-primary" style="width:100%;padding:16px" onclick="handleLogin()">Sign In ✨</button>
        <div class="auth-switch">Don't have an account? <a onclick="switchAuthTab('signup')">Join Free</a></div>
        <div style="margin-top:16px;text-align:center;font-size:13px;color:var(--text-soft)">
          <strong>Demo:</strong> any email + any password (6+ chars)
        </div>
      </div>

      <!-- SIGNUP FORM -->
      <div class="auth-form" id="formSignup">
        <div class="form-group">
          <label>Full Name</label>
          <input type="text" id="signupName" placeholder="Your name">
          <div class="error-msg" id="signupNameErr">Name is required</div>
        </div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px">
          <div class="form-group">
            <label>Age</label>
            <input type="number" id="signupAge" placeholder="Age" min="18" max="100">
            <div class="error-msg" id="signupAgeErr">Must be 18+</div>
          </div>
          <div class="form-group">
            <label>Gender</label>
            <select id="signupGender">
              <option value="">Select...</option>
              <option>Woman</option><option>Man</option><option>Non-binary</option><option>Other</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label>Email</label>
          <input type="email" id="signupEmail" placeholder="you@example.com">
          <div class="error-msg" id="signupEmailErr">Enter a valid email</div>
        </div>
        <div class="form-group">
          <label>Password</label>
          <div class="pw-wrapper">
            <input type="password" id="signupPassword" placeholder="At least 6 characters">
            <span class="pw-toggle" onclick="togglePw('signupPassword')">👁</span>
          </div>
          <div class="error-msg" id="signupPwErr">Password must be 6+ characters</div>
        </div>
        <button class="btn btn-primary" style="width:100%;padding:16px" onclick="handleSignup()">Create My Profile 💖</button>
        <div class="auth-switch">Already a member? <a onclick="switchAuthTab('login')">Sign In</a></div>
        <p style="font-size:12px;color:var(--text-soft);text-align:center;margin-top:12px">By joining, you agree to our Terms & Privacy Policy</p>
      </div>
    </div>
  </div>
</div>

<!-- ===== DASHBOARD PAGE ===== -->
<div id="page-dashboard" class="page">
  <div class="app-layout">
    <!-- Sidebar -->
    <aside class="sidebar">
      <div class="sidebar-user" onclick="navigateTo('profile')">
        <img class="sidebar-avatar" id="sidebarAvatar" src="" alt="You">
        <div class="sidebar-user-info">
          <h4 id="sidebarName">Alex</h4>
          <div class="sidebar-online">Online now</div>
        </div>
      </div>
      <div class="sidebar-nav">
        <div class="sidebar-item active" id="sidebarDiscover" onclick="navigateTo('discover')"><span class="icon">✨</span> Discover</div>
        <div class="sidebar-item" id="sidebarMatches" onclick="navigateTo('matches')"><span class="icon">💞</span> Matches <span class="sidebar-badge" id="matchCountBadge">3</span></div>
        <div class="sidebar-item" id="sidebarChat" onclick="navigateTo('chat')"><span class="icon">💬</span> Messages <span class="sidebar-badge">2</span></div>
        <div class="sidebar-item" id="sidebarProfile" onclick="navigateTo('profile')"><span class="icon">👤</span> Profile</div>
        <div class="sidebar-item" id="sidebarSettings" onclick="navigateTo('settings')"><span class="icon">⚙️</span> Settings</div>
        <div style="border-top:1px solid var(--border);margin:12px 0"></div>
        <div class="sidebar-item" style="background:rgba(255,78,106,0.06);border:1px solid rgba(255,78,106,0.15)"><span class="icon">⚡</span> Premium <span style="font-size:10px;background:var(--grad-main);color:white;padding:2px 8px;border-radius:50px;margin-left:auto">PRO</span></div>
        <div class="sidebar-item" onclick="handleLogout()"><span class="icon">🚪</span> Log Out</div>
      </div>
    </aside>

    <!-- Main area -->
    <main class="main-content">

      <!-- DISCOVER PANEL -->
      <div class="dash-panel active" id="panelDiscover">
        <div class="discover-header">
          <h2>Discover People</h2>
          <div style="display:flex;gap:10px;align-items:center">
            <div class="view-toggle">
              <div class="view-btn active" id="btnSwipe" onclick="setView('swipe')">❤️ Swipe</div>
              <div class="view-btn" id="btnGrid" onclick="setView('grid')">🔲 Grid</div>
            </div>
          </div>
        </div>

        <!-- Filters -->
        <div class="filter-bar card">
          <div class="filter-group">
            <label>Looking for</label>
            <select id="filterGender"><option>Everyone</option><option>Women</option><option>Men</option><option>Non-binary</option></select>
          </div>
          <div class="filter-group">
            <label>Age range</label>
            <input type="range" id="filterAge" min="18" max="60" value="40" oninput="document.getElementById('filterAgeVal').textContent='18–'+this.value">
            <div class="range-val">18–<span id="filterAgeVal">40</span></div>
          </div>
          <div class="filter-group">
            <label>Location</label>
            <select id="filterLocation"><option>Nearby</option><option>My City</option><option>Anywhere</option></select>
          </div>
          <div class="filter-group">
            <label>Interests</label>
            <select id="filterInterest"><option>Any</option><option>Art</option><option>Music</option><option>Sports</option><option>Travel</option><option>Food</option></select>
          </div>
          <button class="btn btn-primary btn-sm" onclick="showNotif('🔍','Filters Applied','Showing updated results')">Apply</button>
        </div>

        <!-- Swipe view -->
        <div id="swipeView" class="swipe-mode">
          <div class="swipe-card-stack" id="swipeStack">
            <!-- Cards rendered by JS -->
          </div>
          <div class="swipe-actions">
            <button class="swipe-btn pass" onclick="swipeCard('left')" title="Pass">✕</button>
            <button class="swipe-btn like" onclick="swipeCard('right')" title="Like">♥</button>
            <button class="swipe-btn super" onclick="swipeCard('super')" title="Super Like">★</button>
          </div>
          <p style="font-size:13px;color:var(--text-soft);text-align:center">Swipe right to like · left to pass · ★ to super like</p>
        </div>

        <!-- Grid view -->
        <div id="gridView" class="grid-mode" style="display:none">
          <!-- Grid cards rendered by JS -->
        </div>
      </div>

      <!-- MATCHES PANEL -->
      <div class="dash-panel" id="panelMatches">
        <h2 style="font-family:'Playfair Display',serif;font-size:28px;margin-bottom:8px">Your Matches 💞</h2>
        <p style="color:var(--text-soft);margin-bottom:24px">People who liked you back — say hello!</p>
        <div class="matches-grid" id="matchesGrid"><!-- rendered by JS --></div>
      </div>

      <!-- CHAT PANEL -->
      <div class="dash-panel" id="panelChat">
        <div class="chat-layout" id="chatLayout">
          <div class="chat-list" id="chatList">
            <div class="chat-list-header">Messages 💬</div>
            <!-- rendered by JS -->
          </div>
          <div class="chat-main" id="chatMain">
            <div class="chat-empty">
              <div class="big-icon">💬</div>
              <p>Select a conversation</p>
            </div>
          </div>
        </div>
      </div>

      <!-- PROFILE PANEL -->
      <div class="dash-panel" id="panelProfile">
        <div class="profile-layout">
          <div class="card profile-header-card">
            <div class="profile-avatar-container">
              <img class="profile-avatar-lg" id="profileAvatar" src="" alt="Profile">
              <div class="avatar-edit-btn" onclick="document.getElementById('avatarUpload').click()">✏️</div>
              <input type="file" id="avatarUpload" accept="image/*" style="display:none" onchange="handleAvatarUpload(event)">
            </div>
            <div class="profile-header-info">
              <h2 id="profileNameDisplay">Alex Johnson</h2>
              <div class="subtext" id="profileSubtext">25 · New York · Looking for connection</div>
              <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:8px" id="profileTagsDisplay"></div>
              <div class="profile-completion">
                <div class="completion-label">Profile completion: <strong id="completionPct">70%</strong></div>
                <div class="completion-bar"><div class="completion-fill" id="completionFill" style="width:70%"></div></div>
              </div>
            </div>
          </div>

          <div class="card section-card">
            <h3>✍️ About Me</h3>
            <div class="form-group">
              <label>Display Name</label>
              <input type="text" id="editName" placeholder="Your name" oninput="updateProfilePreview()">
            </div>
            <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:16px">
              <div class="form-group"><label>Age</label><input type="number" id="editAge" placeholder="Age" oninput="updateProfilePreview()"></div>
              <div class="form-group"><label>Gender</label><select id="editGender" onchange="updateProfilePreview()"><option>Woman</option><option>Man</option><option>Non-binary</option></select></div>
              <div class="form-group"><label>Location</label><input type="text" id="editLocation" placeholder="City" oninput="updateProfilePreview()"></div>
            </div>
            <div class="form-group">
              <label>Bio</label>
              <textarea id="editBio" rows="4" placeholder="Tell people about yourself..." oninput="updateProfilePreview()"></textarea>
            </div>
          </div>

          <div class="card section-card">
            <h3>🎨 Interests</h3>
            <div class="interests-picker" id="interestsPicker">
              <!-- rendered by JS -->
            </div>
          </div>

          <div class="card section-card">
            <h3>📸 Photos</h3>
            <div class="photo-grid" id="photoGrid">
              <!-- rendered by JS -->
            </div>
          </div>

          <div style="display:flex;gap:12px;flex-wrap:wrap">
            <button class="btn btn-primary" onclick="saveProfile()">Save Changes ✨</button>
            <button class="btn btn-ghost" onclick="navigateTo('settings')">⚙️ Settings</button>
          </div>
        </div>
      </div>

      <!-- SETTINGS PANEL -->
      <div class="dash-panel" id="panelSettings">
        <div class="settings-sections">
          <h2 style="font-family:'Playfair Display',serif;font-size:28px;margin-bottom:24px">Settings ⚙️</h2>

          <div class="card section-card">
            <h3>🔔 Notifications</h3>
            <div class="settings-item">
              <div class="settings-item-info"><h4>New Matches</h4><p>Get notified when someone likes you back</p></div>
              <div class="toggle on" onclick="this.classList.toggle('on')"></div>
            </div>
            <div class="settings-item">
              <div class="settings-item-info"><h4>New Messages</h4><p>Alert when a match messages you</p></div>
              <div class="toggle on" onclick="this.classList.toggle('on')"></div>
            </div>
            <div class="settings-item">
              <div class="settings-item-info"><h4>Profile Views</h4><p>Know who's been checking you out</p></div>
              <div class="toggle" onclick="this.classList.toggle('on')"></div>
            </div>
          </div>

          <div class="card section-card">
            <h3>🔍 Discovery</h3>
            <div class="settings-item">
              <div class="settings-item-info"><h4>Show Me in Discovery</h4><p>Others can find your profile</p></div>
              <div class="toggle on" onclick="this.classList.toggle('on')"></div>
            </div>
            <div class="settings-item">
              <div class="settings-item-info"><h4>Distance</h4><p>Maximum distance to show matches</p></div>
              <select style="width:120px"><option>25 mi</option><option>50 mi</option><option>100 mi</option><option>Anywhere</option></select>
            </div>
          </div>

          <div class="card section-card">
            <h3>🎨 Appearance</h3>
            <div class="settings-item">
              <div class="settings-item-info"><h4>Dark Mode</h4><p>Switch to a darker interface</p></div>
              <div class="toggle" id="darkToggle" onclick="toggleDark()"></div>
            </div>
          </div>

          <div class="card section-card">
            <h3>⚡ HeartLink Premium</h3>
            <div style="background:var(--grad-soft);border-radius:var(--radius-sm);padding:20px;margin-bottom:16px">
              <div style="font-size:24px;margin-bottom:8px">👑</div>
              <h4 style="font-weight:700;margin-bottom:8px">Unlock Premium Features</h4>
              <ul style="color:var(--text-soft);font-size:14px;list-style:none;display:flex;flex-direction:column;gap:6px">
                <li>✓ See who liked you</li><li>✓ Unlimited likes</li><li>✓ 5 Super Likes/day</li><li>✓ Profile Boost</li>
              </ul>
            </div>
            <button class="btn btn-primary" onclick="showNotif('⚡','Premium','Coming soon — stay tuned!')">Upgrade to Premium ⚡</button>
          </div>

          <div class="card section-card">
            <h3>🔐 Account</h3>
            <div class="settings-item">
              <div class="settings-item-info"><h4>Change Password</h4><p>Update your login credentials</p></div>
              <button class="btn btn-ghost btn-sm">Change</button>
            </div>
            <div class="settings-item">
              <div class="settings-item-info"><h4>Log Out</h4><p>Sign out of your account</p></div>
              <button class="btn btn-outline btn-sm" onclick="handleLogout()">Log Out</button>
            </div>
            <div class="settings-item">
              <div class="settings-item-info"><h4 style="color:var(--rose)">Delete Account</h4><p>Permanently remove your profile</p></div>
              <button class="btn btn-sm" style="background:rgba(255,78,106,0.1);color:var(--rose)">Delete</button>
            </div>
          </div>
        </div>
      </div>

    </main>
  </div>
</div>

<script>
// ===== STATE =====
let appState = {
  isLoggedIn: false,
  currentUser: null,
  currentPanel: 'discover',
  swipeIndex: 0,
  viewMode: 'swipe',
  likedProfiles: [],
  matches: [],
  selectedChat: null,
  interests: [],
  darkMode: false,
  messages: {},
};

// ===== DEMO DATA =====
const demoProfiles = [
  { id:1, name:'Sofia', age:24, gender:'Woman', location:'New York', bio:'Artist by day, wine by night 🍷 Let's go to museums and get lost.', img:'https://i.pravatar.cc/400?img=5', interests:['Art','Travel','Wine'], distance:'2 miles away' },
  { id:2, name:'Marco', age:28, gender:'Man', location:'Chicago', bio:'Chef who loves feeding people and exploring new cultures 🍳', img:'https://i.pravatar.cc/400?img=8', interests:['Cooking','Travel','Music'], distance:'5 miles away' },
  { id:3, name:'Aria', age:26, gender:'Woman', location:'Los Angeles', bio:'Musician. I write songs about interesting people I meet 🎸', img:'https://i.pravatar.cc/400?img=16', interests:['Music','Hiking','Photography'], distance:'8 miles away' },
  { id:4, name:'Leo', age:31, gender:'Man', location:'Boston', bio:'Software dev who also makes sourdough bread. Balance 🍞', img:'https://i.pravatar.cc/400?img=12', interests:['Tech','Cooking','Books'], distance:'3 miles away' },
  { id:5, name:'Maya', age:27, gender:'Woman', location:'Austin', bio:'Writer, coffee addict, and lover of long conversations ✍️', img:'https://i.pravatar.cc/400?img=25', interests:['Writing','Coffee','Books'], distance:'12 miles away' },
  { id:6, name:'Jake', age:29, gender:'Man', location:'Miami', bio:'Personal trainer turned yoga enthusiast. Beach every morning 🌊', img:'https://i.pravatar.cc/400?img=33', interests:['Fitness','Yoga','Beach'], distance:'6 miles away' },
  { id:7, name:'Priya', age:25, gender:'Woman', location:'Seattle', bio:'UX designer who sketches on napkins and loves hiking trails 🏔️', img:'https://i.pravatar.cc/400?img=44', interests:['Design','Hiking','Art'], distance:'9 miles away' },
  { id:8, name:'Chris', age:32, gender:'Man', location:'Denver', bio:'Mountain climber, amateur photographer, dog dad 🐕', img:'https://i.pravatar.cc/400?img=53', interests:['Hiking','Photography','Dogs'], distance:'15 miles away' },
];

const demoMatches = [
  { id:101, name:'Sofia', age:24, location:'New York', img:'https://i.pravatar.cc/200?img=5', lastMsg:'Hey! I loved your profile 😊', time:'2m', unread:2 },
  { id:102, name:'Aria', age:26, location:'Los Angeles', img:'https://i.pravatar.cc/200?img=16', lastMsg:'Are you free this weekend?', time:'1h', unread:1 },
  { id:103, name:'Maya', age:27, location:'Austin', img:'https://i.pravatar.cc/200?img=25', lastMsg:'That book you recommended is amazing!', time:'3h', unread:0 },
];

const demoConvos = {
  101: [
    { sent:false, text:'Hey! I loved your profile 😊', time:'2:10 PM' },
    { sent:true, text:'Thanks Sofia! Yours too, your paintings are incredible!', time:'2:12 PM' },
    { sent:false, text:'Aww thank you 🥰 I just finished a new piece actually', time:'2:13 PM' },
    { sent:true, text:'Would love to see it sometime! Are you in NY often?', time:'2:15 PM' },
    { sent:false, text:'Yes! Maybe we could grab coffee and I can show you around my gallery?', time:'2:16 PM' },
  ],
  102: [
    { sent:false, text:'Are you free this weekend?', time:'Yesterday' },
    { sent:true, text:'Maybe Saturday! What do you have in mind?', time:'Yesterday' },
  ],
  103: [
    { sent:true, text:'Have you read The Midnight Library? I think you\'d love it', time:'3h ago' },
    { sent:false, text:'That book you recommended is amazing!', time:'2h ago' },
  ],
};

const interestOptions = ['Art','Music','Travel','Food','Hiking','Books','Fitness','Photography','Cooking','Tech','Coffee','Movies','Gaming','Yoga','Dogs','Wine','Dancing','Poetry'];

const avatarColors = ['#FF4E6A','#8B2FC9','#FFB347','#22c55e','#3b82f6'];

// ===== PAGE ROUTING =====
function goToPage(page, tab) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('page-' + (page === 'dashboard' ? 'dashboard' : page === 'home' ? 'home' : 'auth')).classList.add('active');
  if (page === 'auth' && tab) switchAuthTab(tab);
  window.scrollTo(0, 0);
}

function navigateTo(panel) {
  // Update active nav
  ['discover','matches','chat','profile','settings'].forEach(p => {
    const el = document.getElementById('sidebar'+p.charAt(0).toUpperCase()+p.slice(1));
    if (el) el.classList.toggle('active', p === panel);
    const navEl = document.getElementById('nav'+p.charAt(0).toUpperCase()+p.slice(1));
    if (navEl) navEl.classList.toggle('active', p === panel);
  });
  // Show correct panel
  document.querySelectorAll('.dash-panel').forEach(p => p.classList.remove('active'));
  const panelEl = document.getElementById('panel'+panel.charAt(0).toUpperCase()+panel.slice(1));
  if (panelEl) panelEl.classList.add('active');
  appState.currentPanel = panel;
  goToPage('dashboard');
}

// ===== AUTH =====
function switchAuthTab(tab) {
  ['login','signup'].forEach(t => {
    document.getElementById('tab'+t.charAt(0).toUpperCase()+t.slice(1)).classList.toggle('active', t===tab);
    document.getElementById('form'+t.charAt(0).toUpperCase()+t.slice(1)).classList.toggle('active', t===tab);
  });
}

function validateEmail(e) { return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(e); }

function showErr(id, show) {
  document.getElementById(id).classList.toggle('show', show);
}

function handleLogin() {
  const email = document.getElementById('loginEmail').value.trim();
  const pw = document.getElementById('loginPassword').value;
  let ok = true;
  if (!validateEmail(email)) { showErr('loginEmailErr', true); ok = false; } else showErr('loginEmailErr', false);
  if (!pw) { showErr('loginPwErr', true); ok = false; } else showErr('loginPwErr', false);
  if (!ok) return;
  loginUser(email.split('@')[0]);
}

function handleSignup() {
  const name = document.getElementById('signupName').value.trim();
  const age = parseInt(document.getElementById('signupAge').value);
  const email = document.getElementById('signupEmail').value.trim();
  const pw = document.getElementById('signupPassword').value;
  let ok = true;
  if (!name) { showErr('signupNameErr', true); ok = false; } else showErr('signupNameErr', false);
  if (!age || age < 18) { showErr('signupAgeErr', true); ok = false; } else showErr('signupAgeErr', false);
  if (!validateEmail(email)) { showErr('signupEmailErr', true); ok = false; } else showErr('signupEmailErr', false);
  if (pw.length < 6) { showErr('signupPwErr', true); ok = false; } else showErr('signupPwErr', false);
  if (!ok) return;
  appState.currentUser = { name, age, email, gender: document.getElementById('signupGender').value || 'Prefer not to say', location: 'New York', bio: '' };
  populateProfileForm();
  loginUser(name);
}

function demoLogin() { loginUser('Alex'); }

function loginUser(name) {
  if (!appState.currentUser) {
    appState.currentUser = { name, age: 25, email: name+'@heartlink.app', gender: 'Person', location: 'New York', bio: 'Adventurer, coffee lover, and optimist ☀️', interests: ['Travel','Coffee','Art'] };
  }
  appState.isLoggedIn = true;
  appState.matches = [...demoMatches];
  // Set avatars
  const avatarUrl = 'https://i.pravatar.cc/150?img=3';
  ['navAvatar','sidebarAvatar','profileAvatar'].forEach(id => {
    const el = document.getElementById(id);
    if (el) el.src = avatarUrl;
  });
  document.getElementById('sidebarName').textContent = appState.currentUser.name;
  document.getElementById('navAuthLinks').style.display = 'none';
  document.getElementById('navAppLinks').style.display = 'flex';
  populateProfileForm();
  renderSwipeCards();
  renderGridCards();
  renderMatches();
  renderChatList();
  renderInterestsPicker();
  renderPhotoGrid();
  updateProfilePreview();
  navigateTo('discover');
  showNotif('💖', 'Welcome back!', 'Ready to find your match?');
  // Schedule a demo notification
  setTimeout(() => showNotif('💞', 'New Match!', 'Sofia liked you back!'), 4000);
}

function handleLogout() {
  appState.isLoggedIn = false;
  appState.currentUser = null;
  document.getElementById('navAuthLinks').style.display = 'flex';
  document.getElementById('navAppLinks').style.display = 'none';
  goToPage('home');
  showNotif('👋', 'Logged Out', 'Come back soon!');
}

// ===== SWIPE SYSTEM =====
let swipeProfiles = [...demoProfiles];

function renderSwipeCards() {
  const stack = document.getElementById('swipeStack');
  stack.innerHTML = '';
  const visible = swipeProfiles.slice(appState.swipeIndex, appState.swipeIndex + 2);
  visible.reverse().forEach((p, i) => {
    const card = document.createElement('div');
    card.className = 'swipe-card ' + (i === visible.length - 1 ? 'front' : 'behind');
    card.id = 'swipeCard' + p.id;
    card.innerHTML = `
      <div class="like-overlay" id="likeOverlay${p.id}">LIKE</div>
      <div class="pass-overlay" id="passOverlay${p.id}">NOPE</div>
      <img src="${p.img}" alt="${p.name}">
      <div class="swipe-card-info">
        <h3>${p.name} <span class="age">${p.age}</span></h3>
        <div class="location">📍 ${p.distance}</div>
        <div class="bio">${p.bio}</div>
        <div class="swipe-card-tags">${p.interests.map(t=>`<span class="swipe-card-tag">${t}</span>`).join('')}</div>
      </div>`;
    // Drag to swipe
    let startX, dragging = false;
    card.addEventListener('mousedown', e => { startX = e.clientX; dragging = true; });
    document.addEventListener('mousemove', e => {
      if (!dragging || !card.classList.contains('front')) return;
      const dx = e.clientX - startX;
      card.style.transform = `translateX(${dx}px) rotate(${dx * 0.05}deg)`;
      document.getElementById('likeOverlay'+p.id).style.opacity = Math.max(0, dx / 80);
      document.getElementById('passOverlay'+p.id).style.opacity = Math.max(0, -dx / 80);
    });
    document.addEventListener('mouseup', e => {
      if (!dragging || !card.classList.contains('front')) { dragging = false; return; }
      dragging = false;
      const dx = e.clientX - startX;
      card.style.transform = '';
      if (dx > 80) swipeCard('right');
      else if (dx < -80) swipeCard('left');
      else { document.getElementById('likeOverlay'+p.id).style.opacity=0; document.getElementById('passOverlay'+p.id).style.opacity=0; }
    });
    // Touch
    card.addEventListener('touchstart', e => { startX = e.touches[0].clientX; });
    card.addEventListener('touchmove', e => {
      if (!card.classList.contains('front')) return;
      const dx = e.touches[0].clientX - startX;
      card.style.transform = `translateX(${dx}px) rotate(${dx*0.05}deg)`;
      document.getElementById('likeOverlay'+p.id).style.opacity = Math.max(0, dx/80);
      document.getElementById('passOverlay'+p.id).style.opacity = Math.max(0, -dx/80);
    });
    card.addEventListener('touchend', e => {
      const dx = e.changedTouches[0].clientX - startX;
      card.style.transform='';
      if (dx>80) swipeCard('right'); else if(dx<-80) swipeCard('left');
    });
    stack.appendChild(card);
  });
}

function swipeCard(dir) {
  if (appState.swipeIndex >= swipeProfiles.length) return;
  const profile = swipeProfiles[appState.swipeIndex];
  const card = document.querySelector('.swipe-card.front');
  if (!card) return;
  if (dir === 'right' || dir === 'super') {
    card.classList.add('animate-right');
    const isMatch = Math.random() > 0.4;
    if (isMatch) {
      setTimeout(() => showMatchPopup(profile), 500);
    } else {
      showNotif('❤️', 'Liked!', `You liked ${profile.name}`);
    }
  } else {
    card.classList.add('animate-left');
  }
  appState.swipeIndex++;
  setTimeout(() => {
    if (appState.swipeIndex < swipeProfiles.length) renderSwipeCards();
    else {
      document.getElementById('swipeStack').innerHTML = `<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;height:100%;gap:16px;color:var(--text-soft)"><div style="font-size:60px">🌸</div><p style="font-size:18px;font-weight:600">You've seen everyone!</p><button class="btn btn-primary btn-sm" onclick="appState.swipeIndex=0;renderSwipeCards()">Start Over</button></div>`;
    }
  }, 400);
}

function showMatchPopup(profile) {
  document.getElementById('matchYourAvatar').src = 'https://i.pravatar.cc/100?img=3';
  document.getElementById('matchTheirAvatar').src = profile.img;
  document.getElementById('matchName').textContent = `You and ${profile.name} both liked each other 💕`;
  document.getElementById('matchPopup').classList.add('show');
  // Add to matches
  if (!appState.matches.find(m => m.name === profile.name)) {
    appState.matches.unshift({ id: Date.now(), name: profile.name, age: profile.age, location: profile.location, img: profile.img, lastMsg: 'New match! Say hello 👋', time: 'just now', unread: 0 });
    document.getElementById('matchCountBadge').textContent = appState.matches.length;
    renderMatches(); renderChatList();
  }
}
function closeMatch() { document.getElementById('matchPopup').classList.remove('show'); }

// Grid view
function renderGridCards() {
  const grid = document.getElementById('gridView');
  grid.innerHTML = demoProfiles.map(p => `
    <div class="grid-card">
      <img src="${p.img}" alt="${p.name}">
      <div class="grid-card-body">
        <h4>${p.name}, ${p.age}</h4>
        <p>📍 ${p.distance}</p>
        <div class="grid-card-actions">
          <button class="btn btn-primary btn-sm" onclick="swipeCard('right');showNotif('❤️','Liked!','You liked ${p.name}')">♥ Like</button>
          <button class="btn btn-ghost btn-sm" onclick="showNotif('👤','Profile','Viewing ${p.name}')">View</button>
        </div>
      </div>
    </div>`).join('');
}

function setView(mode) {
  appState.viewMode = mode;
  document.getElementById('swipeView').style.display = mode === 'swipe' ? 'flex' : 'none';
  document.getElementById('gridView').style.display = mode === 'grid' ? 'grid' : 'none';
  document.getElementById('btnSwipe').classList.toggle('active', mode==='swipe');
  document.getElementById('btnGrid').classList.toggle('active', mode==='grid');
}

// ===== MATCHES =====
function renderMatches() {
  const grid = document.getElementById('matchesGrid');
  grid.innerHTML = appState.matches.map(m => `
    <div class="match-card" onclick="openChat(${m.id})">
      <img src="${m.img}" alt="${m.name}">
      <div class="match-card-body">
        <div class="match-heart">💗</div>
        <h4>${m.name}, ${m.age}</h4>
        <p>📍 ${m.location}</p>
        <button class="btn btn-primary btn-sm" style="width:100%">Say Hello 👋</button>
      </div>
    </div>`).join('');
}

// ===== CHAT =====
function renderChatList() {
  const list = document.getElementById('chatList');
  list.innerHTML = `<div class="chat-list-header">Messages 💬</div>` + appState.matches.map(m => `
    <div class="chat-item ${appState.selectedChat === m.id ? 'active':''}" onclick="openChat(${m.id})" id="chatItem${m.id}">
      <div class="chat-item-avatar">
        <img src="${m.img}" alt="${m.name}">
        <div class="chat-online-dot"></div>
      </div>
      <div class="chat-item-info">
        <h5>${m.name}</h5>
        <p>${m.lastMsg}</p>
      </div>
      <div>
        <div class="chat-item-time">${m.time}</div>
        ${m.unread ? `<div class="chat-unread">${m.unread}</div>` : ''}
      </div>
    </div>`).join('');
}

function openChat(matchId) {
  appState.selectedChat = matchId;
  const match = appState.matches.find(m => m.id === matchId);
  if (!match) return;
  navigateTo('chat');
  renderChatList();
  if (!demoConvos[matchId]) demoConvos[matchId] = [];
  const messages = demoConvos[matchId];
  const myAvatar = 'https://i.pravatar.cc/50?img=3';
  document.getElementById('chatMain').innerHTML = `
    <div class="chat-main-header">
      <img src="${match.img}" alt="${match.name}">
      <div class="chat-main-header-info">
        <h4>${match.name}, ${match.age}</h4>
        <p>● Online now</p>
      </div>
    </div>
    <div class="chat-messages" id="chatMsgs">
      ${messages.map(m => `
        <div class="msg ${m.sent?'sent':'received'}">
          ${!m.sent ? `<img class="msg-avatar" src="${match.img}" alt="">` : ''}
          <div>
            <div class="msg-bubble">${m.text}</div>
            <div class="msg-time">${m.time}</div>
          </div>
          ${m.sent ? `<img class="msg-avatar" src="${myAvatar}" alt="">` : ''}
        </div>`).join('')}
    </div>
    <div class="chat-input-bar">
      <span style="font-size:20px;cursor:pointer" onclick="showNotif('😊','Emoji','Coming soon!')">😊</span>
      <input class="chat-input" id="chatInputField" placeholder="Message ${match.name}..." onkeydown="if(event.key==='Enter')sendMessage(${matchId})">
      <button class="chat-send-btn" onclick="sendMessage(${matchId})">➤</button>
    </div>`;
  const msgs = document.getElementById('chatMsgs');
  if (msgs) msgs.scrollTop = msgs.scrollHeight;
  // Mark as read
  match.unread = 0; renderChatList();
  document.getElementById('chatBadge').textContent = appState.matches.reduce((a,m)=>a+(m.unread||0),0)||'';
}

function sendMessage(matchId) {
  const input = document.getElementById('chatInputField');
  const text = input.value.trim();
  if (!text) return;
  input.value = '';
  const now = new Date();
  const time = now.toLocaleTimeString('en',{hour:'2-digit',minute:'2-digit'});
  if (!demoConvos[matchId]) demoConvos[matchId] = [];
  demoConvos[matchId].push({ sent: true, text, time });
  const msgs = document.getElementById('chatMsgs');
  const myAvatar = 'https://i.pravatar.cc/50?img=3';
  msgs.innerHTML += `<div class="msg sent"><div><div class="msg-bubble">${text}</div><div class="msg-time">${time}</div></div><img class="msg-avatar" src="${myAvatar}" alt=""></div>`;
  msgs.scrollTop = msgs.scrollHeight;
  // Auto-reply
  const match = appState.matches.find(m => m.id === matchId);
  const replies = ["That's so interesting! 😊","I totally agree with that!","Haha yes! 😄","Tell me more!","I feel the same way ✨","You're so funny 😂","Absolutely! When are you free?"];
  setTimeout(() => {
    const reply = replies[Math.floor(Math.random()*replies.length)];
    demoConvos[matchId].push({ sent:false, text:reply, time });
    msgs.innerHTML += `<div class="msg received"><img class="msg-avatar" src="${match.img}" alt=""><div><div class="msg-bubble">${reply}</div><div class="msg-time">${time}</div></div></div>`;
    msgs.scrollTop = msgs.scrollHeight;
    showNotif('💬', match.name, reply);
  }, 1500 + Math.random()*1500);
}

// ===== PROFILE =====
function populateProfileForm() {
  const u = appState.currentUser;
  if (!u) return;
  document.getElementById('editName').value = u.name || '';
  document.getElementById('editAge').value = u.age || '';
  document.getElementById('editLocation').value = u.location || '';
  document.getElementById('editBio').value = u.bio || '';
  appState.interests = u.interests || ['Travel','Coffee'];
}

function renderInterestsPicker() {
  const picker = document.getElementById('interestsPicker');
  picker.innerHTML = interestOptions.map(i => `<div class="tag ${appState.interests.includes(i)?'active':''}" onclick="toggleInterest('${i}',this)">${i}</div>`).join('');
}

function toggleInterest(interest, el) {
  el.classList.toggle('active');
  if (appState.interests.includes(interest)) {
    appState.interests = appState.interests.filter(i => i !== interest);
  } else if (appState.interests.length < 8) {
    appState.interests.push(interest);
  } else {
    el.classList.remove('active');
    showNotif('ℹ️','Max Interests','You can select up to 8 interests');
  }
  updateCompletion();
}

function renderPhotoGrid() {
  const grid = document.getElementById('photoGrid');
  const photos = ['https://i.pravatar.cc/200?img=3','','','','',''];
  grid.innerHTML = photos.map((p,i) => `
    <div class="photo-slot" onclick="showNotif('📸','Photos','Photo upload coming soon!')">
      ${p ? `<img src="${p}" alt="photo">` : `<span>${i===0?'📷':'+'}</span>`}
    </div>`).join('');
}

function updateProfilePreview() {
  const name = document.getElementById('editName').value || 'Your Name';
  const age = document.getElementById('editAge').value || '?';
  const loc = document.getElementById('editLocation').value || 'Location';
  const gender = document.getElementById('editGender').value || '';
  document.getElementById('profileNameDisplay').textContent = name;
  document.getElementById('profileSubtext').textContent = `${age} · ${loc} · ${gender}`;
  const tagsDivs = appState.interests.map(i => `<span class="tag active" style="pointer-events:none">${i}</span>`).join('');
  document.getElementById('profileTagsDisplay').innerHTML = tagsDivs;
  updateCompletion();
}

function updateCompletion() {
  const fields = [
    document.getElementById('editName').value,
    document.getElementById('editAge').value,
    document.getElementById('editBio').value,
    document.getElementById('editLocation').value,
    appState.interests.length > 0 ? 'yes' : '',
  ];
  const filled = fields.filter(Boolean).length;
  const pct = Math.round((filled / fields.length) * 100);
  document.getElementById('completionPct').textContent = pct + '%';
  document.getElementById('completionFill').style.width = pct + '%';
}

function saveProfile() {
  const u = appState.currentUser;
  u.name = document.getElementById('editName').value || u.name;
  u.age = document.getElementById('editAge').value || u.age;
  u.location = document.getElementById('editLocation').value || u.location;
  u.bio = document.getElementById('editBio').value || u.bio;
  u.interests = [...appState.interests];
  document.getElementById('sidebarName').textContent = u.name;
  showNotif('✅', 'Profile Saved!', 'Your changes look great');
}

function handleAvatarUpload(e) {
  const file = e.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = ev => {
    const url = ev.target.result;
    ['navAvatar','sidebarAvatar','profileAvatar'].forEach(id => {
      const el = document.getElementById(id);
      if (el) el.src = url;
    });
    showNotif('📸', 'Photo Updated!', 'Looking great!');
  };
  reader.readAsDataURL(file);
}

// ===== NOTIFICATIONS =====
function showNotif(icon, title, msg) {
  const container = document.getElementById('notifContainer');
  const notif = document.createElement('div');
  notif.className = 'notif';
  notif.innerHTML = `<div class="notif-icon">${icon}</div><div class="notif-text"><h5>${title}</h5><p>${msg}</p></div>`;
  container.appendChild(notif);
  setTimeout(() => { notif.style.opacity='0'; notif.style.transform='translateX(120%)'; setTimeout(()=>notif.remove(), 300); }, 4000);
}

// ===== DARK MODE =====
function toggleDark() {
  appState.darkMode = !appState.darkMode;
  document.body.classList.toggle('dark', appState.darkMode);
  document.getElementById('darkToggle').classList.toggle('on', appState.darkMode);
}

// ===== UTILS =====
function togglePw(id) {
  const el = document.getElementById(id);
  el.type = el.type === 'password' ? 'text' : 'password';
}

function toggleMobileNav() {
  document.getElementById('mobileNav').classList.toggle('open');
}

// Close mobile nav on outside click
document.addEventListener('click', e => {
  const nav = document.getElementById('mobileNav');
  if (nav.classList.contains('open') && !nav.contains(e.target) && !e.target.closest('.hamburger')) {
    nav.classList.remove('open');
  }
});

// ===== INIT =====
window.addEventListener('DOMContentLoaded', () => {
  // Initial render already done via goToPage('home')
  document.getElementById('navAppLinks').style.display = 'none';
});
</script>
</body>
</html>
