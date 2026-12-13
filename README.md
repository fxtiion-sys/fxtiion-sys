<img src="https://capsule-render.vercel.app/api?type=soft&color=0:ffd6e8,50:e9d5ff,100:cdeafe&height=170&section=header&text=hi,%20i'm%20ellie%20%28%20%CB%98%20%E1%B5%95%20%CB%98%20%29&fontSize=46&fontColor=6b4f7a&fontAlignY=42&desc=backend%20dev%20in%20training%20%C2%B7%20building%20things%20that%20don't%20break&descSize=16&descAlignY=68" width="100%" alt="header" />

<p align="center">
  <img src="https://img.shields.io/badge/status-looking%20for%20summer%202027%20internship-ffb6d9?style=flat&labelColor=fff0f6" alt="status" />
  <img src="https://img.shields.io/badge/based%20in-Canada-c4b5fd?style=flat&labelColor=f5f3ff" alt="location" />
  <a href="https://fxtiion-sys.github.io"><img src="https://img.shields.io/badge/portfolio-fxtiion--sys.github.io-e9d5ff?style=flat&labelColor=faf5ff" alt="portfolio" /></a>
</p>

<p align="center">· ⋆ · ☁︎ · ⋆ · ☾ · ⋆ · ☁︎ · ⋆ ·</p>

### 🐰 a little about me

```yaml
name:      Ellie
loves:     backend stuff — APIs, databases, things that don't break
dreaming:  infrastructure & cloud someday ☁️
from:      Seoul 🇰🇷 → Canada 🇨🇦
fun fact:  my flask app runs on port 5001 because macOS airplay stole 5000 😤
```

<p align="center">· ⋆ · ☁︎ · ⋆ · ☾ · ⋆ · ☁︎ · ⋆ ·</p>

### 🍓 things i'm building

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>📈 etf-analytics</h4>
      <sub><i>🌷 live · updates every weekday</i></sub>
      <p>VFV or SPY — what's the real difference for a canadian investor? 🇨🇦🇺🇸</p>
      <ul>
        <li>daily price + Bank of Canada USD/CAD pipeline into SQLite</li>
        <li>data checks before analysis (gaps, frozen prices, odd jumps)</li>
        <li>return, volatility, drawdown, beta & tracking error</li>
        <li>read-only FastAPI for metrics & prices</li>
        <li>GitHub Actions refresh + auto report with charts</li>
      </ul>
      <p>💡 <i>turns out currency explained most of the gap!</i></p>
      <p><code>Python</code> <code>pandas</code> <code>SQLite</code> <code>FastAPI</code> <code>pytest</code></p>
      <a href="https://github.com/fxtiion-sys/etf-analytics">→ peek at the repo</a>
    </td>
    <td width="33%" valign="top">
      <h4>🔁 webhook-relay</h4>
      <sub><i>🌷 v0.3 released · deployment in progress</i></sub>
      <p>a webhook delivery service — events in, signed requests out, retries when things go wrong 💌</p>
      <ul>
        <li>✅ PostgreSQL job queue with <code>SKIP LOCKED</code> + leases, so many workers share safely</li>
        <li>✅ backoff retries, dead-letter state & manual replay</li>
        <li>✅ HMAC-SHA256 signing, idempotency keys, per-endpoint rate limits</li>
        <li>✅ Prometheus metrics + k6 load tests (multiple workers cut p95 latency by 96.7%, local test)</li>
        <li>✅ tested worker crashes & receiver outages — no lost deliveries</li>
        <li>✅ operations console + Swagger / OpenAPI docs</li>
        <li>✅ 151 automated tests with Testcontainers & WireMock</li>
        <li>🔜 public deployment with Docker + HTTPS</li>
      </ul>
      <p><code>Java 21</code> <code>Spring Boot</code> <code>PostgreSQL</code> <code>Flyway</code> <code>Docker</code> <code>Prometheus</code></p>
      <a href="https://github.com/fxtiion-sys/webhook-relay">→ peek at the repo</a>
    </td>
    <td width="33%" valign="top">
      <h4>🚗 campus carpool</h4>
      <sub><i>🏆 1st place · team project · WiTS Ada Mentorship</i></sub>
      <p>ride-sharing between cities for verified university students — cheaper than the coach bus, safer than strangers 🚙</p>
      <ul>
        <li>set up the Flask + React project skeleton</li>
        <li>designed the PostgreSQL models, first migration & ERD</li>
        <li>built the auth API — sign up, email verification, login/logout with session cookies</li>
        <li>university-email-only sign up, 24h verify links, one shared error format</li>
        <li>built ride search + request a seat / cancel a request (API & pages)</li>
        <li>built the shared frontend base, auth pages, Explore & Ride details screens</li>
        <li>wrote the API spec & docs structure</li>
      </ul>
      <p>💡 <i>a dev on a 5-person team (PM, mentor, designer, devs)</i></p>
      <p><code>Flask</code> <code>Flask-Login</code> <code>PostgreSQL</code> <code>React</code></p>
      <a href="https://github.com/sabrinajlee/campus-carpool">→ peek at the repo</a>
    </td>
  </tr>
