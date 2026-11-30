<h1 align="center">Hi 👋, I'm Ayush Rajpurohit</h1>
<h3 align="center">CS Student building Unreal Engine 5 (C++ / Blueprints) Gameplay & Combat Systems + Game Narrative</h3>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=legendgod1&label=Profile%20views&color=0e75b6&style=flat" alt="legendgod1" />
  <img src="https://img.shields.io/badge/Engine-Unreal%20Engine%205-0E1128?style=flat&logo=unrealengine&logoColor=white" alt="UE5" />
  <img src="https://img.shields.io/badge/Primary-C%2B%2B%20%2F%20Blueprints-00599C?style=flat&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Focus-Combat%20Systems%20%26%20Narrative-8A2BE2?style=flat" alt="Focus" />
</p>

---

### ⚙️ How I Build & Think
- **C++ Authority, Blueprint Execution:** I structure modular `UActorComponent` systems in C++ to own state machines (`ECombatState`), timed invulnerability (`FTimerHandle`), and resource/cooldown gating, while keeping action execution and game feel agile in Unreal's EventGraph.
- **Scope Discipline Over Feature Bloat:** I treat scoping as a core design skill—cutting mechanics that hurt pacing or induce player fatigue (such as narrowing *Etherion*'s combat kit) and pivoting toward tight, finishable prototypes over sprawling half-built worlds.
- **Edge-Case Driven Iteration:** I build through hands-on trial and error, focusing on the bugs that break combat feel: preventing energy drain on locked/stunned inputs, guarding mutual-exclusion state transitions, and clearing active timers cleanly on interrupts.
- **Systems + Story Synergy:** Alongside gameplay engineering, I write interactive fiction and break down game mechanics and narrative design on **[cosmeta.tech](https://cosmeta.tech)**.

---

### 🎮 Featured Systems & Prototypes

| Project | Role & Architecture | Key Mechanics & Edge Cases Solved |
| :--- | :--- | :--- |
| **[DashStaminaHitStun](https://github.com/LEGENDGOD1/DashStaminaHitStun)** | **Gameplay Programmer (UE5 C++)** | Mutual-exclusion `ECombatState` machine (`Idle`, `Dashing`, `Attacking`, `Staggered`, `Recovering`), event-driven dash i-frames via `FTimerHandle`, and stamina-gated movement that prevents action/energy desync under hitstun. |
| **Etherion Combat & Cooldown System** | **Systems & UI Programmer (UE5 C++ / UMG)** | Modular combat and energy components with `TMap`-tracked world-clock cooldown timestamps (`GetTimeSeconds()`), action-lockout gating (`CanAct()`), and dynamic UMG cooldown HUD widgets. |

---

### 🛠️ Core Stack & Tools
<p align="left">
  <a href="https://unrealengine.com/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/kenangundogan/fontisto/036b7eca71aab1bef8e6a0518f7329f13ed62f6b/icons/svg/brand/unreal-engine.svg" alt="Unreal Engine 5" width="40" height="40"/>
  </a>
  <a href="https://isocpp.org/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/cplusplus/cplusplus-original.svg" alt="C++" width="40" height="40"/>
  </a>
  <a href="https://git-scm.com/" target="_blank" rel="noreferrer">
    <img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="Git" width="40" height="40"/>
  </a>
  <a href="https://www.cprogramming.com/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/c/c-original.svg" alt="C" width="40" height="40"/>
  </a>
  <a href="https://www.python.org/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" width="40" height="40"/>
  </a>
</p>

---

### 📊 Language Breakdown & Connect
<table>
  <tr>
    <td>
      <img src="https://github-readme-stats.vercel.app/api/top-langs?username=legendgod1&show_icons=true&locale=en&layout=compact&theme=tokyonight&v=6" alt="Top Languages" />
    </td>
    <td valign="top">
      <p><strong>Let's talk gameplay systems, combat feel, or game narrative:</strong></p>
      <ul>
        <li>🌐 <strong>Blog & Writing:</strong> <a href="https://cosmeta.tech">cosmeta.tech</a></li>
        <li>💼 <strong>LinkedIn:</strong> <a href="https://linkedin.com/in/ayush-rajpurohit">linkedin.com/in/ayush-rajpurohit</a></li>
        <li>📫 <strong>Email:</strong> <code>2403031461247@paruluniversity.ac.in</code></li>
      </ul>
    </td>
  </tr>
</table>
