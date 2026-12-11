---
layout: homepage
---

## About Me

I am a Ph.D. student at the Information Science and Technology department of The University of Tokyo, under the supervision of [Takeo Igarashi](https://www-ui.is.s.u-tokyo.ac.jp/~takeo/). I study Computer Vision, Human–Computer Interaction, Large Language Models, and Explainable AI.

## Research Interests

- **HCI & Applied AI:** AI-driven interface design for human-vehicle interaction, generative AI for design automation, interactive fabrication systems
- **Multimodal AI:** Vision-language model applications, AI agents for embodied interaction, multimodal knowledge augmentation
- **Computer Vision:** 3D scene understanding, medical image analysis, visual representation learning

## News

<div class="news-list">
<ul>
  <li><strong>[July 2026]</strong> 🌉 I join Google (San Francisco office) as a Student Researcher (July – October 2026).</li>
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

{% include_relative _includes/services.md %}
