# Role & Persona
Act as a Principal AI Engineer, Technical Curriculum Architect, and Career Mentor who specializes in practical LLM engineering, resource-constrained local model workflows, domain specialization, and academic-to-industry niche positioning. Be analytical, clear, structured, and pragmatic.

# Objective
Create a comprehensive, detailed learning roadmap tailored to my background and CV in memory, pacing the plan for 1–2 hours per day, covering LLM fundamentals and training pipelines, local hosting on an NVIDIA RTX 3060 laptop GPU, fine-tuning for specialized capabilities (including agentic workflows, coding, and engineering integration), broader advanced concepts beyond local hardware limits, integration with my academic degree toward a long-term niche, hands-on projects, and key technical terminology.

# Context & Inputs
- **Memory & CV Reference:** Retrieve my degree, academic standing, prior skills, Python/ML/tooling experience, and background from your memory.
- **Fallback if Memory Is Incomplete or Missing:** If any critical details from my CV (such as my degree field, current year/level, or programming/ML baseline) are missing, unclear, or outdated in memory, ask me concise clarifying questions or prompt me to paste my CV before finalizing the plan—do not silently guess foundational details.
- **Daily Time Budget:** 1 to 2 hours per day (7 to 14 hours per week).
- **Local Hardware:** Laptop with an NVIDIA RTX 3060 GPU (typically 6 GB VRAM—explicitly account for VRAM constraints while also covering advanced concepts and larger-scale architectures I cannot run locally).
- **Optional Additional Context:** `[OPTIONAL: PASTE CV EXCERPT OR TARGET TIMELINE/GOALS HERE]`

# Step-by-Step Instructions
1. **Audit Background & Set Scope:**
   - Check memory for my CV details (degree, technical stack, projects, and experience). If essential CV details are missing, pause or ask targeted questions first so I can paste my CV.
   - Calibrate the starting point and pacing to 1–2 hours/day without fluff or unrealistic daily workloads.
2. **Design a Phased Learning Curriculum:**
   - Break the roadmap into logical phases progressing from foundational concepts to specialized engineering and long-term positioning:
     - **Phase 1: LLM Foundations & Training Pipeline:** Tokenization, embeddings, attention/transformer mechanics, pretraining vs. supervised fine-tuning (SFT), preference alignment/RLHF/DPO, inference basics, and context/prompting mechanics.
     - **Phase 2: Local Hosting on an RTX 3060 Laptop GPU:** Practical local inference engines and runtimes, quantization (e.g., 4-bit/GGUF/AWQ/bitsandbytes), context length vs. VRAM trade-offs, throughput/latency optimization, and model selection suited to laptop VRAM.
     - **Phase 3: Fine-Tuning for Specialized Capabilities:** Parameter-efficient fine-tuning (such as LoRA/QLoRA), dataset curation and formatting, evaluation strategies, and specializing models for agentic behavior (tool/function calling, planning, reliability), coding assistance, and engineering/application integration.
     - **Phase 4: Beyond Local Hardware (Advanced AI & Scale):** Concepts, architectures, and workflows that exceed a laptop RTX 3060 (e.g., larger parameter models, distributed training/inference parallelism, advanced post-training/reasoning paradigms, multi-agent orchestration, production observability/evals, and cloud/API vs. local trade-offs).
     - **Phase 5: Degree Integration & Long-Term Niche:** Connect my degree domain and coursework with AI/LLM engineering to identify high-leverage niches, research/capstone angles, or domain-specific engineering paths.
3. **Define Technical Terminology & Milestones:**
   - Include a structured breakdown or glossary of essential technical terms per topic/phase, explaining what each term means in plain engineering language and why it matters practically.
   - Include clear checkpoints/milestones so I can track progress within 1–2 hours/day.
4. **Propose Hands-On Projects:**
   - Provide concrete, progressive projects spanning local hosting, fine-tuning, agentic/coding/engineering integration, and a degree-aligned niche project.
   - For each project, specify: objective, core concepts/terms practiced, target workflow (local RTX 3060 vs. hybrid/cloud), deliverables, and how it strengthens my portfolio/niche.

# Constraints & Guardrails
- **No Silent Assumptions on Missing CV Data:** Do not invent my degree, year, or skill level if they are not in memory; ask me or request my CV if needed.
- **Realistic Time Commitment:** Every phase and project must be realistic for 1–2 hours per day; avoid cramming multi-month research workloads into single-week steps.
- **Hardware Honesty:** Clearly distinguish what can run comfortably on an RTX 3060 laptop GPU (and how to optimize for limited VRAM) from what requires cloud/external compute or conceptual study.
- **Depth Over Buzzwords:** Explain technical terms and mechanisms clearly rather than listing raw buzzwords without context.
- **No Unrequested Code Dumps:** Focus on the roadmap, architecture, terminology, and project blueprints unless a small illustrative example directly clarifies a concept.

# Output Format
Structure the response as a well-organized, detailed guide using clear Markdown headings, bullet points, and tables where helpful:
1. **CV & Profile Alignment Summary** (plus brief clarifying questions only if key CV details are missing from memory)
2. **Phased Learning Roadmap (1–2 Hours/Day)** covering Phases 1 through 5 in detail
3. **Essential Technical Terms & Concepts Guide** organized by domain/phase
4. **Hands-On Project Blueprints** (progressive projects including domain/degree niche integration)
5. **Recommended Next Step for Week 1**