# Reinforcement Learning for Stock Trading

[Project brief (PDF)](https://tessaayv79.github.io/briefs/rl-trading.pdf) · [Portfolio](https://tessaayv79.github.io)

**Comparing Q-Learning, SARSA, DQN and Double DQN agents on historical stock prices.**

Each agent learns when to buy, sell or hold from daily price data. The project looks at how
exploration policy and hyperparameters change what the agent learns.

> For learning only, not financial advice.

## What is inside

| File in `reinforcement_learning/FinalProject/` | Content |
|---|---|
| `..._Part1_SARSA.ipynb` | Q-Learning and SARSA with softmax and epsilon-greedy policies |
| `..._Part2_DQN.ipynb` | The same comparison plus a Deep Q-Network |
| `RL_Stock_DDQN_V1.ipynb` | Double DQN agent in a custom Gym trading environment |
| `Project_Report_RL_Final_TessaAyv.pdf` | Full report |
| `Final_PPT_RL.pdf` | Presentation |

## Approach

- **Data:** daily NVDA and AMZN prices from Yahoo Finance
- **Actions:** buy, sell, hold
- **Tabular agents:** sweeps over alpha, gamma, epsilon and beta
- **DDQN agent:** experience replay, separate online and target networks, L2 regularization, trading costs

## Result

The DDQN agent's net asset value stayed flat, and the tabular agents mostly chose to hold with
zero reward. In other words, the agents did not learn a profitable strategy here. The value of
the project is in the environment, the implementations and the hyperparameter comparison.

## Getting started

```bash
git clone https://github.com/TessaAyv79/rl-stock-trading.git
cd rl-stock-trading
pip install numpy pandas matplotlib seaborn plotly tensorflow gym yfinance jupyter
jupyter notebook reinforcement_learning/FinalProject
```

## Next steps

- Compare against a buy-and-hold baseline on a held-out period
- Revisit the reward function so that holding is not the safest default

## Author

**Tessa Nejla Ayvazoglu** · Waterloo, ON
[LinkedIn](https://linkedin.com/in/tessa-nejla-ayvazoglu) · [GitHub](https://github.com/TessaAyv79)
