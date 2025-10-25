# Literature Review: Paper 4

**Title:** Blockchain-based Decentralized Edge Intelligence Collaboration and Adaptive Incentive Mechanism Research

**Authors:** Ting Chai, Kunhee Han, Seungsoo Shin

**Journal:** IEEE Internet of Things Journal, 2025

**DOI:** 10.1109/JIOT.2025.3609779

---

## Problem Statement

How to enable reliable, privacy-preserving, low-latency collaborative edge IIoT learning under non-IID data, stragglers, and untrusted coordination while addressing incentive inadequacy and resource constraints?

---

## Objectives / Goal

- Enable reliable, privacy-preserving, low-latency collaborative learning for edge IIoT
- Address non-IID data, stragglers, and untrusted coordination
- Develop adaptive incentive mechanisms for resource-constrained nodes
- Validate practical deployability on low-cost edge hardware
- Improve task completion, accuracy, latency, and energy efficiency over static approaches

---

## Methodology/Theory

**BEACON Framework:**
- Federated learning with CTDE-MADDPG adaptive incentive on permissioned blockchain (Hyperledger Fabric)
- Lightweight robust aggregation: FedProx (μ=0.01), Krum (f=⌊0.1N⌋), Trimmed-Mean (τ=0.1)
- On-chain: only hashes + metadata; off-chain: model payloads
- Hybrid communication: LoRa (inter-cluster, 2–10 km range) + Wi-Fi (intra-cluster)
- Reinforcement learning: State 𝑆ᵢ=[aᵢ,cᵢ,eᵢ,hᵢ]; Action A={0,1,...,M}; Reward Rᵢ = α·aᵢ + β·hᵢ - λ·eᵢ - δ·latᵢ - ρ·Var(Acc) - η·Drift (α=0.6, β=0.2, λ=0.1, δ=0.1)
- CTDE architecture: Actor 2×(128,64)+ReLU; Critic 2×(256,128)+LayerNorm; Adam lr=3e-4/1e-3; τ=0.005
- Optional differential-privacy (Gaussian DP, c=1.0, σ=0.5) and Byzantine-tolerant modes
- Non-IID: Dirichlet α ∈ {0.1, 0.3, 1.0}

---

## Software Tools

- **Edge hardware:** Raspberry Pi 4B
- **Blockchain:** Hyperledger Fabric v2.4 (Raft consensus, 1-s block time)
- **Sensors:** DHT11 (temperature/humidity), MQ135, BH1750, HC-SR501
- **Communication:** LoRa (SX1276), Wi-Fi
- **Training:** PyTorch (inferred), Fabric SDK (Python), lightweight MLP
- **RL:** CTDE-MADDPG with OU noise + ε-greedy exploration
- **Aggregation:** FedAvg, FedProx, FedNova, Krum, Trimmed-Mean

---

## Test / Experiment

- **Physical testbed:** 5 Raspberry Pi 4B nodes, 10 DHT11 sensors each (50 total)
- **Simulations:** 10–100 nodes
- **FL setup:** 5 local epochs, batch=32, SGD, lr=0.01, MLP (input→64→32→output, ReLU)
- **Blockchain:** 1 Orderer + 5 Peers, Raft, 1-s block time
- **Scenarios:** LoRa (long-range, 2–5 km) vs. Wi-Fi (local, high-bandwidth)
- **Baselines:** Static-incentive, Q-learning, DQN, MADDPG, FedAC, BIT-FL, BLADE-FL
- **Attacks:** Label-flip/model-poisoning at p ∈ [10%, 30%]
- **Metrics:** Task completion, accuracy, latency, throughput, CPU, energy, Jain fairness index
- **Statistical:** 𝑛=10 runs, 95% CIs, paired t-tests with Cohen's d, fixed seeds

---

## Simulation/Test Data

**Parameters:**
- Nodes: 5 (testbed), 10–100 (simulation)
- Sensors: 50 DHT11 (30-s sampling)
- Communication: LoRa (2–5 km), Wi-Fi (local)
- Block time: 1-s (Raft)
- RL: α=0.6, β=0.2, λ=0.1, δ=0.1, ρ, η (Var/Drift penalties), γ (discount), lr: 3e-4 (actor), 1e-3 (critic)
- FL: E=5 epochs, batch=32, lr=0.01
- Dirichlet α: 0.1, 0.3, 1.0
- DP: c=1.0, σ=0.5
- Byzantine budget: f=⌊0.1N⌋, τ=0.1

**Measured:**
- Uplink: 120±15 KB/round (Wi-Fi)
- Downlink: 240±30 KB/round (Wi-Fi)
- Inter-cluster: ≤25±5 KB/round (LoRa)
- Chaincode latency: median 220 ms, p95 410 ms
- Energy: 1.8±0.2 J/round (BEACON) vs. 2.4±0.3 J (static baseline)
- Blockchain overhead: ~8% median, ≤12% p95 of round wall-clock

---

## Result / Conclusion

