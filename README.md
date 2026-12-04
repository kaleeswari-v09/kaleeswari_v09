<!-- ===================== BANNER (light / dark) ===================== -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=EF93C4&height=220&section=header&text=&fontSize=0&animation=fadeIn">
    <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=F8BBD0&height=220&section=header&text=&fontSize=0&animation=fadeIn">
    <img alt="Profile banner" src="https://capsule-render.vercel.app/api?type=waving&color=FF69B4&height=220&section=header&text=&fontSize=0&animation=fadeIn" width="100%">
  </picture>
</div>

<!-- ===================== TITLE ===================== -->
<h1 align="center">
  Hey there, I'm Kaleeswari V
  <img src="https://raw.githubusercontent.com/MartinHeinz/MartinHeinz/master/wave.gif" width="35" alt="waving hand">
</h1>

<!-- ===================== TYPING SVG ===================== -->
<div align="center">
  <a href="https://github.com/kaleeswari-v09">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=FF69B4&center=true&vCenter=true&width=650&height=50&lines=Aspiring+Data+Engineer;Data+Analyst+Intern+%40+Oasis+Infobyte;Python+%7C+SQL+%7C+Power+BI;Turning+data+into+insights+%F0%9F%8C%B8" alt="Typing SVG">
  </a>
</div>

<br>

<!-- ===================== BADGES ===================== -->
<div align="center">
  <a href="https://github.com/kaleeswari-v09?tab=followers">
    <img src="https://img.shields.io/github/followers/kaleeswari-v09?style=for-the-badge&logo=github&logoColor=white&label=Followers&labelColor=1a1a1a&color=FF69B4" alt="Followers">
  </a>
  <a href="https://github.com/kaleeswari-v09?tab=repositories">
    <img src="https://img.shields.io/github/stars/kaleeswari-v09/kaleeswari-v09?style=for-the-badge&logo=github&logoColor=white&label=Stars&labelColor=1a1a1a&color=F8BBD0" alt="Stars">
  </a>
  <a href="https://github.com/kaleeswari-v09">
    <img src="https://komarev.com/ghpvc/?username=kaleeswari-v09&style=for-the-badge&label=Profile+Views&labelColor=1a1a1a&color=EF93C4" alt="Profile Views">
  </a>
</div>

<br>

<!-- ===================== ABOUT ME ===================== -->
<h2 align="center">✨ About Me ✨</h2>

<table align="center" width="100%">
  <tr>
    <td width="65%" valign="middle">
      <p>👩‍💻 I'm <b>Kaleeswari V</b>, a <b>BCA graduate</b> and <b>aspiring Data Engineer</b> from Trichy, passionate about turning raw data into meaningful insights.</p>
      <p>🌸 Currently working on: <b>Data analytics projects and Power BI dashboards</b></p>
      <p>📚 Currently learning: <b>Data Engineering, Snowflake and advanced SQL</b></p>
      <p>🤝 Open to collaborating on: <b>Data analysis, ML and community tech projects</b></p>
      <p>💬 Ask me about: <b>Python, SQL, Power BI and EDA</b></p>
      <p>⚡ Fun fact: <b>I love speaking to school and village students to inspire them! 🎤</b></p>
    </td>
    <td width="35%" align="center" valign="middle">
      <img src="https://raw.githubusercontent.com/kaleeswari-v09/kaleeswari-v09/main/photo.jpeg" alt="Kaleeswari V" width="100%">
    </td>
  </tr>
</table>

<br>

<!-- ===================== TECH STACK ===================== -->
<h2 align="center">🛠️ Tech Stack 🛠️</h2>

<div align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=py,mysql,sqlite,powerbi,pandas,numpy,sklearn,jupyter,git,github,vscode&perline=6&theme=dark" alt="Tech stack">
  </a>
</div>

<br>

<!-- ===================== GITHUB STATS ===================== -->
<h2 align="center">📊 GitHub Stats 📊</h2>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=kaleeswari-v09&theme=transparent&hide_border=true&ring=FF69B4&fire=FF69B4&currStreakNum=EF93C4&currStreakLabel=FF69B4&sideNums=EF93C4&sideLabels=F8BBD0&dates=F8BBD0&stroke=F8BBD0" alt="GitHub Streak" width="75%">
</div>

<br>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=kaleeswari-v09&bg_color=0D1117&color=EF93C4&line=FF69B4&point=F8BBD0&area=true&area_color=EF93C4&hide_border=true&title_color=FF69B4&custom_title=Contribution%20Activity%20Graph" alt="Activity Graph" width="95%">
</div>

<br>

<!-- ===================== CONTRIBUTION SNAKE ===================== -->
<h2 align="center">🐍 Contribution Snake 🐍</h2>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kaleeswari-v09/kaleeswari-v09/output/github-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kaleeswari-v09/kaleeswari-v09/output/github-snake.svg">
    <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/kaleeswari-v09/kaleeswari-v09/output/github-snake.svg" width="95%">
  </picture>
</div>

<!--
  GITHUB ACTION SETUP (Platane/snk)
  Create the file: .github/workflows/snake.yml
  Then run it once: Actions tab → "Generate Snake" → Run workflow

  name: Generate Snake

  on:
    schedule:
      - cron: "0 0 * * *"
    workflow_dispatch:
    push:
      branches:
        - main

  permissions:
    contents: write

  jobs:
    generate:
      runs-on: ubuntu-latest
      timeout-minutes: 10
      steps:
        - name: Generate snake animation
          uses: Platane/snk/svg-only@v3
          with:
            github_user_name: ${{ github.repository_owner }}
            outputs: |
              dist/github-snake.svg
              dist/github-snake-dark.svg?palette=github-dark

        - name: Push to output branch
          uses: crazy-max/ghaction-github-pages@v3.1.0
          with:
            target_branch: output
            build_dir: dist
          env:
            GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
-->

<br>

<!-- ===================== CONNECT ===================== -->
<h2 align="center">💌 Let's Connect 💌</h2>

<div align="center">
  <a href="https://www.linkedin.com/in/kaleeswari">
    <img src="https://img.shields.io/badge/LinkedIn-FF69B4?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="mailto:kalaidev9306@gmail.com">
    <img src="https://img.shields.io/badge/Email-EF93C4?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
  <a href="https://kaleeswari-about-me.lovable.app">
    <img src="https://img.shields.io/badge/Portfolio-FF69B4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio">
  </a>
</div>

<br>

<div align="center">
  <sub>💖 Thanks for stopping by, don't forget to leave a ⭐ 💖</sub>
</div>

<!-- ===================== FOOTER ===================== -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=FF69B4&height=140&section=footer&text=Thanks%20for%20visiting!&fontSize=22&fontColor=FFFFFF&animation=twinkling&fontAlignY=68" alt="Footer" width="100%">
</div>
