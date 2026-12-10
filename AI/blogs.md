# AI Blogs

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)

- [https://www.pinecone.io/learn/vector-database/](https://www.pinecone.io/learn/vector-database/)

- [The last six months in LLMs in five minutes](https://simonwillison.net/2026/May/19/5-minute-llms/)

- [Context engineering with Dex Horthy](https://newsletter.pragmaticengineer.com/p/context-engineering-with-dex-horthy)

- [Pi’s Minimalism Is Its Advantage](https://earendil.com/posts/pi-autoresearch-and-databricks/)

- [The AI Agents Stack (2026 Edition)](https://www.oreilly.com/radar/the-ai-agents-stack-2026-edition/)
    -  We defined an agent as the think-act-observe cycle: The model reasons about a task, takes an action (calls a tool, writes to memory), observes the result, and loops until the task is done. That loop is the atomic unit. Everything in this issue is infrastructure that makes that loop work reliably, at scale, in production.
    - **Layer 1: Models and inference**: How you run the model that powers your agent: call an API, use a managed open weight provider, or self-host.
    - **Layer 2: Protocols and tools**: How your agent calls external tools and APIs: through MCP servers, browser automation, or agent-to-agent protocols.
    - **Layer 3: Memory and knowledge**: How your agent stores and retrieves what it knows: in-context state, vector search, or persistent memory across sessions. “Context engineering” replaced “prompt engineering” as the core discipline. Instead of writing a better prompt, you architect what information the agent sees on every call. The honest take: Most teams overcomplicate memory. Start with conversation history in Postgres and a structured system prompt. Add vector search when your history exceeds context limits. Add agentic memory management only when your agent needs to learn across sessions. The prototype-to-production gap is large. Demo memory works because context windows are big enough. Production memory breaks when conversations get long and your agent starts forgetting the important parts.
    - **Layer 4: Frameworks and SDKs**: Every major AI lab now ships its own agent SDK. OpenAI has the Agents SDK (evolved from Swarm). Google released ADK. Microsoft has Semantic Kernel and AutoGen. Hugging Face built smolagents. Two years ago, LangChain was the only game. Now you pick between three camps: provider SDKs that are fast to start but locked to one model, graph-based frameworks like LangGraph that are portable but require more setup, or no framework at all. That choice didn’t exist in 2024. Provider SDKs manage state for you. LangGraph makes you define every state transition explicitly. Build-it-yourself means you roll your own. Lock-in risk is the highest in the stack. Your orchestration code doesn’t port. A LangGraph agent rewritten for CrewAI is a new codebase. Provider SDKs are worse because you’re locked to one model too. The prototype-to-production gap is large. Demo works because nothing goes wrong. Production means handling tool failures, retries, timeouts, and humans who need to approve before the agent acts.
    - **Layer 5: Eval and observability** : How you measure whether your agent is doing its job: tracing runs, scoring outputs, and catching regressions before users do. State management matters here because your agent runs 12 steps, step 3 picked the wrong tool, and steps 4–12 were doomed from there. If your eval only checks the final output, you’ll never know why. Lock-in risk is moderate. Most tools export OpenTelemetry traces, so switching observability providers is doable, but switching eval frameworks means rebuilding your test suites. The prototype-to-production gap is the biggest of any layer. Most prototypes have zero eval. You don’t feel the pain until production users find the failures for you.
    - **Layer 6: Guardrails and safety**: How you stop your agent from doing things it shouldn’t: filtering inputs, authorizing tool calls, and validating outputs. Guardrails now means authorizing tool calls, enforcing rate limits, and validating what the agent actually did. Guardrails need to know what the agent is doing right now to decide what it shouldn’t do next. That means tracking agent state in real time. Lock-in risk is low because most guardrails are custom policy code you write yourself. NeMo Guardrails is the closest thing to a framework, but you’ll still write most rules from scratch. The prototype-to-production gap is effectively infinite. Your demo has no guardrails because nobody’s trying to break it. Production will.

- [Building Production-Ready AI Agents in 2026](https://mlflow.org/articles/building-production-ready-ai-agents-in-2026/)
    - The set of strategies for curating and maintaining the optimal set of tokens (information) during LLM inference, including all the other information that may land there outside of the prompts
    - Context Engineering vs. Prompt Engineering
    - You still need to know how to write system instructions that don't contradict themselves. But once your agent has tools, memory, and a retrieval layer, the act of writing a good prompt is a tiny fraction of the work.
    - Prompt engineering is essential for one-off tasks, but context engineering is what matters for complex tasks and agent systems that maintain conversation history and pull in external data across many turns.
    - The context engineering system comes down to four questions:
        - What do we fetch?
        - When do we fetch it?
        - How do we compress it?
        - When do we throw it away?
    - The four pillars of Context engineering
        - Instructions / System Prompt
        - Retrieval
        - Memory
        - Tools
    - Context Engineering for AI Coding Agents
    - Common Failure Modes (and How to Avoid Them)
        - Context Overload, Context Distraction, and Context Confusion
        - Stale or Irrelevant Retrieval
        - Lost in the Middle: The headline finding is that model performance "is often highest when relevant information occurs at the beginning or end of the input context, and significantly degrades when models must access relevant information in the middle of long contexts, even for explicitly long-context models."
    - Tools and Frameworks for Context Engineering
        - Vector Databases
        - Orchestration
        - Code Intelligence
    
- [Agent observability powers agent evaluation](https://www.langchain.com/blog/agent-observability-powers-agent-evaluation)
    - You can't build reliable agents without understanding how they reason, and you can't validate improvements without systematic evaluation. This article explains the primitives for agent observability, how to evaluate agents at different granularities, and how production traces become the foundation for continuous improvement.
    - Agent engineering is an iterative process, and tracing + evaluation are how you close the loop
    - You don't know what your agents will do until you actually run them — which means agent observability is different and more important than software observability
    - Agents often do complex, open-ended tasks, which means evaluating them is different than evaluating software
    - Because traces document where agent behavior emerges, they power evaluation in a multitude of ways
    - Agent evaluation ≠ software evaluation
    - Agent observability ≠ software observability
    -  Traditional software testing relies on deterministic assertions: write tests that check output == expected_output, verify they pass, then ship. Online evaluation (A/B tests, product analytics) measures business impact separately. Evaluating agents differ from evaluating software in a few key ways:
        - You're testing reasoning, not code paths
        - Production becomes your primary teacher
            - With agents, production plays a different role. Because every natural language input is unique, you can't anticipate how users will phrase requests or what edge cases exist. Production traces reveal failure modes you couldn't have predicted and help you understand what "correct behavior" actually looks like for real user interactions. This shifts how you think about evaluation: production isn't just where you catch missed bugs. It's where you discover what to test for offline. Production traces become test cases, and your evaluation suite grows continuously from real-world examples, not just engineered scenarios.
    - The primitives of agent observability:
        - Runs: A single execution step (one LLM call with its input/output)
        - Traces: A complete agent execution showing all runs and their relationships
        - Threads: Multi-turn conversations grouping multiple traces over time
    - Runs: capturing what the LLM did at a single step
    - Traces: capturing trajectories
    - Threads: multi-turn conversation context
    - Agent traces are massive. While a typical distributed trace might be a few hundred bytes, agent traces can be orders of magnitude larger. For complex, long-running agents, traces can reach hundreds of megabytes. This context is necessary for debugging and evaluating the agent's reasoning.
    - How to choose what granularity to evaluate your agent at
        - It’s often easiest to come up with inputs for trace-level evals (full-turn)
        - It’s easiest to fully automate the scoring of run-level evals (single-step)
        - Thread-level evals are hard to implement effectively (multi-turn)
    - When to evaluate an agent
        - Offline evaluation
        - Online evaluation
        - Ad-hoc evaluation
    - The key shift: offline evaluation is necessary but not sufficient. Evaluating your agents in production is important because you can't anticipate all the ways users will interact with your agent.
    - How agent observability powers agent evaluation
        - Traces → manual debugging
        - Traces → offline evaluation datasets
        - Traces → online evaluation
        - Traces → ad-hoc insights
    - Now that we're debugging non-deterministic reasoning across long-running, stateful processes, these practices converge. You need reasoning traces to evaluate agent behavior, and you need systematic evaluation to make sense of traces.



- [Context Engineering: A Practical Guide for AI Agents (2026)](https://sourcegraph.com/blog/context-engineering)
    - Context engineering is the practice of deliberately designing what a large language model sees on every inference call.
    - If prompt engineering is about a sentence, context engineering is about the whole pipeline that produces that sentence and everything around it.
    - Think about a coding agent asked to fix a Kubernetes bug. It usually doesn't fail because the underlying frontier model can't reason. It fails because grep on a million-line monorepo returns 4,000 hits, the agent burns its window reading irrelevant information, and the actual cause never enters the context window. Good context engineering is the work of making sure it does.
    - The Four Pillars of Context Engineering
        - Instructions / System Prompt
        - Retrieval
        - Memory
        - Tools
            - If a human engineer can't definitively say which tool should be used in a given situation, an AI agent can't be expected to do better." The right number of available tools is almost always smaller than what teams ship in their first version, and input parameters should be unambiguous.
    - How Context Engineering Works in Practice
        - Context Assembly
        - Token Budget Management
    - Context Engineering for AI Coding Agents
        - With our Sourcegraph 7.0 release in February 2026, we moved forward with the notion that our code intelligence platform is "the shared intelligence layer for both developers and AI agents." The underlying observation is that AI systems struggle on enterprise codebases for the same reasons humans do: cross-repo dependencies, historical decisions buried in old commits, and architectural patterns that aren't documented anywhere readable. Solving those problems for agents looks a lot like solving them for engineers.
    - Common Failure Modes (and How to Avoid Them)
        - Context Overload, Context Distraction, and Context Confusion
        - Stale or Irrelevant Retrieval
        - Lost in the Middle: The headline finding is that model performance "is often highest when relevant information occurs at the beginning or end of the input context, and significantly degrades when models must access relevant information in the middle of long contexts, even for explicitly long-context models." 
    - Tools and Frameworks for Context Engineering
        - Vector Databases
        - Orchestration
        - Code Intelligence
        - On the memory side, a handful of frameworks have emerged for agents that need to carry state across sessions. mem0 and Letta are two of the more visible ones. Most production teams still build their own thin memory layer over a key-value store, plus a summarization pass, because requirements vary widely across applications.
    - Prompt engineering taught us how to talk to a single LLM call. Context engineering teaches us how to build the system around it. For any team that's tried to ship an agent past the prototype stage, the discipline isn't optional anymore. The model is no longer the only bottleneck; the pipeline that feeds it matters just as much.



- [In-House LLM Serving at Netflix](https://netflixtechblog.com/in-house-llm-serving-at-netflix-a5a8e799ea2c)
    - Architecture Overview
    - Design Decisions and Implementation
        - vLLM as the Paved-Path Engine
            - Loads custom model architectures without a multi-step compilation pipeline — faster iteration on non-standard models.
            - Extensibility hooks for custom decoding logic — necessary for the constrained-decoding work described later.
            - Debuggability — easier to inspect failures and intermediate state than with a compiled engine in earlier TensorRT-LLM
            - Familiarity — many ML practitioners were already using vLLM in research, which cut the research-to-production handoff cost.
        - Integrating vLLM into Triton
        - Operational hardening
        - Wrap up


- [How we make AI coding more cost efficient without sacrificing task quality](https://github.blog/ai-and-ml/github-copilot/how-we-make-ai-coding-more-cost-efficient-without-sacrificing-task-quality/#h-five-lessons-for-building-efficient-ai-coding-agents)
    - Output quality is important when working with AI coding agents, but true efficiency comes from getting work done quickly, efficiently, and with the right context.
    - A concise tool response can sometimes require additional calls or work if it leaves out information the agent needs, ultimately making the task slower and more expensive.
    - That’s why we want to optimize for the outcome rather than the tool call. This post examines four changes in GitHub Copilot that put that principle into practice:
        - Preserve useful context while reducing repetitive output.
        - Remove formatting that adds no value to the task.
        - Shorten instructions without changing useful behavior.
        - Deliver completed background work without an extra retrieval step.
    - The local metric trap
        - It’s common to shorten the output from each tool call as a way to reduce agent costs. RTK (Rust Token Killer) is a utility that shortens shell output before an agent reads it. We evaluated its effect on GitHub Copilot using our agentic coding benchmarks.
    - Compress noise, preserve useful information
        - Preserve source-like and arbitrary output. Commands such as cat, git diff, git show, and arbitrary scripts are returned unchanged
        - Reorganize search results without dropping content. Matches and file lists from tools such as grep can be grouped more efficiently while retaining every result.
        - Compress repetitive noise selectively. Install, build, test, and progress output is compressed only when the savings are substantial.
    - Remove formatting before removing information
    - Compress prompts without compressing intent
        - Prompts carry instructions that shape how an agent works, and they are sent to the model on every turn. Shortening them only improves efficiency if the agent keeps the behaviors developers depend on.
        -  In GitHub Copilot, the task tool launches specialized agents for parallel work. Its guidance had accumulated across tool descriptions, schemas, agent definitions, system instructions, and companion tools.
    - Deliver completed background work without an extra retrieval turn
        - Before this change, each completed task required one model call to request its result and another to process it. For the shell command and sub-agent shown above, that meant four model calls before work could continue.
        - Now, the harness batches both completions and supplies their results together, so a single model call can process both. Removing those retrieval detours also avoids carrying the full session context through unnecessary calls.
        - By delivering completed results directly, without compressing, summarizing, or withholding anything, the harness reduced average token-related usage, as measured in AI Credits, by about 2.3%.
    - Measure changes in context
        - A change that saves tokens in one Copilot workflow can increase costs in another.
        - For example, a tighter set of file-tool instructions was inspired by positive results in Copilot code review. In a Copilot CLI online experiment, it increased cost, so we did not ship it.
    - Five lessons for building efficient AI coding agents
        - Optimize the completed task, not the tool call: Shorter output is not cheaper if the agent spends more turns recovering what was removed
        - Optimize orchestration, not just model output: Eliminate model turns that perform work the harness can complete deterministically.
        - Compress by what the output represents: Preserve exact content, prefer lossless transformations, and measure how often agents use the recovery path.
        - Prompt rewrites sometimes have unintended consequences: Validate that intended behavior is preserved.
        - Evidence is local to the workload: Re-evaluate changes in offline benchmarks, online experiments, and every product surface where they ship


- [Agent Evaluation Readiness Checklist](https://www.langchain.com/blog/agent-evaluation-readiness-checklist)
    - Choose your evaluation level
        - Single-step evals
        - Full-turn evals
            - This is where most teams should start. Grade a full trace across three dimensions:
                - Final response: Is the output correct and useful
                - Trajectory: Did the agent take a reasonable path? (Not necessarily the exact path you expected, just a valid one)
                - State changes: Did the agent create the right artifacts? (files written, database updated, meeting scheduled, etc.)
        - Multi-turn evals
    - Start with trace-level (full-turn) evals, then layer in run-level and thread-level as needed
    - Dataset construction
    - Ensure every task is unambiguous, with a reference solution that proves it's solvableEnsure every task is unambiguous, with a reference solution that proves it's solvable
    - Test both positive cases (behavior should occur) and negative cases (behavior should not occur)
    - Ensure dataset structure matches your chosen evaluation level
    - Tailor datasets to your agent type (coding, conversational, research)
    - Generate seed examples if you lack production data
    - Source from dogfooding errors, adapted external benchmarks, and hand-written behavior tests
        -  Dogfood your agent daily and turn every error into an eval. This is different from production monitoring; it's your team intentionally stress-testing the agent across real workflows.
        - Pull and adapt tasks from external benchmarks like Terminal Bench or BFCL. Don't run full benchmarks in aggregate; cherry-pick tasks that test capabilities you care about and adapt them for your agent.
        - Write focused tests by hand for specific behaviors you think are important, like “does the agent parallelize tool calls?” or “does it ask clarifying questions for vague requests?”
    - Grader design
        - Select specialized graders per evaluation dimension
        - Distinguish guardrails from evaluators
        - Prefer binary pass/fail over numeric scales
        - Calibrate LLM-as-a-Judge graders to human preferences
        - Grade the outcome, not the exact path, and build in partial credit for incremental progress
        - Use custom evaluators derived from your error analysis, not generic off-the-shelf metrics
    - Running & iterating
        - Distinguish between offline, online, and ad-hoc evaluation and use all three
        - Run multiple trials per task to account for non-determinism
        - Tag evals by capability category, document what each measures, and track efficiency metrics alongside quality
        - Manually review traces for failed evaluations to verify grader fairness
        - Ensure each trial runs in a clean, isolated environment with no shared state
            - Coding agents: Fresh containers or VMs per trial
            - API-calling agents: Staging environments or mock services
            - Database agents: Snapshot and restore between trials
        - Recognize when pass rates plateau and evolve your test suite accordingly
        - Only keep evals that directly measure a production behavior you care about
        - Invest in tool interface design and testing, not just prompt optimization
        - Distinguish between task failures (agent got it wrong) and evaluation failures (grader got it wrong)
    - Production readiness
        - Promote capability evals with consistently high pass rates into your regression suite
        - Integrate regression evals into your CI/CD pipeline with automated quality gates
        - Set up online evaluations for production traffic
        - Capture user feedback
        - Schedule regular manual exploration of production traces beyond automated checks
        - Version your prompts and tool definitions
        - Ensure production failures feed back into datasets, error analysis, and eval improvements


- [Evaluating Skills](https://www.langchain.com/blog/evaluating-skills)
    - In practice, skills can be thought of as prompts that are dynamically loaded when the agent needs them. Like any prompt, they can impact agent behavior in unexpected ways. Consequently, skills need to be tested, just like you would your LLM prompts. Which skills improve coding agent performance? Which content changes resulted in the most improvement?
    - The Basic Evaluation Pipeline
        - Define tasks you want Claude Code to successfully complete
        - Define skills that help with the tasks
        - Run Claude Code on the tasks without skills
        - Run Claude Code on the tasks with skills
        - Compare performance and iterate on your skill
    - Step 1: Set Up a Clean Testing Environment
    - Step 2: Define the Tasks
        - Create Constrained Tasks
        - Pair Tasks with Clear Metrics
        - Don’t Overindex on Difficulty
    - Step 3: Define the Skills
        - Make Skills Modular
        - Leverage AGENTS.md and CLAUDE.md
        - Balance Content Across Skills
    - Step 4: Run and Compare Performance

- [Why Ramp built its own in-house coding agent, Inspect](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect?utm_source=substack&utm_medium=email)
    -  What is Inspect?
    - Rapid adoption when background agent released
    - Why build your own background coding agent?
    - How Ramp uses Inspect
    - 

- [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/engineering/managed-agents)
    - The solution we arrived at was to decouple what we thought of as the “brain” (Claude and its harness) from both the “hands” (sandboxes and tools that perform actions) and the “session” (the log of session events). Each became an interface that made few assumptions about the others, and each could fail or be replaced independently.
    - Decoupling the brain from the hands meant the harness no longer lived inside the container. It called the container the way it called any other tool: execute(name, input) → string. The container became cattle. If the container died, the harness caught the failure as a tool-call error and passed it back to Claude. If Claude decided to retry, a new container could be reinitialized with a standard recipe: provision({resources}). We no longer had to nurse failed containers back to health.
    - Many brains. Decoupling the brain from the hands solved one of our earliest customer complaints. When teams wanted Claude to work against resources in their own VPC, the only path was to peer their network with ours, because the container holding the harness assumed every resource sat next to it. Once the harness was no longer in the container, that assumption went away. The same change had a performance payoff. When we initially put the brain in a container, it meant that many brains required as many containers. For each brain, no inference could happen until that container was provisioned; every session paid the full container setup cost up front. Every session, even ones that would never touch the sandbox, had to clone the repo, boot the process, fetch pending events from our servers.
    - We also wanted the ability to connect each brain to many hands. In practice, this means Claude must reason about many execution environments and decide where to send work—a harder cognitive task than operating in a single shell. 
    - Decoupling the brain from the hands makes each hand a tool, execute(name, input) → string: a name and input go in, and a string is returned. That interface supports any custom tool, any MCP server, and our own tools. The harness doesn’t know whether the sandbox is a container, a phone, or a Pokémon emulator. And because no hand is coupled to any brain, brains can pass hands to one another.

- [What Is AI Agent Observability? How to Trace, Govern, and Control Agents at Scale](https://www.openhands.dev/blog/ai-agent-observability)
    - AI agent observability is the collection of traces, logs, metrics, outcomes, and attribution data that helps teams understand and govern what happened during an agent run. The quality of that view depends on how completely the agent, tools, runtime, and surrounding workflow are instrumented. It extends the traces, metrics, and logs platform teams already collect for services, adding the agent-specific signals such as the instructions it received, the observable steps it took, the tools it called, the resulting changes, validation outcomes, and cost.
    - Three traits separate it from a raw application log:
        - It is run-scoped: The unit is a full agent run from goal to result, not a single request or model call, so it reads as a coherent timeline.
        - It is behavioral, not just operational: It records the agent’s observable actions and the evidence used to evaluate the result, not only whether the process stayed available or returned a successful status code.
        - It is attributable: Each run ties back to the workflow that started it, the user or system that triggered it, the models it called, and the resources it touched.
    - Why agents are harder to observe than models and traditional services
    - Agent workflows add another layer: a run may loop through planning, model calls, tools, environment changes, and validation over tens or hundreds of steps. Important failures can therefore emerge across the workflow rather than inside any one model call.
    - Several properties make agent runs hard to pin down:
        - Non-determinism: The same goal and inputs can produce different paths, so one trace doesn't represent all runs.
        - Long tool chains: A run can span hundreds of tool calls across the file system, shell, and network, any of which can fail.
        - Parallel agent fleets: Once agents run on schedules and events, many are in flight at once, with no single terminal to watch.
        - Scattered cost: Spend spreads across models, providers, and runs, so no line item shows what a workflow costs.
        - Real side effects: Agents write files, push branches, call application programming interfaces (APIs), and touch production systems, so an unobserved run isn't harmless.
    - What to trace across an agent run: the four pillars
        - Plans, prompts, and execution traces
        - Tool calls and actions
        - Outcomes and evaluation
        - Cost, latency, and attribution
    - Trace once, read anywhere: the OpenTelemetry standard for agents
        - Capturing those four pillars is only useful if the data is portable, which is what OpenTelemetry solves. It provides a vendor-neutral telemetry model and ecosystem of exporters, making it easier to send traces, metrics, and logs to different compatible backends without tying instrumentation to a single observability vendor.
    - Where agent traces feed audit, policy, and cost control
    -  Best practices for AI agent observability
        - Instrument from the first run: Turn on tracing before you have a fleet, not after an incident, so you never reconstruct behavior you didn't record.
        - Prefer portable telemetry standards: Where supported, emit traces in OpenTelemetry-compatible formats so agent and service data can be correlated and backends can change without rebuilding every integration.
        - Trace outcomes, not just logs: Capture validation outcomes, not just execution logs, so a reported “done” can be checked against objective evidence.
        - Attribute cost per agent and team: Tie token spend and run duration back to the workflow and owner, so cost is a budgetable line item, not an aggregate mystery.
        - Keep clear ownership for autonomous workflows: Every unattended workflow should map to an accountable team or owner, with explicit review gates for changes that require human approval.
        - Validate on one workflow before scaling: Prove observability and controls on one repeatable workflow, then expand, rather than turning on a hundred agents and hoping the traces hold up.


- [How we built OCA, our AI on-call assistant](https://builders.ramp.com/post/how-we-built-oca-our-ai-on-call-assistant)
    - At Ramp, we also use our incident flow for customer escalations that need engineering support. We think any organization with a significant on-call burden should invest in an agent like OCA. We’ll show how OCA works today, how we built it, and what we want it to do next.
    - Our first priority was to keep OCA from wasting responders’ time with confident but incorrect explanations. We chose the strongest models and their highest effort settings, and invested heavily in prompts, skills, hooks, and custom CLIs to help it catch reasoning mistakes and incomplete arguments.
    - When an incident starts, our service launches Claude Code or Codex in a checkout of Ramp’s application backend monorepo, with OCA’s instructions and investigation tools. Temporal manages the investigation workflow so it can survive worker restarts and deploys.
    - Just-in-time instructions: With long sessions, we’ve found results are better when you avoid front-loading all the instructions and deliver them instead at the moment the agent should act on them. When we tested our prompts in live sessions, we weren’t editing the system prompt; instead, we added instructions near the end of the investigation and observed this working well.
    - Improvement and evaluation: One experimental feature is a memory system where OCA can write notes for itself to reference in future investigations. These notes are indexed by metadata such as monitor ID, team, service, or incident lead. Enabling memory doesn’t have a discernible effect on ratings, but does appear to speed up investigations.
    - Accuracy vs. speed
    - Autonomy: Right now, OCA is human-in-the-loop. It has broad, read-only access to the same systems that human responders use when investigating an incident, and its write access is narrowly scoped. It can ask Inspect to open pull requests, but nothing it triggers gets merged without a human. For a limited number of destructive actions, it can ask for human authorization with Slack buttons. We’re building OCA to handle routine incidents end to end, from creation through remediation, without human involvement. Assisting with almost half of Ramp’s merged incident fixes is a good start, and we think there’s much more we can do here to reduce on-call burden for our engineers, especially as the models continue to improve.


- [Why We Built Our Own Background Agent](https://engineering.ramp.com/post/why-we-built-our-background-agent)
    - We built our own background coding agent: Inspect. Inspect writes the code like any other coding agent, but closes the loop on verifying its work by having all the context and tools needed to prove it, as a Ramp engineer would.
    - For backend work, it can run tests, review telemetry, and query feature flags. For frontend, it visually verifies its work and gives users screenshots and live previews. Agents should have agency, and so we made sure Inspect is never limited by missing context or tools, but only by model intelligence itself.
    - Each session runs in a sandboxed VM on Modal with everything an engineer would have locally: Vite, Postgres, Temporal, the works. It’s wired into Sentry, Datadog, LaunchDarkly, Braintrust, GitHub, Slack, and Buildkite. It supports all frontier models, MCPs, custom tools, and skills that encode how we ship at Ramp. This also lets builders of all backgrounds, contribute with the tooling and setup an engineer would.
    - Because Inspect sessions are fast to start and effectively free to run, you can use them without rationing local checkouts or worktrees. A builder can kick off multiple versions of the same prompt, and just see which one lands. They can try different approaches or swap models without thinking twice. There’s no limit to how many sessions you can have running concurrently, and your laptop doesn’t need to be involved at all.
    - This also means you can capture ideas the moment you have them. Notice a bug while winding down for the night? Kick off a session, talk to it if you want (we added voice), and check the PR in the morning.
    - The interface understands that people rely on a rich variety of workflows. You can chat with Inspect in Slack and send it screenshots, use the Chrome extension to highlight specific changes to elements, prompt it on the web interface, discuss on the Pull Request, and even drop into a web-based VS Code editor to make manual changes. All changes are synced to the session, so you never lose your work while switching around. Plus, every session is multiplayer. Send your session to any colleague, and they can help take it home.
    - At the core of a hosted coding agent is the execution environment. Whenever you start a new coding session, you want to spin up a new sandbox that has a full development environment. This will allow the agent to work effectively, by having access to all the tools a human would have, while also being isolated from other work. It’s also crucial that time-to-first-token is as fast as possible.
    - The key challenge is spinning up full dev environments quickly. Modal(https://modal.com/) solves this: it's a cloud platform for AI infrastructure we use across Ramp. Their sandboxes start near instantly, and file system snapshots allow us to freeze and restore state later. With Modal Sandboxes, we take the following approach:
        - We have an image registry, defining an image for each code repository
        - We build these images every 30 minutes, meaning that we clone the repository, install any runtime dependencies, and do any initial setup and build commands


- [We wanted to use Baseten for inference. We ended up with admin access to Baseten GitHub repos](https://www.strix.ai/blog/baseten-harbor-github-pat-takeover)
    - How Strix actually found it
    - We were about to trust Baseten with our own and our customers’ data. So to be safe, we ran Strix to ensure they were secure first. About 25 minutes later, it had a live GitHub token with repository-level admin rights on internal Baseten repos.
    - Notice where the token was found. As I learned, a Docker image has filesystem layers, but it also has a config containing information about the image and its build history. That config is downloadable along with the image. Cleaning up a credential file doesn't help if the build history still contains another copy of the token.
    - How does a token end up there?

- [Claude Opus 5.5, GPT-6 Sol, GPT-6 Luna, and a new price war](https://simonwillison.net/2026/Sep/22/opus-and-sol-and-luna/)

- [Introducing System One Models & Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev)

- [Jev introduces a new shape of LLM—System One, aka Decision Models](https://simonwillison.net/2026/Sep/21/jev/)
    - Jev is an interesting variant on the usual LLM format: it still accepts text inputs, but instead of text output it returns floating point numbers corresponding to categories, yes/no questions, ratings, and associated confidence scores.
    - It’s also very fast, and really cheap. Regular LLMs are priced in terms of input and output tokens, with output generally charged at significantly higher rates. Jev charges only for input—output is free—and the input price of their first model is $0.042 per million tokens—cheaper even than OpenAI’s GPT-5 Nano ($0.05/million).
    - Jev lets you ask questions about text or semi-structured data. You compose a “state” object containing a string, array of strings, or set of name-value pairs—this might describe an article, or a customer, or any other kind of record. You then send that to their API with one or more questions, and get a reply back for each.
    - I think the decision model framing is useful for understanding where to use Jev. It’s great for anything that can be expressed as a classification task—think spam detection, suggesting labels, prioritization and ranking.
    - Unconventional uses for Jev
    - Open weight recreations 


- [Jev is now available in LangSmith Evals](https://www.langchain.com/blog/jev-is-now-available-in-langsmith-evals)
    - Jev isn't a traditional LLM and doesn't generate text. The TypeSafe AI team calls it a System One model
    - System One models are a class of AI models built to make fast, structured decisions that software can use directly. A System One model evaluates a state and returns typed answers and probabilities
    -  Jev can answer three types of questions: (1) a noul returns a yes/no probability, (2) a choice picks one option from a set, and (3) a score rates the state on an ordered scale. Each answer comes back typed, instead of a block of generated text that gets converted into structured output.
    - 

- [AI Changed How Spotify Builds. What We Learned (and Fixed) About Quality at Higher Velocity](https://engineering.atspotify.com/2026/9/ai-changed-how-spotify-builds-what-we-learned-and-fixed-about-quality-at-higher-velocity)
    - First and foremost, we looked at production incidents, as these are the ultimate measures of quality. Every month we run a retrospective of all major incidents. During our AI ramp-up, we began asking two additional questions: Did AI-authored code directly contribute to the incident? And did the increased volume of change put additional pressure on review, testing, rollout, or observability?
    - Across the incidents reviewed so far, we did not identify AI-authored code as a material direct contributor. We did, however, observe the second risk: the volume of change increased faster than some of our verification controls could adapt. In response, we are strengthening the entire delivery system, including review, testing, rollout, observability, and rollback.
    - There are two warning signals we are watching: code complexity and PR size are both creeping up. Pre-AI, those were unambiguous quality concerns. Now a larger PR may just mean a human and an agent reasoned together and delivered a bigger unit of work safely, and complexity thresholds calibrated for what one person could hold in their head may no longer apply. We don't have conviction in either hypothesis, so we are deliberately not rewriting the thresholds to make ourselves feel better. We'll continue to watch these metrics to see if they are truly leading indicators. 


- [The State Of AI Harness Engineering 2026](https://marmelab.com/blog/2026/09/24/the-state-of-ai-harness-engineering-2026.html)
    - A harness encodes assumptions about what the model can’t do on its own, and those assumptions rot as the model improves.
    - 73,400 GitHub repositories carry the claude-code topic, and 21,500 “agent harness” repositories were created in 2026 alone.
    - The median harness repository is 8.7 months old. 83% were created in 2025 or 2026.
    - This is a rare practice: 60% of the harnesses we looked at have neither a test nor an eval. They’re markdown instructions, and nobody knows whether they hold. Tests and evals are two different jobs, and an AI harness needs both.
    - Tests may fail in two ways: letting through what it should stop, or stopping what it should allow. So each rule should be tested twice, once to make sure it fires when required, and once to make sure it doesn’t fire when it shouldn’t. If your tests only contain things that must be blocked, tightening the guard is always safe and loosening it is invisible, so the harness slowly drifts towards blocking everything and strangling the agent
    - Test both the cases where a behavior should occur and where it shouldn’t. One-sided evals create one-sided optimization
    - https://github.com/AnastasiyaW/codex-claude-code-config/blob/main/evals/hooks/cases.json
    - Out of the 26 repositories containing evaluation cases, only one (flow-next) publishes a before/after comparison with a replication and an owned null result. If you can’t prove a rule improves the agent’s behaviour, you can’t prove the agent needs it.
    - https://github.com/gmickel/flow-next
    - It’s tempting to download skills from popular repositories, or specialized subagents for security research. But out of the box, the last generation of coding agents is already very capable. So a harness should be built in reaction to an agent failure, not based on an assumption that the agent can’t do something properly.
    - That’s why the best source for harness instructions are past sessions. If you had to correct the agent, it may be because it didn’t have enough guidance or control, so this deserves an addition in the harness. flow-next does this in the open: 98 bug write-ups committed under .flow/memory/bug/, each carrying a root_cause field and a Prevention paragraph naming the rule that should have caught it.
    - That’s also why we think a harness should be built by a human, instead of an agent. If an agent needs supervision, how can it decide the supervision it needs? This is our opinion rather than a finding: the only ablation study we found (NLAH, arXiv 2603.25723) measures the opposite, with a self-improving harness gaining 4.8 and 2.7 points on two benchmarks.
    - Change one thing at a time, then check that the harness is actually better after the change (that’s what the eval is for). The risk is to add too many useless rules, that would increase the cost and the latency, and make the agent response less relevant due to context rot. And instructions are not free. ETH Zurich tested context files across 138 real-world tasks: machine-generated ones reduce task success compared to giving the agent no context at all, while increasing inference cost by over 20%. Human-written ones helped by about 4%. Either way, the agent spends 14 to 22% more reasoning tokens to get there.
    - The main AGENTS.md should act as a table of contents of the rule tree.
    -  How many tools and skills the agent can see is a performance setting, and one of the very few changes in this survey that moves success rate, token cost and latency in the same direction. Vercel “stripped 80% of the tools out of an agent and watched its success rate go from 80% to 100% on the same model, with tokens more than halved and latency down from 724 seconds to 141.” Microsoft passed 100 tools in two weeks on its Azure operations agent and had to collapse them into two broad ones. Treat the direction as solid and the magnitude as unverified - Vercel’s page marks that figure as second-hand and nobody reproduces it. It’s also why no repository showed us this practice: restraint leaves no trace in git.
    - Agents may or may not follow the instructions written in an AGENTS.md, Skill or Rule files. This is especially true if a harness contains many of them, as the agent will start each session with a large context full of (sometimes contradicting) rules.
    - Most controls exist to compensate for something the model used to get wrong. When it stops getting it wrong, the control is pure cost. So give every control an expiry condition, and write down the incident it exists for. One line per hook naming the failure behind it is the cheap version


- [if your team is too busy doing their 'normal job' to experiment with AI, you're preparing them to be replaced](https://ghuntley.com/replaced/)
    - Usage of AI in the profession of software engineeering is no longer optional.
    - Artisanal handwritten code is only possible for retired tech executives and as a hobby at home, but it's no longer a way to make money.
    - If your team is too busy doing their new job to experiment with AI, you're preparing them to be replaced. Maybe you're okay with this, but hopefully you're not, because it should weigh heavily on you if you truly care about your team.
    - If you don't want this to happen to your team's members, start by carving out time for professional development. The most concrete task I can recommend is for software developers to build their own agent, learn the magic tricks behind Claude Code, and explain how it works under the hood.
    - You see, you're not a senior software engineer in 2026 unless you can rebuild Claude Code (the most basic of agents). Senior software engineers are senior by definition because they can mentor and teach the incoming generation. There's a lot to teach about the craft of software engineering; there's a lot of information and experience about software failures and how software should be designed, colloquially known as taste, that the incoming generation will need to be mentored in, but you won't earn their respect if you have an attitude that AI is evil and should be avoided. If you can't earn the respect of the incoming generation because of your poor attitude, what value do you bring, and why should an employer keep you employed?
    - If you've got something to show, like a talk, an open-source project, or anything tangibly demonstrable that you've been curious about the transformation in our industry and have been investing in yourself, you should be able to land a job in a couple of days in this market, as it's cooking right now.
    - At whichever company you end up at, be an ambassador for AI across your team and organization (and by that I don't mean you should be a maximal AI glazer). I mean, share what works, experiment, and help others through this transition. Generally, just raise the bar for everyone around you and be a good human.
    - Employers should prioritize producers, and producers know the baseline underlying data structures and system design of how an agent works because that knowledge lets them automate a business function. If they don't have this knowledge, they're just a consumer, so you should likely pass on them until you find someone with producer knowledge.
    - When you ask the question about what coding harness they use, like, there are only really two acceptable answers. One is that all coding harnesses are fungible, and they use whatever they can to get tokens the cheapest, or their eyes light up and go, I use my own. Do you want to see it? Do you want to nerd about it? Like, here, I'll show you. This is the modern age of the age-old interview question: "Tell me about your home lab"
    - If they lead people, they should be able to go really, really deep on the processes that failed because of a company's AI adoption. They should also cite examples of what they personally changed within their organization to enable AI adoption. You should background-check these stories to ensure people aren't telling porkies.
    - There's something else that I need to put forward. Your existing hiring pools may need to be wiped because your current interviewers may lack the expertise to differentiate between these categories. For example, if someone has a poor attitude toward AI and no provable experience with AI, and they're not in the ideal category, remove them from your interviewer pool (and/or company), because you need to put your best foot forward to identify, attract, and hire the best talent out there in 2026.
    - The cost for some of these things is so much less than the cost of the human labor, and so as you cross reliability thresholds, both with white-collar and humanoid robots, you destroy jobs and you leave no high ground.


- [AI Engineer World's Fair 2026 Running Diary](https://www.arcade.dev/blog/ai-engineer-worlds-fair-2026-running-diary/)


- [The state of the tech industry in 2026](https://newsletter.pragmaticengineer.com/p/the-state-of-the-tech-industry-in?utm_source=substack&utm_medium=email)
    - Speed of change: In the tech industry, change has never been this large-scale, this fast. Industry legend Martin Fowler confirms
    - What’s changed: practically nobody writes code by hand anymore, working with 5-10 agents more common, the fading of the IDE, and 13 more changes from the last year.
    - What’s broken: assumptions about code output broke, code reviews became theatrical, quality and reliability is down, and more.
    - What’s still the same: teams are still important, as is planning; non-engineers are still not shipping code, and more.
    - What comes next? Cloud coding agents and harnesses, engineers to stop reading the code, companies building a new type of AI infra, and more are already starting, and should accelerate.
    - For AI there’s no argument about how important it is. You cannot put blinkers on to deny the importance of this thing.”
    - Nobody writes code by hand anymore
    - Working with several parallel agents is increasingly common
    - Rapid rise of agent-generated PRs
    - Agent skills usage is mainstream
    - Projects get done with only one or two engineers
    - Agentic software factories being built everywhere
    - Engineering specializations are disappearing. Specifically, there seems to be less demand for iOS, Android, and frontend specializations, and more for “generic” software engineers.
    - Teams are getting smaller. Projects are being done by fewer engineers. Inside startups, team sizes seem to be shrinking.
    - Agentic infra is becoming its own discipline. Most mid-sized-and-above companies are building out agentic platforms, and infra teams are increasingly morphing into agentic infra teams.
    - Assumptions about code quantity and frequency
    - (Human) code reviews are dead
        - “Everyone is playing the theater of doing reviews, but with the volume of changes that get thrown your way, I observed that people just find a path of least resistance: give up on reviews and just stamp everything with LGTM. We are gradually phasing out this process ourselves with some shortcuts that you are allowed to take, and that has been a major productivity boost.”
    - At the LDX3 conference, there was a strong reaction among the audience when they heard the bolded sentence out above. Today at most companies, there is indeed a “theater of code reviews”. The fact is that no engineer can keep up with 5-10 times more code to review, so most don’t thoroughly review the code.
    - Agent-only code reviews trending up
    - Quality and reliability down
        - Everything is broken. It sure feels like software has become a brittle mess, with 98% uptime becoming the norm instead of the exception, including for big services. And user interfaces have the weirdest bugs that you’d think a QA team would catch. I give you that that’s been the case for longer than agents exist. But we seem to be accelerating
    - Infra capacity shortage
        - “Apparently, it’s now nearly impossible to get CPUs on spot instances without long-running connections with cloud providers. Also, reserving specific CPUs now needs to be done months in advance, and cloud providers will even turn down certain reservations because they don’t have enough CPUs or the right type of CPUs.”
    - A hit on personal focus and productivity
        - “There’s lots of context switching: there’s always another agent that waits on your response. Also, it’s just more work. When AI was ramping up, I felt more productive than my peers: I did in an hour what others needed a day for. Now, the expectation has become that everyone works on parallel things. And so, I end up feeling I have more work compared to pre-AI.”
    - Engineering leaders taking career breaks
    - What’s still the same?
        - Planning still happens – at least for complex work. Complex projects still have a lengthy planning phase. Also from Katelyn, on the planning phase of Claude Managed Agents: “Our planning process looked more like a typical pre-AI planning process. You know how every team has the project, where everyone comes up with some version of the same idea and people keep floating and circling it around until you finally do it? Managed Agents was this for our team. When we started the project, we had documents dating back up to two years about ideas and suggestions.”
        - Tests and validation are still very important. From Jarred Sumner, creator of Bun, who’s currently at Anthropic: “The AI writes pretty much all the code, but we have the AI write pretty much all the tests as well. Before AI, for production-ready software, we spent about the same time writing tests as we did on writing code. This is still the case with AI. You need to have a way to trust your code, and tests are probably the best way to.”
        - Non-engineers are still not shipping prod code. In the last few weeks, there’s been stuff on social media about AI enabling product managers/designers/non-technical people to ship production code. So, I asked the AI labs, startups, and other companies.
        - We’re rediscovering old patterns that work great with AI. This came up in our podcast with Matt Pocock. Matt noticed that agents try to build software layer by layer, which causes bugs between the layers. Reading The Pragmatic Programmer, he discovered the concept of the “tracer bullet.” When he instructed the agent to use “tracer bullets” to build an app (aka implement a “golden path”), the agent started to produce better code.
    - What comes next?
        - Cloud coding agents + harnesses will dominate. Most devs at companies will run AI agents in the cloud, instead of locally. Ramp offers a blueprint for this in our deepdive about their cloud agent, called Inspect. It seems that inside innovative tech companies, the “build your own cloud agent harness” principle is trending. I also expect vendors like Anthropic, OpenAI, SpaceX, and others to start pushing their cloud coding agent offerings, and for more startups to build their own cloud harnesses.
        - As engineers, we’ll stop reading the code. It’s too early to tell when this will happen; this year, next year, or further in the future, but it’s likely that few of us will read the code that AI agents produce properly, going forward.As a rule, I pay a lot of attention to Honeycomb cofounder and CTO, Charity Majors, due to her being a “default sceptic” about new technology, as well as a standout engineer and someone who speaks her mind. On our podcast in August, she asked: “What would it take for you to be comfortable shipping code without you reading it and understanding it? Because that is engineering.” Charity made the point that Ops and QA have already had decades to figure out how to ship code to production that they didn’t write and don’t understand – all while making sure it works! It seems unavoidable that most software engineers will also join this group. This is ironic, since software engineering, for the longest time, was about engineers writing and understanding the code!
        - AI “fluency” and “positivity” matter in recruitment at startups. A trend I have not written much about – but which is already happening – is startups selecting engineers for jobs who demonstrate a positive attitude about AI. As the Director of Engineering at a Series D startup told me:“AI positivity was something we started to screen for in our hiring process. We want people to join who want to help us push the limits with what we can build with AI.”
        - Engineers with deep domain knowledge will become more in demand. In New York, I had a conversation with Titus Winters, lead author of Software Engineering at Google. He told me this observation:
            - “What you need to succeed anywhere is intelligence, wisdom, and charisma. Intelligence means: how to do it. Wisdom means: what to do. Charisma means: convince others to do it. When intelligence becomes commonplace, wisdom and charisma become much more important.”
            - In the context of software engineering, “wisdom” is most easily earned by becoming a domain expert. So, if you work at a fintech company, learn about the finance industry and its customers in order to become a more valuable, in-demand engineer! That also applies if you’re at an agriculture tech company, or work in any other domain.
    - Finally: remind yourself why you got into the tech industry. At the end of my podcast with Peter Mattis, the cofounder and CTO of Cockroach Labs, we talked about how it feels pretty exhausting right now to keep up with the pace of change. He said: “Remind yourself why you got into this in the first place. I got into software engineering because I like building stuff. Now I can build faster, and without some of the compromises that I had before!”








- [Software engineering may no longer be a lifetime career](https://www.seangoedecke.com/software-engineering-may-no-longer-be-a-lifetime-career/)

- [5 Trends That Defined AI Engineering at World’s Fair 2026](https://swyx.substack.com/p/aiewf26trends)
    - 1: The focus shifts from agents to the systems around them
    - 2: Loop engineering is the new control layer
    - 3: AI engineering enters the enterprise
    - 4: Coding agents replace IDEs as the developer interface
    - 5: Every agent platform is building around skills


- [Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust)
    - This allowed us to ship an API on Rust that uses about 70% less CPU per request and cuts median time to first token by about 20% without ever taking the service offline or freezing feature development.
    - Why migrate?
    - How we verified the migration
        - Tests were the easiest place for us to start, since we already had an existing set of about 700 integration tests. However, two problems limited our ability to trust them to verify the correctness of a migration as high stakes as this.
        - Detecting parity with production
    - Verification loops
        - Each request that differed left a record in our logs. A single bug could produce hundreds of thousands of nearly identical diff records. Rather than send each to an agent, we ran a script every 10 to 30 minutes that grouped them by which fields differed, then alerted a coordinating Claude agent only when it saw a new kind of record. This coordinator assigned a worker agent to own each new kind of record. It also created a new thread in a shared Slack channel where human engineers could follow along and steer it when necessary.
        - A fast inner loop gave agents a sandbox in which they could test ideas and propose fixes. A slower outer loop then validated fixes in production. In addition, a memory loop recorded any mistakes along the way, saving them so that agents could learn over time
        - Inner loop
            - We needed agents to get a signal from verification much sooner, so we moved them into their own workspace. We redesigned the inner loop so that agents could have a place to test ideas quickly and fail safely
            - The seam between the inner and outer loops was a good checkpoint for human review. Inside the sandbox, a wrong guess cost an agent only a few seconds and had no impact on users. Agents could iterate on their own. We allowed a fix to cross into the outer loop only after it had undergone PR review; this allowed engineers to focus their attention on proposed fixes and on the questions the verifiers couldn’t answer, such as whether a difference between the Rust and Python APIs was the result of a bug or a deliberate change.
        - Outer loop
            - In the inner loop, agents debugged differences and proposed fixes. At the seam between the inner loop and the outer loop, engineers reviewed the proposed fixes, gave feedback, and approved them to deploy. The outer loop then compared Rust API deployments with and without each fix.
            - We designed the outer loop to catch problems that the inner loop missed. The inner loop simulated production quickly but imperfectly: agents could test a hypothesis in seconds, but only on requests they had written, and with a local verifier that wasn’t always configured exactly like production.
        - Memory loop
            - The inner and outer loops fixed one difference at a time. The memory loop improved how agents made those fixes. We didn’t want engineers to have to make the same correction twice, so we recorded what came out of reviews and agents’ own work and applied it to every agent that followed.
            - Other lessons became general rules for porting and writing Rust. After one agent guessed at Python’s behavior, an engineer made it a rule to port exactly what Python did. An agent then compared the existing code with that rule and found seven more places where the port had relied on a guess.
    - Looking ahead
        - It’s increasingly feasible to migrate production systems with Claude, either for better performance or security, without taking an API offline or slowing feature development. Now that the hard part is no longer writing new code, we need to build sufficient confidence that the new system behaves like the old one.
    - Lessons learned
        - Verification is the new bottleneck. Previously, large software projects like migrations were hard to justify because they took too much effort and carried too much risk. But if writing code is no longer the bottleneck, the main constraint becomes how quickly you can verify results. In general, ambition can be increased as long as there’s a way for Claude to verify correctness.
        - Verification is how you earn confidence. In math, we use a proof assistant to verify that each step of a proof Claude wrote is valid. For software, tests or formal verification can help us gain similar confidence. But when these checks aren’t enough, a production system itself can also be a verifier.
        - Carefully design the verification signal. A verifier provides a signal that Claude can act on. We can calibrate this signal to show Claude where things went wrong. Where a proof assistant points to the failing step or a test names the failing case, a production system often offers no such signal by default. Much of our effort for this project went to building such a signal. In this case, checkpoints located each difference in the code and fingerprints helped tell one bug from another.
        - Build loops that let Claude autonomously act on the signal. Our inner loop was fast and ran locally in a sandbox. Agents tested hypotheses in seconds using requests they wrote themselves. The outer loop was slower and checked fixes on shadowed production traffic. The outermost loop was just prose, with corrections saved as rules in memory that could be read by every agent later in the process. Together, these loops allowed us to migrate the Messages API to Rust, which uses about 70% less CPU per request and reduces median time to first token by about 20%.
        - Keep the loops simple, so they scale with Claude’s capability. We tried to put human judgment only into what counted as correct; otherwise we left it up to Claude how to get there. Agents chose which hypotheses to test, how to reproduce each bug, and how to fix it. The verifiers judged the result. Simple loops around strong verifiers allowed us to move productively over time 
        - Move toward outer loops. At first, we had our engineers working inside the inner loop, running Claude and chasing differences themselves. Later, they moved to the seam between loops, helping to steer agents and reviewing fixes in Slack. But as the system matured, they increasingly moved to the edge, where they could provide the highest leverage, writing the rules and checks that agents worked within. As Claude grew more intelligent (and as we grew more intelligent at working with it), we evolved from directing Claude to Claude directing itself, relying on humans mainly for important judgment calls.


- [MemCurrent: Designing Persistent Memory for Production Agents](https://www.databricks.com/blog/memcurrent-designing-persistent-memory-production-agents)
    - On our internal benchmark, built from realistic enterprise tasks, MemCurrent triples the agent's pass rate over having no memory, while using 31% fewer tokens and running 26% faster.
    - There are three ways to wire memory into an agent. As a plugin, memory is read and written automatically at fixed points in a session. As tools, the agent decides what and when to read and write. As an offline pipeline, memory is updated in the background on a schedule or trigger, and used in later sessions. Each comes with trade-offs.
    - MemCurrent has two types of memory: episodic memory, which stores raw session traces; and derived memory, which has the distilled learnings from these traces, stored as files in a structured knowledge base. An auto-generated memory.md index sits at the top, describing the file structure and what each file contains.
    - Both episodic and derived memory live in a production-grade database that can scale to many users while delivering low-latency responses. Episodic memory is append-only, where a plugin logs each step as the session runs. Derived memory is a mutable table simulating a hierarchical file system, where writing happens in two ways. Agent tools (add_memory, update_memory, delete_memory) handle explicit requests like “Never write scripts in the /tmp dir”. An offline dreaming pipeline captures the rest, distilling implicit learnings from each new session into the relevant files. It also cleans up the whole store, splitting oversized files, merging duplicates, and resolving conflicts.
    - Reading works in layers. At session start, a plugin injects the memory index, so the agent knows what it knows before it begins. During the session, the agent has two tools that work across both memory types: search_memory returns the top matches for a query (a step in a past trace, or a line in a memory file), and fetch_memory returns the full entry by identifier (session ID or file path).
    - What Makes MemCurrent Work
        - Do we need both memory types? Episodic memory alone helps moderately: 35.8%, up from 22.3% with no memory. The raw history is useful, but the agent only searches it in about a third of test cases, though it passes 60% of those when it does. Derived memory avoids this issue, as the injected memory index at session start gives the agent information about what's available in memory and when to look, lifting pass rate to 66.1%. Adding episodic memory on top gives the best result, at 68.4%. The gain is small, but it suggests raw traces can recover details that distillation drops. 
        - What's a good memory extraction strategy? Two channels extract derived memory: online tools and offline dreaming. When isolated, offline dreaming (63.5%) beats online tools (53.9%) by nearly 10 points. Their combination produces the highest pass rate at 66.1%. That supports a split of duties: dreaming handles background extraction and consolidation, while online tools make explicit requests take effect right away.
    - The ablations point to where the value comes from. Derived memory does most of the work, and episodic memory adds a smaller boost by recovering details that distillation drops. Combining online tools with offline dreaming makes the best extraction strategy: explicit requests take effect immediately, while dreaming distills implicit learnings and consolidates the store in the background.




























 

