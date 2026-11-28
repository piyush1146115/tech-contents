# Lecture 3 - LLM Training

Link: https://www.youtube.com/watch?v=S3bCDcJhz4s&list=PLakGfbKCei80&index=3

## Recap of last episode

- Training Compute Optimal Large Language Models
- Scaling laws for Natural Language Models
- Bigger models gets better performance
- RoPE, RMSNorm, Pre-Norm, Sliding Window Attention (SWA)

## Contents

- Pretraining
- Supervised finetuning
- Preference tuning
- Reasoning
- Distillation
- Discussion


## Paradigm of LLM training

- LLM training: Train LLM to understand language, then tune it for the end task

1. Pretraining
2. Tuning

### Pretraining overview

**Goal**: Learn pattern of language and code

- Objective function: Predict next token
- Pretraining is highly parallelizable via teacher forcing
- Masked self attention allows the ability to do things in parallel
- Masked self attention allows you to only attend to tokens that are before you and yourself
- Making the loss less dependent on choice of tokenizer
- We want the probability of the next token from LLM given the input. In formal fashion, you will use cross-entropy loss to do that
- Cross entropy loss: we are trying to learn parameters theta such that the probability of our model seeing the training data is maximized
- Making the loss less dependent on choice of tokenizer, Bits Per Byte (BPB)
- Data mixtures (web-scrapped/crawl, github, stack overflow)
- Repetition has value. Paper: `Scaling data-constrained language models`
- A lof of thought is put in the data mixture. Paper: `Data Mixture as Regression for Language Model Pre-training`
    - Train small-scale proxy models
    - Fit a regression model using data mixture as source
    - Simulate new data mixtures and predict Target
    - Train a large-scale model on the best mixture 
- `Olmo 3` model architecture example for data mixture and preparation 
- Approx. trillions of tokens (example:  GLM-5 pretrained on ~30T tokens)


### Mid-training

- **Goal**: Strengthen capabilities on targeted higher-quality data aligned with tasks

- It aims in injecting knowledge in the tasks that are more aligned to your usecases
- Secondly, training your model to see longer context inputs 
- We pretrain typically for efficiency purposes
- We pretrain based on sequence lengths that are order of thousands of token

#### Long context training

Idea: Teach model to use information over longer distances

- How?
    - Extending RoPE. e.g. via Yet another RopE extension method (YaRN). Paper : `YaRN: Efficient Context Window Extension of Large Language Models, Peng et al. 2023`
- Curriculum leaning (4K, 32K, 128K, 1M)
- Why this is hard?
    - Hard to get "good" long observations
    - Dependent on serving system (vanilla self-attention is quadratic)

## Supervised finetuning (SFT)

- Idea: Change the model behavior by tuning its weights

Strategy:
- Collect pairs of input/outputs with desired behavior (aka SFT data)
- Train using next word prediction objective given the input


### Instruction tuning overview

- Goal: "Graduate" the model to being a helpful assistant

- Objective function: Predict the next token given the input
- Data mixtures: Can be both human-written and synthetic data
    - Assistant dialogs
    - Synthetic instructions
    - Maths, reasoning, code
    - Safety alignment

#### Challenges of SFT

- Very high quality data needed
- Sensitive to prompt distribution
- Generalization
- Difficult to evaluate
- Computationally expensive

### Parameter efficient finetuning with LoRa

- LoRA = Low-Rank Adaptation
- Idea: Approximate matrix with product of two low-rank matrices
- Probably you don't need to update all the weights of your model in order to behave in a certain way
- So the idea is you take the learnable parameters that you have, which is typically as a matrix, and you decompose that as your pre-trained already-learned weights, W0, and then some tunable parameters.
- The tunable parameters actually living in much lower-rank matrices. It slashes completely the number of parameters you need to train on. It's much more efficient. It also roughly leads to something similar performance. It's also great for saving storage
- Discussion:
    - Only a fraction of parameters need training, with similar performance
    - Other methods include prefix tuning and adapters
- Reading/Paper : `LoRA without Regret` Schulman et al, 2025


## Preference tuning

Context: Model may misbehave. Need to inject negative signals

- Idea: Collect preference pairs and train the model on them
- Easier to compare (e.g. A better than B) then generate (e.g. generate A from scratch)
- Distribution is very important for SFT

- However, model misbehaving can also be a good wake-up call to check SFT data quality

### Preference data

- Observation = (prompt x, prompt y)
- For simplicity reason, people collect pairwise data

### RLHF

- RLHF = Reinforcement Learning from Human Feedback

- Step 1 - Reward modeling: Distinguish good from bad
    - Input (prompt x, response y)
    - Output: quantitative score r(x, y)
- Step 2: Reinforcement Learning: Align the model
    - Input: Prompt x
    - Output: response y

- **Reinforcement learning**  based methods are pretty technical and mathematically involved

### Step 1: Reward modeling

Broadley-Terry formulation: Probability that Yi better than Yj. The probability of Yi being preferred over Yj is the sigmoid of the differences between the two rewards. 

