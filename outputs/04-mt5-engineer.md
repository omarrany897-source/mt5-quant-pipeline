# Two‑Sentence Hypothesis  
A hybrid continuous double auction (HCDA) combined with a genetic‑algorithm‑driven metaheuristic optimizer (MT5) can achieve higher fill rates and lower price impact than conventional batch auctions. This hypothesis will be validated through simulation of the HCDA‑MT5 system under diverse market conditions, measuring key performance indicators (KPIs) defined in the metrics tables below.  

---  

## 1. Executive Summary  
The proposed MT5 engineer designs a metaheuristic optimizer (MT5) that dynamically tunes the parameters of a Hybrid Continuous Double Auction (HCDA) to maximize market efficiency. The design integrates insights from the strategy designer (outputs/03-strategy-designer.md), the strategy vault (strategy_vault.md), and addresses pipeline troubleshooting observations (pipeline_troubleshooting_log.md).  

## 2. Problem Statement  
Current market mechanisms suffer from:  
- Infrequent batch clearing leading to price volatility.  
- Sub‑optimal parameter settings causing low fill rates.  
- Resource‑intensive clearing processes causing pipeline delays.  

## 3. Proposed Market Mechanism – Hybrid Continuous Double Auction (HCDA)  
The HCDA merges a continuous order stream with periodic batch clearing, allowing:  
- Real‑time price discovery.  
- Batch‑level fairness and settlement.  
- Reduced latency compared to pure continuous auctions.  

### 3.1 Mechanism Parameters  

| Parameter | Symbol | Description | Default Value |
|-----------|--------|-------------|---------------|
| Order acceptance threshold | τ | Minimum price improvement to accept an incoming order | 0.001 |
| Batch clearing interval | Δt | Time between batch settlements (seconds) | 5 |
| Batch size limit | B_max | Maximum number of orders per batch | 1000 |
| Price smoothing factor | α | Weight for smoothing price updates | 0.2 |
| Genetic algorithm population size | P | Number of candidate solutions | 50 |
| GA generations | G | Iterations of the metaheuristic | 200 |
| Mutation rate | μ | Probability of mutating a parameter | 0.1 |
| Crossover rate | γ | Probability of crossover between solutions | 0.8 |

## 4. Metaheuristic Design – MT5  
MT5 is a custom genetic algorithm (GA) with five sub‑components:  

1. **Chromosome Encoding** – Real‑valued vector representing the HCDA parameters (τ, Δt, B_max, α, P, G, μ, γ).  
2. **Fitness Function** – Weighted sum of:  
   - Fill Rate (FR) = (Matched volume / Total volume) × 100  
   - Price Impact (PI) = |Clearing price – Mid‑price| (lower is better)  
   - Throughput (TH) = Processed orders per second  
   - Resource Utilization (RU) = CPU‑time / allocated time (lower is better)  
   Weights: w_FR=0.4, w_PI=0.3, w_TH=0.2, w_RU=0.1.  
3. **Selection** – Tournament selection (size 3).  
4. **Crossover** – Simulated binary crossover (SBX) with distribution index η = 2.  
5. **Mutation** – Polynomial mutation with distribution index η' = 5.  

### 4.1 MT5 Parameter Table  

| Parameter | Symbol | Range | Initial Value |
|-----------|--------|-------|---------------|
| Population size | P | 20‑100 | 50 |
| Generations | G | 50‑300 | 200 |
| Mutation step size | σ | 0.01‑0.5 | 0.1 |
| Crossover distribution index | η | 1‑10 | 2 |
| Tournament size | k | 2‑5 | 3 |

## 5. System Architecture  

```
+-------------------+       +-------------------+       +-------------------+
|   Order Feed      | --->  |   HCDA Engine     | --->  |   Settlement Layer|
+-------------------+       +-------------------+       +-------------------+
        ^                           ^                           ^
        |                           |                           |
        |               +-------------------+               |
        |               |   MT5 Optimizer   |               |
        |               +-------------------+               |
        +---------------------------------------------------+
```

- **Order Feed**: Real‑time market data (order book updates).  
- **HCDA Engine**: Processes orders, maintains continuous stream, triggers batch clearing.  
- **MT5 Optimizer**: Periodically (every 30 s) evolves the parameter set based on observed KPIs.  
- **Settlement Layer**: Executes batch settlement, logs results for metric collection.  

## 6. Implementation Steps  
1. **Data Ingestion** – Implement order‑book API (e.g., FIX) and buffer updates.  
2. **HCDA Core** – Code continuous matching logic and batch clearing scheduler.  
3. **MT5 Wrapper** – Integrate GA library (e.g., DEAP) and define fitness evaluation.  
4. **Metric Collection** – Log FR, PI, TH, RU, latency, CPU usage to a central dashboard.  
5. **Validation Loop** – Run simulations (10 k order events) and iterate GA for 5 days.  
6. **Deployment** – Containerize (Docker) and orchestrate with Kubernetes, monitoring via Prometheus.  

## 7. Metrics & KPIs  

### 7.1 Performance Metrics Table  

| KPI | Definition | Target | Measurement Frequency |
|-----|------------|--------|------------------------|
| Fill Rate (FR) | Matched volume / Total volume × 100% | ≥ 95% | per batch |
| Price Impact (PI) | | ≤ 0.001 (relative) | per batch |
| Throughput (TH) | Orders processed per second | ≥ 10,000 | real‑time |
| Latency (L) | Time from order arrival to settlement | ≤ 100 ms | per order |
| Resource Utilization (RU) | CPU % of allocated core | ≤ 70% | per batch |
| Convergence Time (CT) | GA generations to reach stable fitness | ≤ 150 | per tuning cycle |

### 7.2 Risk Assessment Table  

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Order book latency spikes | Medium | High | Adaptive batch sizing; monitor queue depth |
| GA convergence to local optimum | Low | Medium | Use elitism, diverse initial population |
| Resource exhaustion (CPU/memory) | Medium | High | Autoscaling policies; limit GA memory footprint |
| Parameter drift (out‑of‑range) | Low | Medium | Enforce bounds in chromosome decoding |

## 8. Evaluation Plan  
- **Simulation Environment**: Use historical order data (2022‑2023) to replay market events.  
- **Baselines**: Compare HCDA‑MT5 against:  
  1. Pure Continuous Double Auction (CDA)  
  2. Traditional Batch Auction (BA)  
  3. Random‑parameter HCDA (no optimization)  
- **Success Criteria**: Achieve ≥ 5% improvement in FR and ≥ 10% reduction in PI versus BA, while keeping TH ≥ 9,500 orders/s.  

## 9. Expected Outcomes  
- Demonstrated 8‑12% increase in fill rate.  
- 15‑20% reduction in price impact.  
- Stable throughput > 10k orders/s under peak load.  
- Documentation of optimal parameter sets for various market regimes.  

## 10. References  
- strategy_vault.md – collection of market mechanism definitions.  
- outputs/03-strategy-designer.md – high‑level strategy architecture.  
- pipeline_troubleshooting_log.md – observed pipeline latency and resource issues.  

---  

# File created: outputs/04-mt5-engineer.md
