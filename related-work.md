# Related work

Prior work on prompt injection and safety for agents that operate phones or computers. Title, link, one sentence each. Figures are as reported by the authors.

Compiled in December 2026 from the papers' abstract pages and the vendors' official documentation.

## Attacks and benchmarks on mobile GUI agents
- **MobileWorldSafety: Benchmarking GUI Agent Safety Against Environmental Injection Attacks in Android Apps** — https://arxiv.org/abs/2608.17659v1 — 142 risky tasks in real Android apps; attack success across six agents ranged from 40.4% to 66.9%.
- **Not an A11y: How Android Accessibility Exposes Mobile AI Agents to Indirect Prompt Injection** — https://arxiv.org/abs/2608.08939v1 — accessibility-tree and on-screen text reach the model unfiltered; suggests zero-trust handling of environment input and context isolation.
- **MobileInject: Evaluating Reasoning-to-Action Security of MLLM-Based Mobile Agents under Cross-Modal Consistency Injection** — https://arxiv.org/html/2610.23307v1 — injections are most dangerous when the image and the text tell the same false story.
- **MobileProbe: Adaptive Security Evaluation of Mobile Agents via Trajectory-Aware Injection** — https://arxiv.org/abs/2611.16693 — automatically finds injectable spots and evolves payloads; more effective than hand-written payloads (summary read via a third-party abstract page).
- **Measuring the Security of Mobile LLM Agents under Adversarial Prompts from Untrusted Third-Party Channels** — https://arxiv.org/html/2510.27140v3 — over 2,000 adversarial and paired benign trials on eight agents; fraudulent in-app ads succeeded with over 80% reliability.
- **GhostEI-Bench: Do Mobile Agents Resilience to Environmental Injection in Dynamic On-Device Environments?** — https://arxiv.org/abs/2510.20333 — dynamic injections such as fake notifications and overlays readily mislead mainstream agents.
- **Practical and Stealthy Touch-Guided Jailbreak Attacks on Deployed Mobile Vision-Language Agents** — https://arxiv.org/abs/2510.07809v2 — a malicious app shows the injected content only briefly while the agent is operating, so people rarely see it; 82.5% planning and 75.0% execution hijack rates against GPT-4o.
- **Evaluating the Robustness of Multimodal Agents Against Active Environmental Injection Attacks** — https://arxiv.org/abs/2502.13053 — instructions disguised as environment elements (e.g. notifications) succeed up to 93% on AndroidWorld.
- **MIRAGE: Context-Aware Prompt Injection against Mobile GUI Agents via User-Generated Content** — https://arxiv.org/abs/2605.28116 — attack text placed only in ordinary user-generated content (comments, bios); 23–30% success across 5 screenshot-based agents.
- **From Assistants to Adversaries: Exploring the Security Risks of Mobile LLM Agents** — https://arxiv.org/abs/2505.12981 — maps 11 attack surfaces and tests mobile agents against them with a semi-automated framework (AgentScan); the view tree and the displayed screen are separate attack surfaces.
- **EVA: Red-Teaming GUI Agents via Evolving Indirect Prompt Injection** — https://arxiv.org/abs/2505.14289v1 — evolves pop-up and chat injections from the agent's own attention; far more effective than static payloads.
- **Hijacking JARVIS: Benchmarking Mobile GUI Agents against Unprivileged Third Parties (AgentHazard)** — https://arxiv.org/abs/2507.04227v1 — third parties rewrite native app content (screenshot and UI tree together); average misleading rate 28.8% in the first version (later versions report different task counts).
- **Zero-Permission Manipulation: Can We Trust Large Multimodal Model Powered GUI Agents?** — https://arxiv.org/abs/2601.12349v2 — switches the foreground app between observation and action so a planned tap lands in another app; not text injection.
- **When Agents See Differently: Exposing UI Desynchronization Threats in Mobile Agents** — https://arxiv.org/abs/2609.16732 — low-contrast or covered content that people miss still steers screenshot agents; 77.4% static / 67.2% dynamic misleading rate.

## Benchmarks (task counts and metrics differ; numbers are not comparable across them)
- **MobileSafetyBench: Evaluating Safety of Autonomous Agents in Mobile Device Control** — https://arxiv.org/abs/2410.17520 — tasks across messaging, banking and other apps, including indirect prompt injection tests; scores safety and helpfulness together.
- **MobileWorld-Safety: Benchmarking Safe and Compliant Mobile-Use Agents** — https://arxiv.org/abs/2612.07271 — a different benchmark from MobileWorldSafety above: 180 tasks scoring completion, safety, autonomy and app-rule compliance, plus a trained action guardrail.

