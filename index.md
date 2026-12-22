---
layout: homepage
---

## About Me

I am a Ph.D. candidate in the Department of Creative Informatics, Graduate School of Information Science and Technology (IST), The University of Tokyo (expected March 2027), advised by [Takeo Igarashi](https://www-ui.is.s.u-tokyo.ac.jp/~takeo/). My research sits at the intersection of **Human–Computer Interaction** and **Multimodal AI**, focusing on LLM/VLM-driven interactive design, human-aligned automatic evaluation, and user-simulation agents that model human behavior.

Currently, I am a Student Researcher at **Google** (Jul. 2026 – Feb. 2027, U.S.A. / Tokyo), working on vision-based user-simulation agents for 3D UI testing that model cognitive and physical load. Previously, I was a Research Intern at [CyberAgent AI Lab](https://research.cyberagent.ai/) (2024–2025), working with Naoto Inoue on LLM-based graphic design automation. Before my Ph.D., I received my B.Eng. and M.Eng. degrees from South China University of Technology.

**I am on the job market for 2027 full-time research positions.**

## Research Interests

- **HCI & AI-Driven Design:** Human–vehicle interface (eHMI) design, generative design automation, interactive fabrication, and 3D UI evaluation
- **Multimodal AI & Agents:** Vision–language models, user-simulation and embodied AI agents, LLM/VLM post-training (SFT, DPO), and human-aligned automatic evaluation
- **Computer Vision & 3D:** 3D scene understanding, medical image registration and analysis, and visual representation learning

## News

<div class="news-list">
<ul>
  <li><strong>[Dec 2026]</strong> 🎉 Two papers accepted to CHI 2027: user perspectives on guarantees for AI legal advice, and how pedestrians decide when a crowd, an eHMI and the vehicle give conflicting signals.</li>
  <li><strong>[Nov 2026]</strong> 🗼 I continue as a Student Researcher at Google (Tokyo office, November 2026 – February 2027).</li>
  <li><strong>[July 2026]</strong> 🌉 I joined Google (San Francisco office) as a Student Researcher (July – October 2026).</li>
  <li><strong>[June 2026]</strong> 🎉 Our paper Tap2Stop on pedestrian-activated AV emergency stop has been accepted to UIST 2026.</li>
  <li><strong>[Apr 2026]</strong> 🎉 Our paper on LLM-driven eHMI actions for autonomous vehicles has been accepted to IMWUT.</li>
  <li><strong>[Apr 2026]</strong> 🎉 Three papers accepted to ACL 2026: See2Refine on vision-language feedback for eHMI action design, MED-COREASONER on reducing language disparities in medical reasoning, and a component-grounded multimodal method for Oracle Bone Script interpretation.</li>
  <li><strong>[Jan 2026]</strong> 🎉 Two papers accepted to CHI 2026: VLM Personas for HCI studies and Smart Pole Interaction Unit (Honorable Mention Award).</li>
  <li class="extra-news"><strong>[Dec 2025]</strong> 🎉 Our paper EssayBench on evaluating LLMs in Chinese essay writing has been accepted to AAAI 2026.</li>
  <li class="extra-news"><strong>[Oct 2025]</strong> 🎉 Our paper TailCue on animal-inspired robotic tail for AV interaction has been accepted to HAI 2025.</li>
  <li class="extra-news"><strong>[Aug 2025]</strong> 🎉 Our paper on automating eHMI action design with LLMs has been accepted to EMNLP 2025 Findings.</li>
  <li class="extra-news"><strong>[Aug 2025]</strong> 🎉 Our paper HealthGenie has been accepted to CIKM 2025 Demo Paper Track.</li>
  <li class="extra-news"><strong>[June 2025]</strong> 🎉 Our paper on document design, in collaboration with <a href="https://research.cyberagent.ai/" target="_blank" rel="noopener">CyberAgent AI Lab</a>, has been accepted to ICDAR 2025.</li>
  <li class="extra-news"><strong>[Feb 2025]</strong> 🎉 Our paper on hand-drawing systems for CAD has been accepted to CHI 2025.</li>
</ul>
<div class="toggle-news-wrap">
  <button type="button" id="toggle-news" onclick="toggleNews()">View earlier news &#9662;</button>
</div>
<script>
function toggleNews() {
  var container = document.querySelector('.news-list');
  var btn = document.getElementById('toggle-news');
  var expanded = container.classList.toggle('expanded');
  btn.innerHTML = expanded ? 'Show less &#9652;' : 'View earlier news &#9662;';
}
</script>
</div>

{% include_relative _includes/publications.md %}