</table>

<p align="center">· ⋆ · ☁︎ · ⋆ · ☾ · ⋆ · ☁︎ · ⋆ ·</p>

### 🧸 my little toolbox

<p align="center">
  <sub><b>languages</b></sub><br/>
  <img src="https://skillicons.dev/icons?i=java,python,c,js,html,css&theme=light" alt="languages" /><br/>
  <sub>Java · Python · C · JavaScript · HTML · CSS</sub>
</p>
<p align="center">
  <sub><b>backend & data</b></sub><br/>
  <img src="https://skillicons.dev/icons?i=spring,fastapi,flask,postgres,sqlite,docker,gradle&theme=light" alt="backend & data" /><br/>
  <sub>Spring Boot · FastAPI · Flask · PostgreSQL · SQLite · Docker · Gradle</sub>
</p>
<p align="center">
  <sub><b>tools</b></sub><br/>
  <img src="https://skillicons.dev/icons?i=git,github,githubactions,idea,vscode,notion&theme=light" alt="tools" /><br/>
  <sub>Git · GitHub · GitHub Actions · IntelliJ · VS Code · Notion</sub>
</p>

<p align="center">· ⋆ · ☁︎ · ⋆ · ☾ · ⋆ · ☁︎ · ⋆ ·</p>

### 🌱 currently growing

- [x] ☁️ studying for cloud certifications
- [x] 🧩 practising LeetCode a little every day (python & java)
- [ ] 🔒 peeking into devops/cybersecurity — soon!

<p align="center">· ⋆ · ☁︎ · ⋆ · ☾ · ⋆ · ☁︎ · ⋆ ·</p>

### 🧶 my yarn basket

<p align="center"><sub>one yarn ball per week of commits · busier weeks roll bigger</sub></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/fxtiion-sys/fxtiion-sys/output/garden.svg" width="100%" alt="commit yarn basket: one yarn ball per week, with a little black cat" />
  <br/><sub><i>🐾 a little widget i made · python + github actions · redrawn daily</i></sub>
</p>

<p align="center">· ⋆ · ☁︎ · ⋆ · ☾ · ⋆ · ☁︎ · ⋆ ·</p>

### 💌 come say hi

<p align="center">
  <a href="mailto:ellie.nkim.dev@gmail.com?subject=Hi%20Ellie!%20%F0%9F%91%8B" title="send me a letter ♡"><font size="6">💌</font></a>
  <br/><sub>↑ tap the letter to send me an email ♡</sub>
</p>

<p align="center"><sub>thanks for stopping by ! have a great day ( ˶ˆᗜˆ˵ )</sub></p>

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:cdeafe,50:e9d5ff,100:ffd6e8&height=70&section=footer" width="100%" alt="footer" />
