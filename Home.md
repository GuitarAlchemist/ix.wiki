# ix -- The Machine Forge

**ix** is a Rust workspace of 32+ composable ML/math algorithm crates, exposed as Claude Code skills via an MCP server and CLI. It is the computational engine of the [GuitarAlchemist](https://github.com/GuitarAlchemist) ecosystem.

> 32 crates. 37 MCP tools. 80+ Claude Code skills. Pure Rust. No external ML frameworks.

## Ecosystem

ix operates within a four-repo ecosystem governed by a shared AI governance framework:

| Repo | Role | Language |
|------|------|----------|
| **[Demerzel](https://github.com/GuitarAlchemist/Demerzel)** | Governance framework -- constitutions, personas, policies, tetravalent logic | YAML/Markdown |
| **[ix](https://github.com/GuitarAlchemist/ix)** | Machine forge -- ML/math algorithms as Claude Code skills | Rust |
| **[tars](https://github.com/GuitarAlchemist/tars)** | Cognition engine -- reasoning agents, metacognition | F# |
| **[ga](https://github.com/GuitarAlchemist/ga)** | Guitar Alchemist -- music theory application | C# (.NET) |

Demerzel governs all three implementation repos through her constitutional hierarchy (named after R. Daneel Olivaw from Asimov's Foundation series). ix, tars, and ga communicate via MCP federation.

## What ix Provides

### Algorithm Domains

- **Core Math** -- linear algebra, statistics, distances, activations, calculus, hyperbolic geometry
- **Optimization** -- SGD, Adam, simulated annealing, particle swarm
- **Supervised Learning** -- regression, classification, decision trees, KNN, Naive Bayes, SVM, metrics, cross-validation, SMOTE, TF-IDF
- **Unsupervised Learning** -- K-Means, DBSCAN, PCA, t-SNE, GMM
- **Ensemble Methods** -- random forest, gradient boosted trees
- **Deep Learning** -- neural network layers, transformers with full backprop, loss functions, normalization
- **Reinforcement Learning** -- multi-armed bandits, Q-learning, GridWorld
- **Evolutionary Algorithms** -- genetic algorithms, differential evolution
- **Search** -- A*, Q*, MCTS, minimax/alpha-beta, BFS/DFS, hill climbing, tabu search
- **Graph Algorithms** -- Markov chains, HMM/Viterbi/Baum-Welch, state spaces, agent routing
- **Game Theory** -- Nash equilibria, Shapley value, auctions, evolutionary dynamics, mean field games
- **Signal Processing** -- FFT, wavelets, filters, Kalman filter, spectral analysis, time series
- **Chaos Theory** -- Lyapunov exponents, bifurcation, strange attractors, fractal dimensions
- **Adversarial ML** -- FGSM, PGD, C&W attacks, adversarial training, differential privacy
- **Advanced Math** -- inverse kinematics, Lie groups, neural ODEs, persistent homology, K-theory, category theory, formal grammars, quaternions, hypercomplex algebra, fractals, number theory
- **Infrastructure** -- GPU compute (WGPU), embedded cache, DAG pipelines, probabilistic data structures, I/O

### Integration Points

- **MCP Server** (`ix-agent`) -- 37 tools accessible via JSON-RPC over stdio
- **CLI** (`ix-skill`) -- direct command-line access to all algorithms
- **Desktop Demo** (`ix-demo`) -- egui app with 22+ interactive tabs
- **Governance** (`ix-governance`) -- Demerzel tetravalent logic, constitution parser, persona loader, policy engine

## Quick Links

- [[Architecture]] -- How ix is structured, crate organization, technology stack
- [[Governance]] -- How Demerzel governs ix, constitutional hierarchy, policies
- [[Getting-Started]] -- Clone, build, test, contribute
- [[ML-Pipelines]] -- How ix ML pipelines work, governance feedback loop

## Documentation

ix includes 60+ tutorials organized by topic at [`docs/INDEX.md`](https://github.com/GuitarAlchemist/ix/blob/main/docs/INDEX.md), with French translations available at [`docs/fr/INDEX.md`](https://github.com/GuitarAlchemist/ix/blob/main/docs/fr/INDEX.md).

## ML Pipeline Use Cases

Real-world pipelines combining multiple ix crates:

| Use Case | Algorithms | Domain |
|----------|-----------|--------|
| [[Use Case: GuitarAlchemist Music ML]] | K-Means, KNN, TF-IDF, Naive Bayes, HMM/Viterbi | Music theory + ML |
| [[Use Case: PSAP 911 Dispatch]] | Kalman, A*, DBSCAN, Gradient Boosting, Time Series | Public safety |
| [[Use Case: Code Quality ML]] | ix-code metrics, Random Forest, Rolling Stats, Lag Features | Developer tools |
| [[Use Case: Fraud Detection Pipeline]] | SMOTE, Gradient Boosting, Random Forest, ROC/AUC | Financial |
| [[Use Case: Governance Policy Optimization]] | Karnaugh Maps, Poincaré Hierarchy, Tetravalent Logic | AI governance |