**Compared to static-incentive baseline:**
- Task completion: +19.7% (71.0% → 85.0%)
- Throughput: +15.4% (52.0 → 60.0 ops/s)
- Latency: −24.8% (157 ms → 118 ms)
- CPU usage: −22.6% (62.0% → 48.0%)
- Model accuracy: 8–12% improvement; convergence faster
- Energy reduction: ~40% system-level
- Fairness: concentrated reward distribution (Gini improved)
- Blockchain overhead: modest (8% median, 12% p95)
- Byzantine resilience: ≤5.0% accuracy drop up to p=20%; fails at p≈30%
- All improvements statistically significant (p < 0.001, Cohen's d > 1.2)

**Outperforms:** FedAC (2–4% higher accuracy under 20% stragglers), BIT-FL, BLADE-FL (faster convergence, lower latency, better energy efficiency)

---

## Obstacles/Challenges

- Non-IID data causing distributional drift
- Stragglers and asynchronous participation
- Untrusted edge node coordination
- Resource constraints on edge devices (CPU, memory, energy)
- Scalability: Raft fan-out and ledger growth at very large scales (>100 nodes)
- Static incentives fail under dynamic conditions
- Byzantine attacks beyond p≈25–30%
- Long-horizon concept drift requiring rolling retraining
- Balancing privacy (DP noise) with accuracy
- Communication overhead in federated settings

---

## Terminology

- BEACON: Blockchain-Enabled Adaptive Collaboration for Edge Networks
- CTDE: Centralized Training, Distributed Execution
- MADDPG: Multi-Agent Deep Deterministic Policy Gradient
- FL: Federated Learning
- IIoT: Industrial Internet of Things
- DP: Differential Privacy
- LoRa: Long Range (wireless protocol)
- Dirichlet-α: Non-IID data distribution parameter
- Krum: Robust aggregation method
- Trimmed-Mean: Robust aggregation method
- FedProx: Federated Learning with Proximal term
- FedNova: Normalized Federated Averaging
- Hyperledger Fabric: Permissioned blockchain platform
- Raft: Consensus mechanism
- DHT11: Temperature/humidity sensor
- OU noise: Ornstein-Uhlenbeck exploration noise
- Jain Index: Fairness metric

---

## Final Summary

**Key Contribution:**
- BEACON: unified blockchain + FL + CTDE-MADDPG adaptive RL incentive framework for edge IIoT
- 19.7% task completion gain, 15.4% throughput gain, 24.8% latency reduction, 22.6% CPU reduction vs. static baseline
- Real hardware validation (Raspberry Pi testbed) + 10–100 node simulations
- Hash-only on-chain anchoring (privacy-preserving, low ledger growth)
- Robust aggregation (FedProx/Krum/Trimmed-Mean) + reputation-weighted contributions
- Hybrid LoRa/Wi-Fi communication for scalability
- Byzantine-resilient up to 20% attack rate

**Pros:**
- Strong empirical validation: physical testbed + large-scale simulation
- Statistically significant improvements across all metrics (p < 0.001)
- Practical low-cost deployment (Raspberry Pi, DHT11 sensors)
- Comprehensive robustness: non-IID, stragglers, Byzantine attacks, DP
- Modest blockchain overhead (~8% median)
- Adaptive incentives outperform static/Q-learning/DQN
- Energy-efficient (40% system-level improvement)
- Thorough ablations and sensitivity analysis (reward weights, non-IID levels)

**Cons:**
- Scalability limits beyond ~100 nodes (Raft fan-out, ledger growth)
- Byzantine defense degrades beyond 25–30% attack rate
- Long-horizon concept drift not fully addressed
- Limited exploration of alternative ledger architectures (DAG, sharding)
- Real-world industrial workload validation needed
- Privacy-accuracy trade-off under DP not fully optimized
- Dependency on Hyperledger Fabric (permissioned, not fully decentralized)
- Rolling retraining mechanisms for concept drift not implemented

---

## Table

| No | Research Purpose | Used Dataset | Focused Methods | Results | Research Gap |
|----|-----------------|--------------|----------------|---------|--------------|
| 4 | Enable reliable, privacy-preserving, low-latency edge IIoT learning with adaptive incentives under non-IID data, stragglers, untrusted coordination | DHT11 sensor data (temperature/humidity); 5 Raspberry Pi testbed + 10–100 node simulations; Non-IID via Dirichlet α ∈ {0.1, 0.3, 1.0} | BEACON: FL + CTDE-MADDPG adaptive incentive + Hyperledger Fabric blockchain + FedProx/Krum/Trimmed-Mean robust aggregation + LoRa/Wi-Fi hybrid communication + optional DP | Task completion +19.7%, throughput +15.4%, latency −24.8%, CPU −22.6%, energy −40%, accuracy +8–12%, statistically significant (p<0.001); Blockchain overhead ~8%; Byzantine-resilient to 20% attack | Scalability beyond ~100 nodes (Raft limits); Byzantine defense degrades >25%; long-horizon concept drift unaddressed; limited alternative ledger exploration; real industrial workload validation needed |

---

## One-line Summary

BEACON integrates blockchain-secured federated learning with CTDE-MADDPG adaptive reinforcement learning incentives, achieving statistically significant improvements (+19.7% task completion, −24.8% latency, −40% energy) over static baselines on Raspberry Pi testbeds and 10–100 node simulations, validated under non-IID data, stragglers, and Byzantine attacks, though scalability and long-horizon drift remain open challenges.

