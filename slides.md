---
theme: ./theme
title: Angular DevTools - What's New and Architecture
info: |
  ## Angular DevTools
  What's New and Architecture
  
  DevLab 2026
drawings:
  persist: false
transition: fade-out
mdc: true
---

<div class="gradient-sphere sphere-1"></div>
<div class="gradient-sphere sphere-2"></div>

<div class="cover-content">
  <h1 class="title-gradient">Angular DevTools</h1>
  <p class="subtitle">What's New and Architecture</p>
  <p class="conference">DevLab 2026</p>
</div>

<style>
.cover-content {
  position: relative;
  z-index: 10;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
}
.title-gradient {
  font-size: 5rem;
  font-weight: 800;
  background: linear-gradient(135deg, #ff00ff, #8b5cf6, #ff00ff);
  background-size: 200% 200%;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: gradientShift 4s ease infinite;
  margin-bottom: 0.5rem;
}
.subtitle {
  font-size: 2rem;
  color: rgba(255, 255, 255, 0.9);
  font-weight: 300;
  letter-spacing: 0.1em;
}
.conference {
  font-size: 1.2rem;
  color: rgba(255, 255, 255, 0.5);
  margin-top: 2rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}
@keyframes gradientShift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}
</style>

---
layout: center
---

<div class="gradient-sphere sphere-1" style="top: 25%; left: 70%;"></div>
<div class="gradient-sphere sphere-2" style="top: 60%; left: 20%;"></div>

<div class="speaker-card">
  <div class="speaker-avatar">
    <img src="https://github.com/Avcharov.png" alt="Hryhorii Avcharov" />
  </div>
  <div class="speaker-info">
    <h1 class="speaker-name">Hryhorii Avcharov</h1>
    <p class="speaker-role">Frontend Software Engineer</p>
    <p class="speaker-company">Betsson Group</p>
    <div class="speaker-tags">
      <span class="tag">Internal Framework</span>
      <span class="tag highlight">Angular Contributor</span>
    </div>
    <div class="speaker-socials">
      <a href="https://github.com/Avcharov" target="_blank" class="social-link">
        <span>GitHub</span>
      </a>
      <a href="https://www.linkedin.com/in/avcharov/" target="_blank" class="social-link">
        <span>LinkedIn</span>
      </a>
    </div>
  </div>
  <div class="qr-section">
    <div class="qr-code">
      <img src="https://api.qrserver.com/v1/create-qr-code/?size=120x120&data=https://www.linkedin.com/in/avcharov/&bgcolor=000000&color=ffffff" alt="LinkedIn QR" />
    </div>
    <span class="qr-label">Connect</span>
  </div>
</div>

