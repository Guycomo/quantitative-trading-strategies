# Lecture 1.1: Financial Data, Model Development and Asset Classes

**Course:** [Quantitative Trading Strategies](https://www.youtube.com/playlist?list=PLA2Lu2TlMqzVPeD043744URgdejZf1vlr) by [Liu Peng](https://www.youtube.com/@liupeng88)
**Video:** [Watch Lecture 1.1](https://www.youtube.com/watch?v=W0IFrZDRP3M)

> These are study notes based on the lecture. Boxes marked **Added note** are clarifications that are not part of the lecture.

## Contents

1. [What is quantitative trading?](#1-what-is-quantitative-trading)
2. [Long and short positions](#2-long-and-short-positions)
3. [Four types of financial input data](#3-four-types-of-financial-input-data)
4. [The quantitative trading process](#4-the-quantitative-trading-process)
5. [Model development workflow](#5-model-development-workflow)
6. [Institutional algorithmic trading](#6-institutional-algorithmic-trading)
7. [Being a quant trader](#7-being-a-quant-trader)
8. [Major asset classes and derivatives](#8-major-asset-classes-and-derivatives)
9. [Quick revision](#9-quick-revision)

---

## 1. What is quantitative trading?

**Quantitative trading**, also called **algorithmic trading**, is automated trading in which an algorithm decides whether to **buy** or **sell** particular financial instruments (also called securities or assets).

A trading strategy can be simple or complex. At its core, a good one buys at a low price and sells at a high price, in either order.

The quality of a trading decision depends on two things:

| Requirement | Question to ask |
|---|---|
| **Sufficient input data** | Do we have the data needed to build and run the model? |
| **A suitable, robust model** | Does it work only on historical data, or also on future data? |

**Backtesting** is used to check how a model performs on historical data.

> [!NOTE]
> **Added note:** A good backtest does not guarantee future performance. Testing on data that was not used to build the model (out-of-sample testing) is important.

---

## 2. Long and short positions

| Position | Also called | Order of trades | Profits when the price |
|---|---|---|---|
| **Long** | Buying | Buy low, then sell high | Rises |
| **Short** | Selling | Sell high, then buy back low | Falls |

In both cases, ignoring costs:

$$\text{Profit} = P_{\text{sell}} - P_{\text{buy}}$$

### How short selling works

You can sell an asset you do not own by borrowing it first.

```mermaid
flowchart LR
    A[Borrow the asset] --> B[Sell it at a high price]
    B --> C[Price falls]
    C --> D[Buy it back cheaper]
    D --> E[Return it to the lender]
```

The difference between the selling price and the buy-back price is the profit.

> [!NOTE]
> **Added note:** If the price rises instead, the short seller loses money. Since a price has no upper limit, the potential loss is unlimited. Borrowing the asset also usually costs a fee.

---

## 3. Four types of financial input data

### 3.1 Market states

Data describing the state of the market and of a particular security.

- **Tick data:** tracks price movements in their smallest units. With a tick of 1 cent, the price moves from \$1.01 to \$1.02 to \$1.03, and each price level can have a different volume.
- **Market-specific factors:** for example, the **bid-ask spread** in a **limit order book (LOB)**, important in high-frequency trading. This is covered in the week 2 lectures.

> [!NOTE]
> **Added note:** Strictly, the **tick size** is the minimum price increment, while **tick data** is the time-stamped record of individual trades and quote updates.

### 3.2 Financial news

Mostly **textual data**, which is harder to analyse but widely used:

- Macroeconomic news
- Analyst reports
- Earnings conference call transcripts

### 3.3 Fundamentals

The basis of **fundamental analysis**: how well the economy and the company are doing.

- **Economy and sector:** overall economic or sector-specific conditions
- **Firm-specific:** revenue, cash flow, earnings per share (EPS)

### 3.4 Technicals

The basis of **technical analysis**: indicators derived from **historical raw price data**, used to judge whether the price is likely to rise or fall.

- Moving averages
- Stochastic indicators
- Measures of how much the price varies over a given period

---

## 4. The quantitative trading process

```mermaid
flowchart TD
    A[Market states] --> M
    B[Financial news] --> M
    C[Fundamentals] --> M
    D[Technicals] --> M
    M["Algorithm / function / model"] --> O["Trading decision: buy (long) or sell (short)"]
```

| Stage | What happens |
|---|---|
| **Input** | The four types of data are fed in |
| **Engine** | The model learns patterns from the data, for example using machine learning |
| **Output** | A decision to buy or sell |

---

## 5. Model development workflow

### 5.1 Training data

Development starts with **training data**. In **supervised learning**, it comes as **input-output pairs** $(X, y)$:

| Symbol | Meaning | Examples |
|---|---|---|
| $X$ | Input features | Historical prices, market indicators, firm-specific indicators |
| $y$ | Target (true label) | Whether the price went up or down on a given day |

### 5.2 The model as a mapping function

The goal is to find a function $f$ that takes input $X$ and produces a prediction $\hat{y}$ close to the true $y$:

$$\hat{y} = f(X)$$

For example, we use today's market indicators to predict tomorrow's direction for an asset. Once tomorrow arrives, we compare the prediction with what actually happened to judge the model.

### 5.3 Parameters and architecture

| Component | What it is | Changes during training? |
|---|---|---|
| **Parameters** (weights) | Free values the model learns. Small models have a few; large deep learning models can have billions. | Yes |
| **Architecture** | How parameters connect to each other and to the inputs, defining the flow of information from $X$ to $\hat{y}$ | Typically no, it is fixed in advance |

**Analogy from the slides:** parameters are the tuning knobs of a radio, and the architecture determines how those knobs act on the incoming signal to produce the desired channel.

More parameters, and possibly a more complex architecture, make a more complex and more powerful model.

### 5.4 Cost and optimization

```mermaid
flowchart LR
    X[Input features X] --> M["Model f (parameters + architecture)"]
    M --> P[Prediction]
    P --> C[Cost]
    Y[Target label y] --> C
    C --> O[Optimization algorithm]
    O -->|updates parameters| M
```

- **Cost** (error or loss) measures how far the prediction $\hat{y}$ is from the target $y$.
- The **optimization algorithm** adjusts the parameters to **minimise the cost**. Each adjustment gives a new version of the model.

> [!WARNING]
> Driving the training error all the way to zero may lead to **overfitting**: the model matches the training data perfectly but may perform poorly on new data.

---

## 6. Institutional algorithmic trading

Institutions trade in large volumes. Sending a huge order all at once causes problems, so algorithms **break it into smaller orders**.

| Reason | Explanation |
|---|---|
| **Reduce execution risk** | The market may not have enough supply or demand to fill a large order |
| **Minimise price impact** | A large order can move the price |
| **Preserve anonymity** | Others do not see who is trading underneath |

### Key terms

| Term | Meaning |
|---|---|
| **Slippage** | Difference between the intended price and the actual execution price. You aim to sell at \$1, but the trade executes higher or lower. |
| **Dark pool** | A private exchange that can handle large volumes |
| **Iceberg order** | A large order of which only a small portion is visible, with the rest hidden underneath |

> [!NOTE]
> **Added note:** Iceberg orders are not limited to dark pools. Many public exchanges support them too. Dark pools are generally regulated trading venues that do not display orders before execution.

The lecture also mentions a programming exercise on picking orders randomly from a list.

---

## 7. Being a quant trader

A quant trader uses **mathematical models and quantitative analysis** to evaluate financial products and find the best securities to buy or sell out of a very large number of candidates.

Skills needed:

- Comfort with numbers and mathematical models
- Ability to do quantitative analysis
- Soft skills, especially staying composed under high pressure

---

## 8. Major asset classes and derivatives

- A **derivative** is an instrument whose value depends on another, more basic asset (the **underlying**).
- Tradable instruments are used to raise capital in **public and private markets**.
- Institutional and retail investors can take **long or short** positions in a single asset or a combination.
- The purpose may be **profit-seeking** or **risk management (hedging)**.

### Overview

| Instrument | Core idea |
|---|---|
| [Stocks](#81-stocks) | Ownership in a company |
| [Bonds](#82-bonds) | Lending money for interest |
| [Annuities](#83-annuities) | Insurance contract paying future income |
| [Cash and equivalents](#84-cash-and-equivalents) | Very liquid, short-term, low risk |
| [Commodities](#85-commodities) | Raw materials and basic goods |
| [Futures](#86-futures) | Exchange-traded obligation to transact later |
| [Forwards](#87-forwards) | Over-the-counter version of a future |
| [Options](#88-options) | Right, not obligation, to transact |
| [Currencies](#89-currencies) | Foreign exchange and its derivatives |
| [ETFs](#810-exchange-traded-funds-etfs) | Basket of securities that trades like a stock |
| [REITs](#811-real-estate-investment-trusts-reits) | Companies earning income from real estate |
| [Mutual funds](#812-mutual-funds) | Pooled portfolio priced once a day |
| [Hedge funds](#813-hedge-funds) | Higher risk, wider strategies, higher fees |

### 8.1 Stocks

- Also called **equity**: a proportionate share of ownership in the issuing company.
- Owning 10 of 100 shares means owning 10% of the company.
- Two ways to earn: **price appreciation** and **dividends** (regular or irregular).
- Prices fluctuate.

### 8.2 Bonds

- A **fixed-income debt instrument**: you lend money to the issuer, such as a company.
- You collect **coupons** (fixed or variable interest) and get the **principal** back at maturity, for example after 10 years.
- Usually more stable and less risky than stocks, with potentially lower returns.

### 8.3 Annuities

- **Insurance contracts**, usually from insurers or other financial institutions, that provide a future income stream.
- Commonly bought for retirement, for example to receive \$2,000 every month.
- Depending on the product, payments last for a set period (such as 10 or 20 years) or for the rest of your life.

### 8.4 Cash and equivalents

- The **most liquid** assets, easily accessible at any time.
- Short-term (usually under 90 days), **low risk and low return**.
- Examples: bank accounts, US Treasury bills, money market funds.
- Holdings of these reflect a firm's ability to pay its **short-term debts**.

> [!NOTE]
> **Added note:** In accounting, cash equivalents generally have an original maturity of three months or less. Longer-dated Treasury bills do not qualify.

### 8.5 Commodities

- Basic goods and raw materials used to produce other goods and services, such as oil and natural gas.
- Traded in the **spot market** (the cash market for the actual commodity) and through **derivatives** such as futures and options.

### 8.6 Futures

- A contract to **buy or sell** a specified asset, in a specified amount, at a **fixed price** on a **future date**.
- Traded on **exchanges**.
- Both sides have an **obligation** to complete the transaction.
- Used to **hedge** against price fluctuations.

**Example:** you agree today to buy at 100 per unit one year from now. You pay 100 per unit even if the market price has changed.

### 8.7 Forwards

- Similar to futures, but usually traded **over the counter (OTC)**.
- OTC is a decentralised market where parties trade directly, without a central exchange or broker.

> [!NOTE]
> **Added note:** Futures are also standardised, cleared through a clearing house and marked to market daily. Forwards are customised and carry more counterparty risk.

### 8.8 Options

- Gives the **right, but not the obligation**, to buy or sell an underlying asset at a preset price.
- Can be exercised on the **expiration date**, or before it, depending on the option type.
- Used for **hedging** or **speculation**.

> [!NOTE]
> **Added note:** A **call** is the right to buy and a **put** is the right to sell, at the **strike price**. **European** options can be exercised only at expiry; **American** options can be exercised any time up to expiry. The buyer pays a **premium**, and the seller is obliged to transact if the buyer exercises.

### 8.9 Currencies

- International currencies and currency derivatives, traded in global electronic **foreign exchange (forex)** markets.
- Investors can exchange one currency for another at current market rates.
- Traders can speculate on movements in a currency pair.

### 8.10 Exchange-traded funds (ETFs)

- A **pooled investment**: a basket of stocks, bonds or commodities.
- Traded on an exchange like a regular stock.
- Generally considered lower risk than individual stocks.

> [!NOTE]
> **Added note:** The lower risk comes from diversification and depends on the holdings. Concentrated or leveraged ETFs can be very risky.

### 8.11 Real estate investment trusts (REITs)

- Companies that **own, operate or finance** income-generating real estate.
- For example, a REIT may own a building and collect rent.
- Investors get exposure to a steady property income stream without buying, managing or financing property themselves.

### 8.12 Mutual funds

- A pooled portfolio of stocks, funds or other securities.
- Bought only at the **end of the trading day**, at a calculated price called the **net asset value (NAV)**, which is recalculated daily.

### 8.13 Hedge funds

- **Higher risk, higher return** funds aiming for above-average returns.
- Use a **wider range of trading strategies**; the lecture notes they tend to trade more frequently.
- Usually charge **higher fees** than conventional investment funds.

> [!NOTE]
> **Added note:** Risk and trading frequency vary widely. Many hedge funds are not high-frequency traders, and higher risk does not guarantee higher returns.

---

## 9. Quick revision

- **Quant trading:** algorithms decide what to buy or sell.
- **Long:** buy low, sell high. **Short:** borrow, sell high, buy back low, return.
- **Good decisions need:** enough data and a robust, suitable model.
- **Four data types:** market states, news, fundamentals, technicals.
- **Process:** data, then model, then trading decision.
- **Model:** parameters (learned) plus architecture (fixed in advance).
- **Training:** predict, measure cost, optimise parameters, repeat. Watch for overfitting.
- **Large orders:** split them to reduce execution risk, price impact and visibility.
- **Futures and forwards:** obligation. **Options:** right.
