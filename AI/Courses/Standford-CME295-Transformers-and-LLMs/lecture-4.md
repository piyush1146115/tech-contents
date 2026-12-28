# Lecture 4 - Reinforcement Learning with LLMs

- Recap of the last episode..
    - Pretraining
    - Supervised finetuning
    - Preference training
    - Reasoning

- Disclaimer: Reinforcement learning-based methods are pretty technical and mathematically involved
- If you feel overwhelmed
    - Focus on intuition and why each method is needed
    - Review prerequisites (calculus, probability theory)
    - Interpret formulas from first principle
 
 ## Contents

 - Reinforcement learning
 - Reward design
 - Policy gradients
 - PPO
 - GRPO
 - On-policy distillation

 ## RL Formulations 

- RL from Human Feedback (RLHF)
    - Types of reward: subjective
        - Human preference
        - Modeled via Bradley-Terry
    - Example: Preference Tuning

- RLVR (Reinforcement Learning with Verifiable Rewards)
    - Verifiable
        - Solution of a problem
        - Deterministic
    - Example: Reasoning

### Motivation

- Goal: Change model weights to increase rewards
- Goal: Change model weights to have more generations with higher rewards

### Refresher: Gradients

- Direction and magnitude of the steepest increase

### Policy Gradients

- Idea: Increase probability of generations leading to higher rewards
- Derivation: Use properties of the log function and rearrange terms

### (Vanilla) Reinforce, a Monte-Carlo Algorithm

- Given a prompt, sample a response
- Evaluate completed response
- Compute log-probability gradient
- Update parameters
- Importance sampling ratio

### Challenges

- Challenge 1: High variance gradients
    - Intuition: So far, no relative concept of a "baseline" to compare to
- Challenge 2: No explicit token-level credit
    - Intuition: A correct answer does not mean that all tokens were equally good
- Challenge 3: Magnitude of policy updates
    - Intuition:
        - Starting policy is already quite good
        - Don't want to regress on previous tasks
        - Risk on reward hacking
    - Question: How to quantify differennce between distributions?

#### Summary of challenges

- Gradients are noisy
- No explicit token-level credit assignment
- No constraint on magnitude of policy updates

### PPO = Proximal Policy Optimization

- Maximize advantages. Use value function as baseline
- Don't deviate too much from before. 
    - Clipping between current policy and old
    - KL penalty between policy and reference
- Don't deviate too much
- Model trained jointly with policy via regression head
- Label = completion-level reward
- Token-level
- Paper `Proximal Policy Optimization Algorithm` - Schulman et al, 2017
- Model trained jointly with policy via regression head
- PPO actually computes advantages (and not just rewards)
- PPO prevents large updates
    - 1st idea: Clip  ratio between new and old policy to prevent large updates
    - 2nd idea: Penalize difference in policy distributions

### KL divergence (discrete)

### GRPO = Group Relative Policy Optimization

- Maximize advantages (but without needing a value function) + Don't deviate too much from before
- Compute advantages with group average
- No explicit token-level credit assignment
- No constraint on magnitude of policy updates - Use clipping and/or KL penalty

### Increasing output length phenomenon

- Observation: Response length keeps on increasing with RL training
- Paper `An Open-Source LLM Reinforcement Learning System at Scale`, Yu et al. 2025
- 