<style>
.speaker-card {
  display: flex;
  align-items: center;
  gap: 3rem;
  padding: 2rem;
}
.speaker-avatar {
  width: 180px;
  height: 180px;
  border-radius: 50%;
  overflow: hidden;
  border: 3px solid transparent;
  background: linear-gradient(#000, #000) padding-box, 
              linear-gradient(135deg, #ff00ff, #8b5cf6) border-box;
  box-shadow: 0 0 40px rgba(255, 0, 255, 0.3), 0 0 80px rgba(139, 92, 246, 0.2);
}
.speaker-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.speaker-info {
  text-align: left;
}
.speaker-name {
  font-size: 2.8rem;
  font-weight: 700;
  background: linear-gradient(135deg, #ffffff, #e0e0e0);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: 0.5rem;
}
.speaker-role {
  font-size: 1.4rem;
  color: #ff66ff;
  font-weight: 500;
  margin-bottom: 0.2rem;
}
.speaker-company {
  font-size: 1.2rem;
  color: rgba(255, 255, 255, 0.6);
  margin-bottom: 1.5rem;
}
.speaker-tags {
  display: flex;
  gap: 0.8rem;
  margin-bottom: 1.5rem;
}
.tag {
  padding: 0.4rem 1rem;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.8);
}
.tag.highlight {
  background: linear-gradient(135deg, rgba(255, 0, 255, 0.3), rgba(139, 92, 246, 0.3));
  color: #ff66ff;
  border: 1px solid rgba(255, 0, 255, 0.4);
}
.speaker-socials {
  display: flex;
  gap: 1rem;
}
.social-link {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 1.2rem;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 8px;
  color: rgba(255, 255, 255, 0.7);
  text-decoration: none;
  font-size: 0.95rem;
  transition: all 0.3s ease;
  border: 1px solid rgba(255, 255, 255, 0.1);
}
.social-link:hover {
  background: rgba(139, 92, 246, 0.2);
  color: white;
  border-color: rgba(139, 92, 246, 0.4);
}
.qr-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.8rem;
}
.qr-code {
  padding: 12px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  border: 1px solid rgba(139, 92, 246, 0.3);
  box-shadow: 0 0 30px rgba(139, 92, 246, 0.2);
}
.qr-code img {
  display: block;
  width: 120px;
  height: 120px;
  border-radius: 4px;
}
.qr-label {
  font-size: 0.85rem;
  color: rgba(255, 255, 255, 0.5);
  text-transform: uppercase;
  letter-spacing: 0.1em;
}
</style>

---
layout: center
---

<div class="gradient-sphere sphere-1" style="top: 10%; left: 15%;"></div>
<div class="gradient-sphere sphere-2" style="top: 60%; left: 75%;"></div>

<h1 class="section-title">What we'll cover</h1>

<div class="agenda-items">
  <div class="agenda-item">
    <span class="agenda-icon">✨</span>
    <span>What's new</span>
  </div>
  <div class="agenda-item">
    <span class="agenda-icon">🔮</span>
    <span>What's coming next</span>
  </div>
  <div class="agenda-item">
    <span class="agenda-icon">🏗️</span>
    <span>Architecture</span>
  </div>
</div>

<style>
.section-title {
  font-size: 3rem;
  font-weight: 700;
  color: white;
  margin-bottom: 3rem;
  text-align: center;
}
.agenda-items {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}
.agenda-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  font-size: 1.8rem;
  color: rgba(255, 255, 255, 0.9);
  padding: 1rem 2rem;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 1rem;
  backdrop-filter: blur(10px);
  transition: all 0.3s ease;
}
.agenda-item:hover {
  background: rgba(139, 92, 246, 0.2);
  transform: translateX(10px);
}
.agenda-icon {
  font-size: 1.5rem;
}
</style>

---
layout: section
---

<div class="gradient-sphere sphere-1" style="top: 20%; left: 60%;"></div>
<div class="gradient-sphere sphere-2" style="top: 70%; left: 20%;"></div>

<h1 class="big-section-title">What's New in<br/><span class="highlight">Angular DevTools</span></h1>

<style>
.big-section-title {
  font-size: 4rem;
  font-weight: 800;
  color: white;
  line-height: 1.2;
  text-align: center;
}
.highlight {
  background: linear-gradient(135deg, #ff00ff, #8b5cf6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
</style>

---
layout: two-cols-header
---

<div class="gradient-sphere sphere-1" style="top: 5%; left: 70%;"></div>
<div class="gradient-sphere sphere-2" style="top: 65%; left: 10%;"></div>

::header::
<h1 class="slide-title">Transfer State Tab</h1>

::left::

<div class="feature-list">
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>TransferState visualization</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>SSR → Client data flow</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>Hydration debugging</span>
  </div>
</div>

::right::

<div class="visual-placeholder">
  <div class="mock-ui">
    <div class="mock-header">
      <div class="mock-tab active">Transfer State</div>
    </div>
    <div class="mock-content">
      <div class="mock-tree-item">📦 userData</div>
      <div class="mock-tree-item indent">👤 profile</div>
      <div class="mock-tree-item indent">⚙️ settings</div>
    </div>
  </div>
</div>

<style>
.slide-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: white;
  margin-bottom: 2rem;
}
.feature-list {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-top: 2rem;
}
.feature-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  font-size: 1.4rem;
  color: rgba(255, 255, 255, 0.9);
}
.neon-bullet {
  width: 12px;
  height: 12px;
  background: linear-gradient(135deg, #ff00ff, #8b5cf6);
  border-radius: 50%;
  box-shadow: 0 0 15px #ff00ff;
}
.visual-placeholder {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100%;
}
.mock-ui {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  padding: 1rem;
  width: 90%;
  backdrop-filter: blur(10px);
}
.mock-header {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}
.mock-tab {
  padding: 0.5rem 1rem;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 6px;
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.5);
}
.mock-tab.active {
  background: linear-gradient(135deg, rgba(255, 0, 255, 0.3), rgba(139, 92, 246, 0.3));
  color: white;
}
.mock-content {
  padding: 1rem;
}
.mock-tree-item {
  padding: 0.5rem;
  color: rgba(255, 255, 255, 0.8);
  font-family: monospace;
}
.mock-tree-item.indent {
  margin-left: 1.5rem;
  color: rgba(255, 255, 255, 0.6);
}
</style>