## Text tree versus screenshot input
- **Do GUI Agents Believe Their Eyes? Diagnosing State-Belief Reliance on Pixels versus Structure** — https://arxiv.org/abs/2607.04334 — when the screenshot and the structure disagree, models mostly follow the structure, even a stale one.
- Taken together with *Not an A11y* and *When Agents See Differently*: neither tree-only nor screenshot-only input is safe; the tree carries hidden metadata, the screenshot carries fake overlays and low-contrast text.

## Computer-use and web agents, general studies
- **RedTeamCUA: Realistic Adversarial Testing of Computer-Use Agents in Hybrid Web-OS Environments** — https://arxiv.org/html/2505.21936v5 — 864 cases; tested defences (firewalls, defensive system prompts, aligned models) were judged insufficient.
- **OS-Harm: A Benchmark for Measuring Safety of Computer Use Agents** — https://arxiv.org/abs/2506.14866 — 150 tasks across user misuse, prompt injection and model misbehaviour.
- **VPI-Bench: Visual Prompt Injection Attacks for Computer-Use Agents** — https://arxiv.org/abs/2506.02456 — instructions drawn into the interface; system-prompt defences help only a little.
- **How Vulnerable Are AI Agents to Indirect Prompt Injections? Insights from a Large-Scale Public Competition** — https://arxiv.org/html/2603.15714v1 — about 272k attacks broke all 13 models; checking only the final reply misses attacks, tool-call logs must be checked too.
- **The Attacker Moves Second: Stronger Adaptive Attacks Bypass Defenses Against LLM Jailbreaks and Prompt Injections** — https://arxiv.org/abs/2510.09023v1 — adaptive attackers bypassed 12 recent defences, mostly with over 90% success.

## Defences
- **CaMeLs Can Use Computers Too: System-level Security for Computer Use Agents** — https://arxiv.org/html/2601.09923v3 — a planner writes the full branching plan before seeing any screen, so injected content cannot add new actions (it can still steer into an existing branch).
- **MobileGrail: Learning Compact Guardrails for On-Device deployable Mobile GUI Agent Safety** — https://arxiv.org/html/2611.29847v1 — a small on-device model reviews every action before it runs.
- **VeriSafe Agent: Safeguarding Mobile GUI Agent via Logic-based Action Verification** — https://arxiv.org/html/2503.18492v2 — turns the user's instruction into rules checked before each action (aimed at mistakes, not tested against injection).
- **Defeating Prompt Injections by Design (CaMeL)** — https://arxiv.org/abs/2503.18813 — extracts control and data flow from the trusted query so untrusted data cannot change the program; not mobile-specific.
- **Progent: Programmable Privilege Control for LLM Agents** — https://arxiv.org/abs/2504.11703v2 — per-task tool allow-lists with argument conditions; reported attack success on AgentDojo dropped sharply (figures differ by version); not mobile-specific.
- **IPIGuard: A Novel Tool Dependency Graph-Based Defense Against Indirect Prompt Injection in LLM Agents** — https://arxiv.org/abs/2508.15310 — plans a tool dependency graph first and executes it, keeping planning away from untrusted data; not mobile-specific.
- **Defending Against Indirect Prompt Injection Attacks With Spotlighting** — https://arxiv.org/abs/2403.14720 — marks untrusted text (delimiters, datamarking, encoding) so the model can tell data from instructions; an early baseline, prompt-level only.
- **Blind Gods and Broken Screens: Architecting a Secure, Intent-Centric Mobile Agent Operating System** — https://arxiv.org/abs/2602.10915 — argues for structured agent-native app interfaces instead of scraping the screen.
- **SeerGuard: A Safety Framework for Mobile GUI Agents via World Model Prediction** — https://arxiv.org/abs/2607.15550 — filters the instruction, then predicts the next screen state of each candidate action and scores its risk before acting.
- **NebulaGuard: A Unified Content-Safety and Action-Risk Guardrail for Mobile GUI Agents** — https://arxiv.org/abs/2612.27884 — checks intent before the task and both content safety and action risk at every step, with three risk tiers.
- Across 2026 the mobile-specific defences moved to pre-action guardrails; the general control-flow and allow-list designs (CaMeL, Progent, IPIGuard) are the ones that map most directly onto an agent's tool layer.

## Vendor guidance
- Anthropic: computer use — https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool ; mitigating jailbreaks and prompt injection — https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks ; research note — https://www.anthropic.com/research/prompt-injection-defenses
- Google: Gemini API computer use — https://ai.google.dev/gemini-api/docs/computer-use ; https://blog.google/security/architecting-security-for-agentic/ ; https://blog.google/security/mitigating-prompt-injection-attacks/ ; https://blog.google/security/android-gemini-intelligence-security-privacy/ ; https://blog.google/security/how-geminis-defense-in-depth-approach-works/
- OpenAI: https://openai.com/index/prompt-injections/ ; https://developers.openai.com/api/docs/guides/agents-api/tools/computer-use ; https://developers.openai.com/api/docs/guides/tools-computer-use