- Learn r based on pairwise preference data
- Training: Learn r based on pairwise preference data
- Data:
    - O(10,000) observations
    - label = human rating (which is where the "HF" from RLHF comes from)
- Model:
    - Pretrained LLM with classification head (instead of next token prediction)
    - Encoder-only: BERT and the like via [CLS] projection

### Step 2: Reinforcement learning

 Idea: Change weights of LLM to penalize bad answers and promote good answers via Reinforcement Learning using the Reward model.

 - Objective function optimizes for higher rewards without going too far from the base model
 - Model: Initialized at SFT model
 - Training: Change weights o policy (LLM) via objective function
 - The weights of the reward model is fixed here

 ### DPO = Direct Preference Optimization

 - Rewrite the loss function in a supervised way
 - No need to train a separate model
 - Operates directly on preference data
 - Similar to the Bradley-Terry formulation with a special kind of reward
 - We are trying to increase the probability of the winning answer being generated by the probability of the model we are trying to tweak, be higher than the probability of the reference model

 ## Reasoning

 - Tentative definition: **Reasoning = Ability to solve a problem**
 - Strategy: Teach model to explain its reasoning before answering (Chain of thought). Paper: `Chain-of-Thought Prompting Elicits Reasoning in Large Language Models`
 - Importance of thinking trace
    - Risks: proprietary thinking, jailbreaking, PII leakage, injection attacks
- A high quality reasoning chain can improve the quality of your model

### Reasoning-based benchmarks

Coding: Solve a coding problem, fix a bug

### GRPO used for reasoning training

- GRPO = Group Relative Policy Optimization
- q -> policy model -> several responses -> reward model -> group computation
- The objective is maximizing advantages where not deviating from the base model

## Distillation

- There is a problem with the approach so far. You are getting reward for the whole output at a time. Either the whole output is correct, or the whole output is incorrect
- The second problem is that the methods we saw that had a token-level signal, they had the limitation of being based on sequences that were actually not produced by the model. We call such sequences off-policy.

### Combining both worlds with on-policy distillation

Idea: FIx the model behavior (student) with a stronger model's output (teacher)

### On-policy self-distillation

Idea: Use same model with result instead of a stronger teacher

- Use a model as a task, but you tell the answer to teacher model which is the same model. So that the teacher knows how to teach steer the task 

### Multi-teacher on-policy distillation

- Idea: Leverage specialized teachers to transfer capabilities

- Stage 1: SFT
- Stage 2: Domain-specialized training
- Stage 3: MOPD
- Paper: `Multi-teacher On-policy Distilation for Capability Integration in LLM Post-training` Ma et al

## Discussion

- AI analytics/rankings: https://artificialanalysis.ai/agents/coding-agents#coding-agents-index , it's an aggregator of benchmarks

- End-to-end example

### Pre-training data mix

- General language: Fast heuristics done on top of the internet
- Knowledge: "Common" facts naturally included. Long tail: use of classifiers
- Paper: `GLM5: from Vibe coding to Agentic Engineering` GLM5 team 2026
- Coding: Mainly GitHub, alongside other platforms
- Special care for lower-resource programming languages
- Reasoning:
    - High quality books, papers
    - Focus of maths and science

### Phenomenon that we want to avoid: model collapse

- Situation:
    - First LLMs trained mostly on human-generated data
    - Now: most content is AI-generated
- Problem: Model collapse. Reasons:
    - Probable events are over-estimated, Improbable events are under-estimated
    - Dataset is finite sample: long tails not captured
    - Model is not perfect: distribution shift
    - Provider-specific oddities: "load bearing", "byte-identical", "zero in", etc
- Common tricks:
    - Use of heuristics and classification for filtering
    - Quality bucketing

### Pre-training visualization

- Strategy: "Concatenate and chunk"

### Mid-training

- Objective: Scaling to longer context

- Goals:
    - Improve general long-context performance
    - Tackle "needle-in-a-haystack" situations
- Data sources:
    - Coding tasks: issue/resolution + relevant file diffs
    - Long-form: papers, books
    - Synthetic: multi-turn dialogs, reasoning for maths/science competitions

### Mid-training visualization

- Strategy: "Best-fit packing"

### Post-training: SFT

- Goal: Turn next-token prediction into a helpful assistant

- Data sources:
    - General chat: Q&A, role-play, translation, other long-context interactions
    - Reasoning: mathematical, programming, scientific reasoning
    - Coding: general engineering, tool calling, coding agents
- Highlights:
    - Use of "think" tokens to let thee model reason before answering
    - Curation filters 

### Post-training: RL

- Goal: Turn a helpful assistant into one that solves tasks reliably

- Stages:
    - Reasoning RL: maths, science, code and tool-integrated reasoning
    - Agentic RL: software engineering, terminal tasks
    - General RL: "foundational correctness", "emotional intelligence", "task-specific quality"

### Combating "Catastrophic forgetting"

- Situation: Optimization of distinct objective functions throughout RL.
- Risk: Degradation of previously-acquired capabilities
- Solution: On-policy distillation where the teacher is the model at previous checkpoints
- Paper/blog: `Detecting and countering the misuse of AI: September 2026> Illicit distillation`, Anthropic