---
layout: two-cols-header
---

<div class="gradient-sphere sphere-1" style="top: 15%; left: 5%;"></div>
<div class="gradient-sphere sphere-2" style="top: 55%; left: 80%;"></div>

::header::
<h1 class="slide-title">Signal Graph</h1>

::left::

<div class="feature-list">
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>Signal dependencies</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>Reactive relationships</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>Debug complex graphs</span>
  </div>
</div>

::right::

<div class="visual-placeholder">
  <div class="signal-graph">
    <div class="node node-source">count</div>
    <div class="connector"></div>
    <div class="node node-computed">doubled</div>
    <div class="connector"></div>
    <div class="node node-effect">effect</div>
  </div>
</div>

<style>
.signal-graph {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0;
}
.node {
  padding: 0.8rem 2rem;
  border-radius: 8px;
  font-family: monospace;
  font-size: 1.1rem;
  font-weight: 600;
}
.node-source {
  background: linear-gradient(135deg, #ff00ff, #ff66ff);
  color: white;
  box-shadow: 0 0 30px rgba(255, 0, 255, 0.5);
}
.node-computed {
  background: linear-gradient(135deg, #8b5cf6, #a78bfa);
  color: white;
  box-shadow: 0 0 30px rgba(139, 92, 246, 0.5);
}
.node-effect {
  background: rgba(255, 255, 255, 0.1);
  color: white;
  border: 2px solid rgba(139, 92, 246, 0.5);
}
.connector {
  width: 2px;
  height: 30px;
  background: linear-gradient(to bottom, #ff00ff, #8b5cf6);
  box-shadow: 0 0 10px rgba(255, 0, 255, 0.5);
}
</style>

---
layout: two-cols-header
---

<div class="gradient-sphere sphere-1" style="top: 30%; left: 65%;"></div>
<div class="gradient-sphere sphere-2" style="top: 10%; left: 25%;"></div>

::header::
<h1 class="slide-title">@defer Blocks</h1>

::left::

<div class="feature-list">
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>Lazy rendering</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>Performance control</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>Runtime inspection</span>
  </div>
</div>

::right::

<div class="visual-placeholder">
  <div class="code-block">
    <span class="code-keyword">@defer</span> <span class="code-paren">(</span><span class="code-attr">on viewport</span><span class="code-paren">)</span> <span class="code-brace">{</span><br/>
    <span class="code-indent"><span class="code-tag">&lt;heavy-component /&gt;</span></span><br/>
    <span class="code-brace">}</span>
  </div>
</div>

<style>
.code-block {
  background: rgba(0, 0, 0, 0.5);
  padding: 2rem;
  border-radius: 12px;
  font-family: 'Fira Code', monospace;
  font-size: 1.1rem;
  line-height: 1.8;
  border: 1px solid rgba(139, 92, 246, 0.3);
  box-shadow: 0 0 30px rgba(139, 92, 246, 0.2);
}
.code-keyword {
  color: #ff00ff;
  font-weight: 600;
}
.code-paren {
  color: rgba(255, 255, 255, 0.5);
}
.code-attr {
  color: #a78bfa;
}
.code-brace {
  color: rgba(255, 255, 255, 0.7);
}
.code-tag {
  color: #ff66ff;
}
.code-indent {
  margin-left: 1.5rem;
  display: inline-block;
}
</style>

---
layout: two-cols-header
---

<div class="gradient-sphere sphere-1" style="top: 50%; left: 10%;"></div>
<div class="gradient-sphere sphere-2" style="top: 20%; left: 85%;"></div>

::header::
<h1 class="slide-title">Hydration</h1>

::left::

<div class="feature-list">
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>SSR hydration insights</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>Mismatch detection</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>Faster startup debugging</span>
  </div>
</div>

::right::

<div class="visual-placeholder">
  <div class="hydration-visual">
    <div class="hydration-step">
      <div class="step-icon server">SSR</div>
      <div class="step-arrow">→</div>
      <div class="step-icon hydrate">💧</div>
      <div class="step-arrow">→</div>
      <div class="step-icon client">SPA</div>
    </div>
  </div>
</div>

<style>
.hydration-visual {
  display: flex;
  justify-content: center;
  align-items: center;
}
.hydration-step {
  display: flex;
  align-items: center;
  gap: 1rem;
}
.step-icon {
  padding: 1rem 1.5rem;
  border-radius: 10px;
  font-weight: 700;
  font-size: 1.2rem;
}
.step-icon.server {
  background: linear-gradient(135deg, rgba(255, 0, 255, 0.3), rgba(255, 0, 255, 0.1));
  color: #ff66ff;
  border: 1px solid rgba(255, 0, 255, 0.5);
}
.step-icon.hydrate {
  background: linear-gradient(135deg, #8b5cf6, #a78bfa);
  font-size: 2rem;
  box-shadow: 0 0 30px rgba(139, 92, 246, 0.5);
}
.step-icon.client {
  background: linear-gradient(135deg, rgba(139, 92, 246, 0.3), rgba(139, 92, 246, 0.1));
  color: #a78bfa;
  border: 1px solid rgba(139, 92, 246, 0.5);
}
.step-arrow {
  color: rgba(255, 255, 255, 0.3);
  font-size: 1.5rem;
}
</style>

---
layout: two-cols-header
---

<div class="gradient-sphere sphere-1" style="top: 40%; left: 75%;"></div>
<div class="gradient-sphere sphere-2" style="top: 70%; left: 30%;"></div>

::header::
<h1 class="slide-title">Logging Signal Values</h1>

::left::

<div class="feature-list">
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>Runtime signal values</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>Track updates</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet"></span>
    <span>Better debugging UX</span>
  </div>
</div>

::right::

<div class="visual-placeholder">
  <div class="console-mock">
    <div class="console-header">Console</div>
    <div class="console-line">
      <span class="console-prefix">▸</span>
      <span class="console-signal">count:</span>
      <span class="console-value">42</span>
    </div>
    <div class="console-line">
      <span class="console-prefix">▸</span>
      <span class="console-signal">isActive:</span>
      <span class="console-value-bool">true</span>
    </div>
    <div class="console-line updated">
      <span class="console-prefix">●</span>
      <span class="console-signal">count:</span>
      <span class="console-value">43</span>
      <span class="console-badge">updated</span>
    </div>
  </div>
</div>

<style>
.console-mock {
  background: rgba(0, 0, 0, 0.6);
  border-radius: 12px;
  overflow: hidden;
  width: 90%;
  border: 1px solid rgba(255, 255, 255, 0.1);
}
.console-header {
  background: rgba(255, 255, 255, 0.05);
  padding: 0.5rem 1rem;
  font-size: 0.8rem;
  color: rgba(255, 255, 255, 0.5);
}
.console-line {
  padding: 0.5rem 1rem;
  font-family: monospace;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}
.console-line.updated {
  background: rgba(139, 92, 246, 0.1);
}
.console-prefix {
  color: rgba(255, 255, 255, 0.3);
}
.console-signal {
  color: #ff66ff;
}
.console-value {
  color: #a78bfa;
}
.console-value-bool {
  color: #4ade80;
}
.console-badge {
  margin-left: auto;
  background: linear-gradient(135deg, #8b5cf6, #a78bfa);
  padding: 0.2rem 0.5rem;
  border-radius: 4px;
  font-size: 0.7rem;
  color: white;
}
</style>

---
layout: section
---

<div class="gradient-sphere sphere-1" style="top: 25%; left: 20%;"></div>
<div class="gradient-sphere sphere-2" style="top: 65%; left: 70%;"></div>

<h1 class="big-section-title">What Will<br/><span class="highlight">Come Soon</span></h1>

---
layout: two-cols-header
---

<div class="gradient-sphere sphere-1" style="top: 10%; left: 80%;"></div>
<div class="gradient-sphere sphere-2" style="top: 75%; left: 15%;"></div>

::header::
<h1 class="slide-title">Resource Graph</h1>

::left::

<div class="feature-list">
  <div class="feature-item">
    <span class="neon-bullet future"></span>
    <span>Resource dependencies</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet future"></span>
    <span>Performance analysis</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet future"></span>
    <span>Visual exploration</span>
  </div>
</div>

::right::

<div class="visual-placeholder">
  <div class="resource-graph">
    <div class="resource-node main">📊 API</div>
    <div class="resource-connections">
      <div class="resource-node sub">users</div>
      <div class="resource-node sub">posts</div>
      <div class="resource-node sub">comments</div>
    </div>
  </div>
</div>

<style>
.neon-bullet.future {
  background: linear-gradient(135deg, #8b5cf6, #c084fc);
  box-shadow: 0 0 15px #8b5cf6;
}
.resource-graph {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
}
.resource-node {
  padding: 0.8rem 1.5rem;
  border-radius: 8px;
  font-family: monospace;
  font-size: 1rem;
}
.resource-node.main {
  background: linear-gradient(135deg, #8b5cf6, #c084fc);
  color: white;
  font-weight: 600;
  box-shadow: 0 0 30px rgba(139, 92, 246, 0.5);
}
.resource-connections {
  display: flex;
  gap: 1rem;
}
.resource-node.sub {
  background: rgba(139, 92, 246, 0.2);
  color: #c084fc;
  border: 1px solid rgba(139, 92, 246, 0.4);
  font-size: 0.9rem;
}
</style>

---
layout: two-cols-header
---

<div class="gradient-sphere sphere-1" style="top: 35%; left: 5%;"></div>
<div class="gradient-sphere sphere-2" style="top: 15%; left: 90%;"></div>

::header::
<h1 class="slide-title">@for & @if Blocks</h1>

::left::

<div class="feature-list">
  <div class="feature-item">
    <span class="neon-bullet future"></span>
    <span>New control flow</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet future"></span>
    <span>Cleaner templates</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet future"></span>
    <span>DevTools awareness</span>
  </div>
</div>

::right::

<div class="visual-placeholder">
  <div class="code-block">
    <span class="code-keyword">@for</span> <span class="code-paren">(</span><span class="code-attr">item of items</span><span class="code-paren">)</span> <span class="code-brace">{</span><br/>
    <span class="code-indent"><span class="code-tag">&lt;card [data]="item" /&gt;</span></span><br/>
    <span class="code-brace">}</span>
  </div>
</div>

---
layout: two-cols-header
---

<div class="gradient-sphere sphere-1" style="top: 60%; left: 70%;"></div>
<div class="gradient-sphere sphere-2" style="top: 20%; left: 15%;"></div>

::header::
<h1 class="slide-title">DeepLink Support</h1>

::left::

<div class="feature-list">
  <div class="feature-item">
    <span class="neon-bullet future"></span>
    <span>Share DevTools state</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet future"></span>
    <span>Persistent context</span>
  </div>
  <div class="feature-item">
    <span class="neon-bullet future"></span>
    <span>Faster collaboration</span>
  </div>
</div>

::right::

<div class="visual-placeholder">
  <div class="link-visual">
    <div class="link-box">
      <span class="link-icon">🔗</span>
      <span class="link-text">devtools://signal/count#42</span>
    </div>
    <div class="link-arrow">↓</div>
    <div class="share-icons">
      <span>📋</span>
      <span>💬</span>
      <span>📧</span>
    </div>
  </div>
</div>

<style>
.link-visual {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}
.link-box {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  background: rgba(0, 0, 0, 0.5);
  padding: 1rem 1.5rem;
  border-radius: 8px;
  border: 1px solid rgba(139, 92, 246, 0.4);
}
.link-icon {
  font-size: 1.2rem;
}
.link-text {
  font-family: monospace;
  font-size: 0.9rem;
  color: #c084fc;
}
.link-arrow {
  color: rgba(255, 255, 255, 0.3);
  font-size: 1.5rem;
}
.share-icons {
  display: flex;
  gap: 1.5rem;
  font-size: 1.5rem;
}
</style>

---
layout: section
---

<div class="gradient-sphere sphere-1" style="top: 45%; left: 75%;"></div>
<div class="gradient-sphere sphere-2" style="top: 30%; left: 15%;"></div>

<h1 class="big-section-title">Architecture of<br/><span class="highlight">Angular DevTools</span></h1>

---
layout: center
---

<div class="gradient-sphere sphere-1" style="top: 10%; left: 25%;"></div>
<div class="gradient-sphere sphere-2" style="top: 70%; left: 80%;"></div>

<h1 class="slide-title" style="text-align: center;">High-Level Architecture</h1>

<div class="architecture-diagram">
  <div class="arch-layer">
    <div class="arch-box extension">🧩 Browser Extension</div>
  </div>
  <div class="arch-connector">⬍</div>
  <div class="arch-layer">
    <div class="arch-box runtime">⚙️ Angular Runtime Hooks</div>
  </div>
  <div class="arch-connector">⬍</div>
  <div class="arch-layer">
    <div class="arch-box bridge">🔌 Communication Bridge</div>
  </div>
</div>

<style>
.architecture-diagram {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  margin-top: 2rem;
}
.arch-layer {
  display: flex;
  justify-content: center;
}
.arch-box {
  padding: 1.2rem 2.5rem;
  border-radius: 12px;
  font-size: 1.3rem;
  font-weight: 600;
  backdrop-filter: blur(10px);
}
.arch-box.extension {
  background: linear-gradient(135deg, rgba(255, 0, 255, 0.3), rgba(255, 0, 255, 0.1));
  border: 1px solid rgba(255, 0, 255, 0.5);
  color: white;
  box-shadow: 0 0 30px rgba(255, 0, 255, 0.3);
}
.arch-box.runtime {
  background: linear-gradient(135deg, rgba(139, 92, 246, 0.3), rgba(139, 92, 246, 0.1));
  border: 1px solid rgba(139, 92, 246, 0.5);
  color: white;
  box-shadow: 0 0 30px rgba(139, 92, 246, 0.3);
}
.arch-box.bridge {
  background: linear-gradient(135deg, rgba(192, 132, 252, 0.3), rgba(192, 132, 252, 0.1));
  border: 1px solid rgba(192, 132, 252, 0.5);
  color: white;
  box-shadow: 0 0 30px rgba(192, 132, 252, 0.3);
}
.arch-connector {
  color: rgba(255, 255, 255, 0.3);
  font-size: 1.5rem;
}
</style>

---
layout: center
---

<div class="gradient-sphere sphere-1" style="top: 20%; left: 80%;"></div>
<div class="gradient-sphere sphere-2" style="top: 65%; left: 10%;"></div>

<h1 class="slide-title" style="text-align: center;">How Data Flows</h1>

<div class="flow-diagram">
  <div class="flow-step">
    <div class="flow-box app">App</div>
    <div class="flow-label">Angular internals</div>
  </div>
  <div class="flow-arrow">→</div>
  <div class="flow-step">
    <div class="flow-box instrument">📡</div>
    <div class="flow-label">Instrumentation</div>
  </div>
  <div class="flow-arrow">→</div>
  <div class="flow-step">
    <div class="flow-box ui">UI</div>
    <div class="flow-label">Rendering</div>
  </div>
</div>

<style>
.flow-diagram {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1.5rem;
  margin-top: 3rem;
}
.flow-step {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.8rem;
}
.flow-box {
  width: 80px;
  height: 80px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 16px;
  font-weight: 700;
  font-size: 1.2rem;
}
.flow-box.app {
  background: linear-gradient(135deg, #ff00ff, #ff66ff);
  color: white;
  box-shadow: 0 0 40px rgba(255, 0, 255, 0.5);
}
.flow-box.instrument {
  background: linear-gradient(135deg, #8b5cf6, #a78bfa);
  font-size: 2rem;
  box-shadow: 0 0 40px rgba(139, 92, 246, 0.5);
}
.flow-box.ui {
  background: linear-gradient(135deg, #c084fc, #e879f9);
  color: white;
  box-shadow: 0 0 40px rgba(192, 132, 252, 0.5);
}
.flow-label {
  color: rgba(255, 255, 255, 0.6);
  font-size: 0.9rem;
}
.flow-arrow {
  color: rgba(255, 255, 255, 0.3);
  font-size: 2rem;
  margin-bottom: 2rem;
}
</style>

---
layout: center
---

<div class="gradient-sphere sphere-1" style="top: 5%; left: 80%;"></div>
<div class="gradient-sphere sphere-2" style="top: 80%; left: 10%;"></div>

<div class="community-slide">
  <h1 class="community-title">All this is possible thanks to the<br/><span class="highlight">incredible Angular community & team</span></h1>
  
  <div class="contributors-grid">
    <a href="https://github.com/Avcharov" target="_blank" class="contributor featured" title="Avcharov">
      <img src="https://github.com/Avcharov.png" alt="Avcharov" />
    </a>
    <a href="https://github.com/hawkgs" target="_blank" class="contributor" title="hawkgs">
      <img src="https://avatars.githubusercontent.com/u/4449497?v=4" alt="hawkgs" />
    </a>
    <a href="https://github.com/JeanMeche" target="_blank" class="contributor" title="JeanMeche">
      <img src="https://avatars.githubusercontent.com/u/1300985?v=4" alt="JeanMeche" />
    </a>
    <a href="https://github.com/AndrewKushnir" target="_blank" class="contributor" title="AndrewKushnir">
      <img src="https://avatars.githubusercontent.com/u/43554145?v=4" alt="AndrewKushnir" />
    </a>
    <a href="https://github.com/AleksanderBodurri" target="_blank" class="contributor" title="AleksanderBodurri">
      <img src="https://avatars.githubusercontent.com/u/39253660?v=4" alt="AleksanderBodurri" />
    </a>
    <a href="https://github.com/SkyZeroZx" target="_blank" class="contributor" title="SkyZeroZx">
      <img src="https://avatars.githubusercontent.com/u/73321943?v=4" alt="SkyZeroZx" />
    </a>
    <a href="https://github.com/alan-agius4" target="_blank" class="contributor" title="alan-agius4">
      <img src="https://avatars.githubusercontent.com/u/17563226?v=4" alt="alan-agius4" />
    </a>
    <a href="https://github.com/dgp1130" target="_blank" class="contributor" title="dgp1130">
      <img src="https://avatars.githubusercontent.com/u/11010321?v=4" alt="dgp1130" />
    </a>
    <a href="https://github.com/kirjs" target="_blank" class="contributor" title="kirjs">
      <img src="https://avatars.githubusercontent.com/u/2545357?v=4" alt="kirjs" />
    </a>
    <a href="https://github.com/thePunderWoman" target="_blank" class="contributor" title="thePunderWoman">
      <img src="https://avatars.githubusercontent.com/u/1596273?v=4" alt="thePunderWoman" />
    </a>
    <a href="https://github.com/crisbeto" target="_blank" class="contributor" title="crisbeto">
      <img src="https://avatars.githubusercontent.com/u/4450522?v=4" alt="crisbeto" />
    </a>
    <a href="https://github.com/atscott" target="_blank" class="contributor" title="atscott">
      <img src="https://avatars.githubusercontent.com/u/479713?v=4" alt="atscott" />
    </a>
    <a href="https://github.com/mmalerba" target="_blank" class="contributor" title="mmalerba">
      <img src="https://avatars.githubusercontent.com/u/14793288?v=4" alt="mmalerba" />
    </a>
    <a href="https://github.com/hybrist" target="_blank" class="contributor" title="hybrist">
      <img src="https://avatars.githubusercontent.com/u/567540?v=4" alt="hybrist" />
    </a>
    <a href="https://github.com/alxhub" target="_blank" class="contributor" title="alxhub">
      <img src="https://avatars.githubusercontent.com/u/6076589?v=4" alt="alxhub" />
    </a>
    <a href="https://github.com/pkozlowski-opensource" target="_blank" class="contributor" title="pkozlowski-opensource">
      <img src="https://avatars.githubusercontent.com/u/557429?v=4" alt="pkozlowski-opensource" />
    </a>
    <a href="https://github.com/MeAkib" target="_blank" class="contributor" title="MeAkib">
      <img src="https://avatars.githubusercontent.com/u/48770016?v=4" alt="MeAkib" />
    </a>
    <a href="https://github.com/tsc036" target="_blank" class="contributor" title="tsc036">
      <img src="https://avatars.githubusercontent.com/u/99428403?v=4" alt="tsc036" />
    </a>
  </div>
  
  <p class="contributors-label">Angular DevTools Contributors 2025</p>
</div>

<style>
.community-slide {
  text-align: center;
}
.community-title {
  font-size: 2rem;
  font-weight: 600;
  color: white;
  line-height: 1.4;
  margin-bottom: 2.5rem;
}
.community-title .highlight {
  background: linear-gradient(135deg, #ff00ff, #8b5cf6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  font-weight: 700;
}
.contributors-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.8rem;
  max-width: 700px;
  margin: 0 auto;
}
.contributor {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  overflow: hidden;
  border: 2px solid transparent;
  background: linear-gradient(#000, #000) padding-box, 
              linear-gradient(135deg, #ff00ff, #8b5cf6) border-box;
  transition: all 0.3s ease;
  opacity: 0.85;
}
.contributor:hover {
  transform: scale(1.15);
  opacity: 1;
  box-shadow: 0 0 25px rgba(255, 0, 255, 0.5);
}
.contributor.featured {
  width: 70px;
  height: 70px;
  opacity: 1;
  box-shadow: 0 0 20px rgba(255, 0, 255, 0.4);
}
.contributor img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.contributors-label {
  margin-top: 2rem;
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.4);
  text-transform: uppercase;
  letter-spacing: 0.15em;
}
</style>

---
layout: statement
---

<div class="gradient-sphere sphere-1" style="top: 30%; left: 20%;"></div>
<div class="gradient-sphere sphere-2" style="top: 50%; left: 70%;"></div>

<div class="statement-content">
  <p class="statement-text">DevTools shape how we build</p>
  <p class="statement-highlight">better Angular apps</p>
</div>

<style>
.statement-content {
  text-align: center;
}
.statement-text {
  font-size: 2.5rem;
  color: rgba(255, 255, 255, 0.8);
  font-weight: 300;
  margin-bottom: 0;
}
.statement-highlight {
  font-size: 3.5rem;
  font-weight: 800;
  background: linear-gradient(135deg, #ff00ff, #8b5cf6, #c084fc);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-top: 0.5rem;
}
</style>

---
layout: center
---

<div class="gradient-sphere sphere-1" style="top: 15%; left: 65%;"></div>
<div class="gradient-sphere sphere-2" style="top: 75%; left: 25%;"></div>

<div class="closing-content">
  <h1 class="closing-title">Angular DevTools<br/>are evolving</h1>
  <p class="closing-subtitle">And we're just getting started 🚀</p>
</div>

<style>
.closing-content {
  text-align: center;
}
.closing-title {
  font-size: 3.5rem;
  font-weight: 700;
  color: white;
  line-height: 1.2;
  margin-bottom: 1.5rem;
}
.closing-subtitle {
  font-size: 1.8rem;
  background: linear-gradient(135deg, #ff00ff, #8b5cf6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
</style>

---
layout: center
---

<div class="gradient-sphere sphere-1" style="top: 40%; left: 30%;"></div>
<div class="gradient-sphere sphere-2" style="top: 40%; left: 60%;"></div>

<div class="thankyou-content">
  <h1 class="thankyou-title">Thank you</h1>
  <p class="thankyou-subtitle">Questions?</p>
  <div class="social-links">
    <span class="social-icon">🐦</span>
    <span class="social-icon">💼</span>
    <span class="social-icon">🌐</span>
  </div>
</div>

<style>
.thankyou-content {
  text-align: center;
}
.thankyou-title {
  font-size: 5rem;
  font-weight: 800;
  background: linear-gradient(135deg, #ff00ff, #8b5cf6, #c084fc, #ff00ff);
  background-size: 300% 300%;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: gradientShift 4s ease infinite;
  margin-bottom: 1rem;
}
.thankyou-subtitle {
  font-size: 2rem;
  color: rgba(255, 255, 255, 0.7);
  margin-bottom: 3rem;
}
.social-links {
  display: flex;
  justify-content: center;
  gap: 2rem;
}
.social-icon {
  font-size: 2rem;
  padding: 1rem;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 50%;
  transition: all 0.3s ease;
  cursor: pointer;
}
.social-icon:hover {
  background: rgba(139, 92, 246, 0.3);
  transform: scale(1.1);
}
@keyframes gradientShift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}
</style>
