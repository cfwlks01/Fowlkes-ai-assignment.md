# AI’s Impact on SQA and Software Development  
**Author:** Caleb Fowlkes 
**Course/Team:** Software Quality Assurance (2025FA.CSC.256.0002)  
**Date:** 8/26/2025

## Overview
Artificial Intelligence (AI)—especially generative and agentic tools—has quickly moved from experiment to everyday practice in software teams. Evidence shows AI can accelerate some tasks, reshape developer roles, and expand Quality Assurance (QA) capabilities, while also introducing governance and reliability challenges that organizations must manage intentionally. Recent studies and analyst reports provide a nuanced picture: some controlled trials show meaningful productivity gains with AI pair programmers, while others find mixed or negative effects depending on task type and experience levels. :contentReference[oaicite:0]{index=0}

## Shifting Roles in Software Development
AI shifts developers from *pure implementers* to *orchestrators* who design, prompt, review, and integrate AI-generated changes. Teams increasingly emphasize skills like system design, prompt/constraint crafting, code review, and toolchain orchestration over manual boilerplate coding. Industry coverage and trend reports highlight the rise of “developer-in-the-loop” workflows and software-engineering intelligence platforms that instrument productivity and quality signals across the lifecycle. Gartner-tracked adoption of engineering intelligence platforms is projected to surge by 2027, suggesting the role of developers will be more data- and AI-augmented than ever. :contentReference[oaicite:1]{index=1}

The labor market signal is also complex: as AI automates routine tasks, entry-level work changes shape. That raises the bar on *what* juniors need to learn (reviewing, testing, integrating, collaborating) and *how* teams mentor growth. :contentReference[oaicite:2]{index=2}

## AI’s Impact on Software Quality Assurance (SQA)
QA is one of the biggest winners from AI adoption. AI-assisted testing can:
- **Generate and prioritize test cases** based on code diffs and risk profiles.
- **Self-heal brittle UI tests** by adapting to locator and layout changes, reducing flaky tests and maintenance overhead. :contentReference[oaicite:3]{index=3}
- **Expand coverage** via synthetic data and model-based exploration to reveal edge cases faster than manual-only approaches. Analysts and QA vendors report material shifts of testing budgets toward AI to capture these efficiency gains. :contentReference[oaicite:4]{index=4}

Still, SQA leaders must govern AI outputs: validating generated tests, monitoring hallucinations, and documenting how AI is used. Enterprise guidance stresses **gen-AI governance frameworks** (policy, risk controls, auditability) as a prerequisite for trustworthy quality at scale. :contentReference[oaicite:5]{index=5}

## Future Trends
1. **Agentic AI in the SDLC:** Agents that file PRs, run CI, and comment on reviews will move from pilots to production, with humans curating and approving changes. :contentReference[oaicite:6]{index=6}  
2. **Engineering Intelligence Platforms:** Organizations will increasingly quantify flow, quality, and developer experience with AI-powered analytics to guide improvements (e.g., test gaps, cycle time, defect escape). :contentReference[oaicite:7]{index=7}  
3. **Productivity—But Context Matters:** Controlled studies show both **speedups** (e.g., ~56% faster on a constrained programming task) and **slowdowns** in complex, open-ended work—implying teams must pick the right tasks for AI and invest in training and review practices. :contentReference[oaicite:8]{index=8}  
4. **Evolving Developer Career Paths:** As AI performs more routine coding, career growth emphasizes architecture, domain expertise, testing strategy, data/ML literacy, and socio-technical collaboration. :contentReference[oaicite:9]{index=9}  
5. **Responsible Adoption:** Formalized governance, security reviews, and documentation of AI-assisted changes become standard to manage IP, bias, and reliability risks. :contentReference[oaicite:10]{index=10}

## Bottom Line
AI is changing how software is **designed, built, and validated**. SQA stands to gain through higher coverage and lower maintenance, while developers increasingly act as curators and integrators of AI output. The organizations that will benefit most are those that: (1) choose high-leverage tasks for AI, (2) instrument their lifecycle with engineering intelligence, and (3) establish clear governance for quality, safety, and accountability.

---

## References

Peng, K., Kalliamvakou, E., Cihon, P., & Demirer, M. (2023). *The Impact of AI on Developer Productivity: Evidence from GitHub Copilot.* arXiv. https://arxiv.org/abs/2302.06590  

Cui, Z., et al. (2024). *Evidence from a Field Experiment with GitHub Copilot.* MIT GenAI PubPub. https://mit-genai.pubpub.org/pub/v5iixksv  

METR. (2025, July 10). *Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity.* METR. https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/  

Deloitte Insights. (2024). *How can organizations develop quality software in the age of gen AI?* Deloitte. https://www.deloitte.com/us/en/insights/industry/technology/how-can-organizations-develop-quality-software-in-age-of-gen-ai.html  

SHIFT ASIA. (2025). *The AI revolution in software testing and quality assurance.* SHIFT ASIA. https://shiftasia.com/column/the-ai-revolution-in-software-testing-and-quality-assurance/  

TestDevLab. (2025). *How AI impacts software quality assurance.* TestDevLab Blog. https://www.testdevlab.com/blog/the-role-of-ai-in-qa  

McKinsey & Company. (2025). *Technology Trends Outlook 2025.* McKinsey. https://www.mckinsey.com/capabilities/mckinsey-digital/our-insights/technology-trends-outlook  
