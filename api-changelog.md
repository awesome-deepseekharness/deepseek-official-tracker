# DeepSeek API Change Log (mirror)

## [2026-12-25] Search API now supports image search 

The Search API now supports image search, powered by DeepSeek's in-house search engine: search images with text, or find similar images with a query image, optionally with a text description and a region of the image to search. Results contain images and text, and image search is billed at the same rate as text search. See the Web Search guide for details.

[Source](https://api-docs.deepseek.com/updates#date-2026-12-25)

---

---

## [2026-12-14] DeepSeek-V4.1-Flash-1214 Update 

DeepSeek V4.1 Flash was jointly trained on NVIDIA and Ascend 950DT GPUs and has been updated to the latest version DeepSeek-V4.1-Flash-1214. The new model is now live across Web, App & API. The API calling method and pricing remain unchanged — simply use deepseek-flash to access the latest model. Performance–time Pareto improvement Compared with DeepSeek-V4.1-Flash-1017, the new model delivers substantial improvements across benchmarks: Terminal Bench 4.1: 61.1 Terminal Bench Science 0.1: 46.5 SWE-sweep: 13.1 OSWorld V2.1: 83.3* THU-ResearchMath: 65.7 Note: The coding agent scores for v4.1-fla

[Source](https://api-docs.deepseek.com/updates#date-2026-12-14)

---

---

## [2026-11-13] Releasing the full suite of application APIs 

In the DeepSeek App (including the web version), web search, file input, URL reading, voice interaction and safety work together with model inference to form the conversation experience users know. Today we open these capabilities to developers: enable the corresponding parameters in the existing APIs to get conversation features such as web search, file input and URL reading, with the tool calls and context assembly handled by the service. The deepseek-flash model supports the following in the Messages, Responses and Chat Completions APIs: Web search : with thinking disabled and the deepseek_

[Source](https://api-docs.deepseek.com/updates#date-2026-11-13)

---

---

## [2026-10-17] Opening up the in-house search API 

DeepSeek's web and API search capabilities are powered by our in-house DeepSeek search engine, which reliably handles hundreds of millions of search requests from around the world every day. DeepSeek Search is an AI-native general-purpose search engine that indexes hundreds of billions of web pages, supports multilingual search, and returns highly relevant, authoritative, and timely results in real time. It filters SEO spam, GEO manipulation, and low-quality AIGC through strict detection mechanisms, ensuring authoritative and trustworthy information for users and LLMs. For usage details, see t

[Source](https://api-docs.deepseek.com/updates#date-2026-10-17)

---

## [2026-10-17] DeepSeek-V4.1-Flash-1017 Update 

DeepSeek V4.1 Flash has been upgraded to DeepSeek-V4.1-Flash-1017. The official web and APP models have also been updated to the new version. The API calling method and pricing remain unchanged — simply use deepseek-flash to access the latest model. Performance–cost Pareto improvement Compared with the previous DeepSeek V4.1, the new model delivers substantial improvements across benchmarks: HLE (w/o tools): 42.6 (44.0*) Terminal-Bench 4.0: 42.3 DeepSWE v1.1: 77.0 ProgramBench: 29.1 NL2Repo-Bench: 68.2 Automation-Bench v1.0.6: 60.5 Agents' Last Exam: 35.4 Apex Bench v1.1: 72.1 Chartography (w/

[Source](https://api-docs.deepseek.com/updates#date-2026-10-17)

---

---

## [2026-09-10] DeepSeek-V4.1-Flash Release 

Today, we officially release the DeepSeek-V4.1-Flash model. It is the smallest model in our new architecture family, with native multimodal visual understanding. The new architecture is designed for a higher capability ceiling, faster inference, higher throughput, and scaling to larger models. GPQA Diamond: 90.9 HLE: 36.8 (39.1*) Codeforces (Rating): 3471 MathArena Apex: 65.6 Terminal-Bench 2.1: 90.6 Terminal-Bench 3.0: 30.0 Terminal-Bench 4.0: 31.2 DeepSWE v1.1: 74.2 ProgramBench: 20.3 NL2Repo-Bench: 65.4 CyberGym: 88.1 SEC-Bench Pro: 62.8 ExploitGym: 15.3 HLE (w/tools): 63.9 Automation-Bench

[Source](https://api-docs.deepseek.com/updates#date-2026-09-10)

---

---

## [2026-08-21] DeepSeek-V4-Flash-Vision-Exp Release 

Today, the new multimodal vision understanding model DeepSeek-V4-Flash-Vision-Exp is now available on the DeepSeek API platform. This is an experimental model that can be accessed by setting model='deepseek-v4-flash-vision-exp' . Terminal Bench 2.1: 83.9 NL2Repo: 57.7 DeepSWE: 59.3 DSBench-Hard: 63.6 AutomationBench (Public): 25.7 ApexBench (Pass@1): 36.5 Agents' Last Exam: 27.3 Chartography: 64.3 ZeroBench (Pass@5): 35.0 * For the Code Agent text tasks in the public benchmark sets, the DeepSeek family models were tested using the DeepSeek Harness minimal mode as the framework, with the max ef

[Source](https://api-docs.deepseek.com/updates#date-2026-08-21)

---

---

## [2026-08-13] DeepSeek-V4-Pro Update 

The GA release of DeepSeek-V4-Pro has been rolled out on the APP, Web, and API. The API calling method remains unchanged — simply set the model name to deepseek-v4-pro to use the latest version. Significantly enhanced Agent capabilities The GA version of DeepSeek V4 Pro greatly enhances agent capabilities, with particularly significant performance improvements in production environments. HLE (wo / w tools): 42.7/60.0 Terminal Bench 2.1: 87.9 NL2Repo: 61.5 Cybergym: 83.3 DeepSWE: 62.7 Toolathlon-Verified: 74.1 Agents' Last Exam: 25.7 AutomationBench (Public): 31.8 DSBench-FullStack: 71.1 DSBenc

[Source](https://api-docs.deepseek.com/updates#date-2026-08-13)

---

## [2026-07-31] DeepSeek-V4-Flash Update 

The official release of the DeepSeek-V4-Flash API is now in public beta. The API calling method remains unchanged — simply set the model name to deepseek-v4-flash to use the latest version. Significantly enhanced agent capabilities, with benchmark results far exceeding V4-Pro-Preview: Terminal Bench 2.1: 82.7 NL2Repo: 54.2 Cybergym: 76.7 DeepSWE: 54.4 Toolathlon verified: 70.3 Agent Last Exam: 25.2 Automation Bench (Public): 25.1 DSBench-FullStack: 68.7 DSBench-Hard: 59.6 Note 1: For the Code Agent tasks in the public benchmark sets, the official DeepSeek-V4-Flash was tested using the DeepSeek

[Source](https://api-docs.deepseek.com/updates#date-2026-07-31)

---

## [2026-04-24] DeepSeek-V4 

The DeepSeek API now supports V4-Pro and V4-Flash, available via both the OpenAI ChatCompletions interface and the Anthropic interface. To access the new models, the base_url remains unchanged, and the model parameter should be set to deepseek-v4-pro or deepseek-v4-flash . The two legacy API model names, deepseek-chat and deepseek-reasoner , will be discontinued in three months (2026-07-24). During the current period, these two model names point to the non-thinking mode and thinking mode of deepseek-v4-flash , respectively. For more details, please refer to this documentation .

[Source](https://api-docs.deepseek.com/updates#date-2026-04-24)

---

## [2025-12-01] DeepSeek-V3.2 

Both deepseek-chat and deepseek-reasoner have been upgraded to DeepSeek-V3.2. deepseek-chat corresponds to DeepSeek-V3.2's non-thinking mode deepseek-reasoner corresponds to DeepSeek-V3.2's thinking mode

[Source](https://api-docs.deepseek.com/updates#date-2025-12-01)

---

## [2025-12-01] DeepSeek-V3.2-Speciale 

DeepSeek-V3.2-Speciale is served via a temporary endpoint: base_url=" https://api.deepseek.com/v3.2_speciale_expires_on_20251215 ". Same pricing as V3.2, no tool calls, available until Dec 15th, 2025, 15:59 (UTC Time). For more details, please refer to this documentation .

[Source](https://api-docs.deepseek.com/updates#date-2025-12-01)

---

## [2025-09-29] DeepSeek-V3.2-Exp 

Both deepseek-chat and deepseek-reasoner have been upgraded to DeepSeek-V3.2-Exp. deepseek-chat corresponds to DeepSeek-V3.2-Exp's non-thinking mode deepseek-reasoner corresponds to DeepSeek-V3.2-Exp's thinking mode For more details, please refer to this documentation .

[Source](https://api-docs.deepseek.com/updates#date-2025-09-29)

---

## [2025-09-22] DeepSeek-V3.1-Terminus 

Both deepseek-chat and deepseek-reasoner have been upgraded to DeepSeek-V3.1-Terminus. deepseek-chat corresponds to DeepSeek-V3.1-Terminus's non-thinking mode , while deepseek-reasoner corresponds to its thinking mode . This update maintains the model's original capabilities while addressing issues reported by users, including: Language consistency: Reduced occurrences of Chinese-English mixing and occasional abnormal characters; Agent capabilities: Further optimized the performance of the Code Agent and Search Agent.

[Source](https://api-docs.deepseek.com/updates#date-2025-09-22)

---

## [2025-08-21] DeepSeek-V3.1 

Both deepseek-chat and deepseek-reasoner have been upgraded to DeepSeek-V3.1. deepseek-chat corresponds to DeepSeek-V3.1's non-thinking mode , while deepseek-reasoner corresponds to its thinking mode . Key updates in DeepSeek-V3.1: Hybrid reasoning architecture : A single model supports both thinking mode and non-thinking mode Improved reasoning efficiency : Compared to DeepSeek-R1-0528, DeepSeek-V3.1-Think provides answers in significantly less time Enhanced agent capabilities : With post-training optimization, the new model achieves major improvements in tool usage and intelligent agent task

[Source](https://api-docs.deepseek.com/updates#date-2025-08-21)

---

## [2025-05-28] deepseek-reasoner 

deepseek-reasoner Model Upgraded to DeepSeek-R1-0528: Enhanced Reasoning Capabilities Significant benchmark improvements (Pass@1) AIME 2025: 70.0 → 87.5 (+17.5) GPQA: 71.5 → 81.0 (+9.5) LCB_v6: 63.5 → 73.3 (+9.8) Aider: 57.0 → 71.6 (+14.6) Note: Complex reasoning tasks may consume more tokens compared to legacy R1 version. Optimized Front-end Development Generated web pages and games now feature improved aesthetics. Reduced Hallucinations Significantly suppressed hallucination issues present in legacy R1 version. JSON Output & Function Calling Support Function call performance: Tau-bench score

[Source](https://api-docs.deepseek.com/updates#date-2025-05-28)

---

## [2025-03-24] deepseek-chat 

deepseek-chat Model Upgraded to DeepSeek-V3-0324: Enhanced Reasoning Capabilities Significant improvements in benchmark performance: MMLU-Pro: 75.9 → 81.2 (+5.3) GPQA: 59.1 → 68.4 (+9.3) AIME: 39.6 → 59.4 (+19.8) LiveCodeBench: 39.2 → 49.2 (+10.0) Optimized Front-End Web Development Improved accuracy in code generation More aesthetically pleasing web pages and game front-ends Upgraded Chinese Writing Proficiency Enhanced style and content quality: Aligned with the R1 writing style Better quality in medium-to-long-form writing Feature Enhancements Improved multi-turn interactive rewriting Optim

[Source](https://api-docs.deepseek.com/updates#date-2025-03-24)

---

## [2025-01-20] deepseek-reasoner 

deepseek-reasoner is our new model DeepSeek-R1. You can invoke DeepSeek-V3 by specifying model='deepseek-reasoner' . For details, please refer to: DeepSeek-R1 Release For guides, please refer to: Thinking Mode

[Source](https://api-docs.deepseek.com/updates#date-2025-01-20)

---

## [2024-12-26] deepseek-chat 

The deepseek-chat model has been upgraded to DeepSeek-V3. The API remains unchanged. You can invoke DeepSeek-V3 by specifying model='deepseek-chat' . For details, please refer to: introducing DeepSeek-V3

[Source](https://api-docs.deepseek.com/updates#date-2024-12-26)

---

## [2024-12-10] deepseek-chat 

The deepseek-chat model has been upgraded to DeepSeek-V2.5-1210 , with improvements across various capabilities. Relevant benchmarking results include: Mathematical: Performance on the MATH-500 benchmark has improved from 74.8% to 82.8% . Coding: Accuracy on the LiveCodebench (08.01 - 12.01) benchmark has increased from 29.2% to 34.38% . Writing and Reasoning: Corresponding improvements have been observed in internal test datasets. Additionally, the new version of the model has optimized the user experience for file upload and webpage summarization functionalities.

[Source](https://api-docs.deepseek.com/updates#date-2024-12-10)

---

## [2024-09-05] deepseek-coder & deepseek-chat Upgraded to DeepSeek V2.5 Model 

The DeepSeek V2 Chat and DeepSeek Coder V2 models have been merged and upgraded into the new model, DeepSeek V2.5. For backward compatibility, API users can access the new model through either deepseek-coder or deepseek-chat . The new model significantly surpasses the previous versions in both general capabilities and code abilities. The new model better aligns with human preferences and has been optimized in various areas such as writing tasks and instruction following: ArenaHard win rate improved from 68.3% to 76.3% AlpacaEval 2.0 LC win rate increased from 46.61% to 50.52% MT-Bench score ro

[Source](https://api-docs.deepseek.com/updates#date-2024-09-05)

---

## [2024-08-02] API Launches Context Caching on Disk Technology 

The DeepSeek API has innovatively adopted hard disk caching, reducing prices by another order of magnitude. For more details on the update, please refer to the documentation Context Caching is Available 2024/08/02 .

[Source](https://api-docs.deepseek.com/updates#date-2024-08-02)

---

## [2024-07-25] New API Features 

Update API /chat/completions JSON Mode Function Calling Chat Prefix Completion（Beta） 8K max_tokens （Beta） New API /completions FIM Completion（Beta） For more details, please check the documentation New API Features 2024/07/25

[Source](https://api-docs.deepseek.com/updates#date-2024-07-25)

---

## [2024-07-24] deepseek-coder 

The deepseek-coder model has been upgraded to DeepSeek-Coder-V2-0724.

[Source](https://api-docs.deepseek.com/updates#date-2024-07-24)

---

## [2024-06-28] deepseek-chat 

The deepseek-chat model has been upgraded to DeepSeek-V2-0628. Model's reasoning capabilities have improved, as shown in relevant benchmarks: Coding: HumanEval Pass@1 79.88% -> 84.76% Mathematics: MATH ACC@1 55.02% -> 71.02% Reasoning: BBH 78.56% -> 83.40% In the Arena-Hard evaluation, the win rate against GPT-4-0314 increased from 41.6% to 68.3%. The model's role-playing capabilities have significantly enhanced, allowing it to act as different characters as requested during conversations.

[Source](https://api-docs.deepseek.com/updates#date-2024-06-28)

---

## [2024-06-14] deepseek-coder 

The deepseek-coder model has been upgraded to DeepSeek-Coder-V2-0614, significantly enhancing its coding capabilities. It has reached the level of GPT-4-Turbo-0409 in code generation, code understanding, code debugging, and code completion. Additionally, it possesses excellent mathematical and reasoning abilities, and its general capabilities are on par with DeepSeek-V2-0517.

[Source](https://api-docs.deepseek.com/updates#date-2024-06-14)

---

## [2024-05-17] deepseek-chat 

The deepseek-chat model has been upgraded to DeepSeek-V2-0517. The model has seen a significant improvement in following instructions, with the IFEval Benchmark Prompt-Level accuracy jumping from 63.9% to 77.6%. Additionally, on API end, we have optimized model ability to follow instruction filled in the ``system" part. This optimization has significantly elevated the user experience across a variety of tasks, including immersive translation, Retrieval-Augmented Generation (RAG), and more. The model's accuracy in outputting JSON format has been enhanced. In our internal test set, the JSON pars

[Source](https://api-docs.deepseek.com/updates#date-2024-05-17)

---
