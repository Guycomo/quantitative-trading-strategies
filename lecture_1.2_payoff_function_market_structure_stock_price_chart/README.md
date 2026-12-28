# Lecture 1.2: Payoff Functions, Market Structure and Stock Price Charts

**Course:** [Quantitative Trading Strategies](https://www.youtube.com/playlist?list=PLA2Lu2TlMqzVPeD043744URgdejZf1vlr) by [Liu Peng](https://www.youtube.com/@liupeng88)
**Video:** [Watch Lecture 1.2](https://www.youtube.com/watch?v=KNdPqBaUDLc)

> These are study notes based on the lecture. Boxes marked **Added note** are clarifications that are not part of the lecture.

## Contents

1. [Grouping tradable assets](#1-grouping-tradable-assets)
2. [Payoff of a futures contract](#2-payoff-of-a-futures-contract)
3. [Payoffs of options](#3-payoffs-of-options)
4. [Trading venues](#4-trading-venues)
5. [Anatomy of a trade](#5-anatomy-of-a-trade)
6. [Market structures](#6-market-structures)
7. [Buy-side stock investors](#7-buy-side-stock-investors)
8. [Market making](#8-market-making)
9. [Scalping](#9-scalping)
10. [Portfolio rebalancing](#10-portfolio-rebalancing)
11. [Summarising stock data: candlesticks](#11-summarising-stock-data-candlesticks)
12. [Quick revision](#12-quick-revision)

---

## 1. Grouping tradable assets

The instruments from Lecture 1.1 can be grouped into four broad classes.

| Equities | Fixed-income instruments | Cash and equivalents | Alternative investments |
|---|---|---|---|
| Stocks | Bonds | Cash | Commodities |
| | Annuities | Bank accounts | Forex |
| | | US Treasury bills | REITs |
| | | Money market funds | Futures |
| | | | Options |
| | | | ETFs |
| | | | Mutual funds |
| | | | Hedge funds |

> [!NOTE]
> **Added note:** Classification conventions differ. For example, ETFs and mutual funds are often classified by what they hold, so an equity ETF is treated as equity exposure.

---

## 2. Payoff of a futures contract

### Notation

| Symbol | Meaning |
|---|---|
| *t* | Current date |
| *T* | Future (delivery) date |
| S<sub>t</sub> | Stock price today |
| S<sub>T</sub> | Stock price at time *T* |
| *K* | Price agreed in the contract (delivery price) |

```text
    LONG FUTURES: ST - K           SHORT FUTURES: K - ST
   ^                               ^
   |                /              |    \
   |               /               |     \
   |              /                |      \
   |             /                 |       \
   |            /                  |        \
   |           /                   |         \
0  +----------+------------>    0  +----------+------------>
   |         /K         ST         |          K\        ST
   |        /                      |            \
   |       /                       |             \
   |      /                        |              \
   |     /                         |               \
   |    /                          |                \
   |                               |
```

### Long position: obliged to **buy** at *K*

> **Payoff (long) = S<sub>T</sub> − K**

| Situation at *T* | What it means | Result |
|---|---|---|
| S<sub>T</sub> > K | You buy below the market price | Profit |
| S<sub>T</sub> < K | You buy above the market price | Loss |
| S<sub>T</sub> = K | Contract price equals market price | Break even |

### Short position: obliged to **sell** at *K*

> **Payoff (short) = K − S<sub>T</sub>**

The short side gains when the price falls below *K* and loses when it rises above *K*. It is the exact opposite of the long side.

---

## 3. Payoffs of options

An option gives its holder a **right, not an obligation**, so the payoff is no longer a straight line. It has a **kink at *K***.

Every contract has two parties:

- **Long:** buys the option and holds the right.
- **Short:** sells (issues) the option and must transact if the holder exercises it.

The short payoff is the **negative** of the long payoff.

```text
         LONG CALL                       SHORT CALL
   ^                               ^
   |                /              |
   |               /               |
   |              /                |
   |             /                 |
   |            /                  |
   |           /                   |
0  +----=======------------>    0  +----=======------------>
   |          K         ST         |          K\        ST
   |                               |            \
   |                               |             \
   |                               |              \
   |                               |               \
   |                               |                \
   |                               |

          LONG PUT                       SHORT PUT
   ^                               ^
   |    \                          |
   |     \                         |
   |      \                        |
   |       \                       |
   |        \                      |
   |         \                     |
0  +----------=======------>    0  +----------=======------>
   |          K         ST         |         /K         ST
   |                               |        /
   |                               |       /
   |                               |      /
   |                               |     /
   |                               |    /
   |                               |
```

| Position | Payoff at expiry | Gains when | Risk at expiry |
|---|---|---|---|
| **Long call** (right to buy) | max(S<sub>T</sub> − K, 0) | Price rises above *K* | Limited to the premium paid |
| **Short call** | −max(S<sub>T</sub> − K, 0) | Seller keeps the premium if price stays at or below *K* | **Unlimited** |
| **Long put** (right to sell) | max(K − S<sub>T</sub>, 0) | Price falls below *K* | Limited to the premium paid |
| **Short put** | −max(K − S<sub>T</sub>, 0) | Seller keeps the premium if price stays at or above *K* | Limited, largest when S<sub>T</sub> = 0 |

### 3.1 Long call

- If S<sub>T</sub> > K: exercise. You buy at *K* something worth S<sub>T</sub>.
- If S<sub>T</sub> ≤ K: do not exercise. You lose only what you paid for the option, which is much cheaper than the stock itself.

### 3.2 Short call

- If the price keeps rising, the seller loses more and more. The loss is **unlimited**.
- Sellers, usually large institutions, take this risk when they think a large price rise is unlikely. In return they collect the fee paid by the buyer, which is their profit.

### 3.3 Long put

- If S<sub>T</sub> < K: exercise. You sell at *K* something worth less.
- If S<sub>T</sub> ≥ K: do not exercise.

### 3.4 Short put

- The mirror image of the long put.
- The risk is **bounded**, because a stock price cannot fall below zero.

> [!NOTE]
> **Added note:** The diagrams show **payoff**, which ignores the option price (the slides label this axis "Profit"). The actual profit includes the **premium** *c* (call) or *p* (put), ignoring transaction costs and the time value of money:
>
> | Position | Profit | Break-even price |
> |---|---|---|
> | Long call | max(S<sub>T</sub> − K, 0) − *c* | K + c |
> | Short call | c − max(S<sub>T</sub> − K, 0) | K + c |
> | Long put | max(K − S<sub>T</sub>, 0) − *p* | K − p |
> | Short put | p − max(K − S<sub>T</sub>, 0) | K − p |
>
> So the maximum loss on a short put is K − p.

---

## 4. Trading venues

| Venue | Description |
|---|---|
| **Regulated exchanges** | For example, the New York Stock Exchange (NYSE) and Nasdaq |
| **Dark pools** | Private exchanges that are less regulated |
| **Brokered market** | Buyers and sellers transact through middlemen: brokers, agents or intermediaries |
| **Over-the-counter (OTC)** | Decentralised market with direct transactions between buyers and sellers |

> [!NOTE]
> **Added note:** Dark pools are still regulated. The main difference from public exchanges is that they do not display orders before execution.

---

## 5. Anatomy of a trade

```mermaid
flowchart LR
    A[1. Information and quotes] --> B[2. Order routing]
    B --> C[3. Execution]
    C --> D[4. Confirmation, clearance, settlement]
```

1. **Information and quotes:** get good information about the asset before trading, including supply and demand, investors' risk attitude, and the economic and geopolitical environment.
2. **Order routing:** choose the broker(s) to handle the trade and the market(s) where it is sent for execution.
3. **Execution:** buy and sell orders are matched and executed under that market's rules. Every buyer needs a seller taking the opposite position.
4. **Confirmation, clearance and settlement:**
   - **Clearance:** recording and comparing the trade records.
   - **Settlement:** actual delivery of the security and its payment.

> [!NOTE]
> **Added note:** Settlement usually happens after the trade date. US and Indian equities settle on a **T+1** basis (one business day later) as the standard cycle.

---

## 6. Market structures

### 6.1 Open outcry vs program trading

| Open outcry | Program trading |
|---|---|
| Traders shout bids and offers on a physical trading floor | Orders are generated and submitted by computer programs |
| The older method | What is mostly used now |

### 6.2 Call market vs continuous market

| Call market | Continuous market |
|---|---|
| Trading happens only when the market is "called", at set times | Trades can happen at any time during regular trading hours |
| | Big exchanges such as the NYSE and SGX |

### 6.3 Quote-driven vs order-driven market

| | Quote-driven | Order-driven |
|---|---|---|
| **Price set by** | Competing quotes from dealers and market makers | Orders submitted by participants and displayed in the market |
| **Matching** | Dealers fill orders from their own inventory | Buy orders are matched with sell orders |
| **Common in** | Bonds, currencies, commodities | Stocks, and other assets too |

> [!NOTE]
> **Added note:** Many exchanges are hybrids. For example, they use call auctions to set opening and closing prices and continuous trading in between.

---

## 7. Buy-side stock investors

| Institutional investors | Retail investors |
|---|---|
| Mutual funds | Start-up investors |
| Passive exchange-traded funds (ETFs) | Family businesses |
| Pension funds | Households and individuals |
| Sovereign wealth funds | |
| Hedge funds | |
| Insurance companies | |
| Banks | |
| Corporate nominees | |

---

## 8. Market making

A **market maker** is a firm or individual that actively quotes **both sides** of the market in a security: a price to buy and a price to sell.

- Posts quotes (prices and volumes) and **stands ready to trade**.
- Provides **immediacy**: others can trade right away.
- Provides **liquidity**: you avoid holding a position that nobody will buy from you.
- Takes **significant risk**: the asset may fall in value between the market maker buying it and selling it to someone else.

> [!NOTE]
> **Added note:** The price a market maker will pay is the **bid** and the price it will sell at is the **ask**. The difference, the **bid-ask spread**, is its main compensation for this risk.

---

## 9. Scalping

**Scalping** is a trading style that aims for **many small, quick profits**.

- Positions are opened and closed quickly and continuously, typically held for no more than a few minutes when they are large.
- Used by **day traders**, who need to monitor the market closely.
- A **strict exit strategy** is essential, because one large loss can wipe out many small gains.
- Active traders such as day traders strongly believe in **market timing**, a key part of actively managed strategies.

---

## 10. Portfolio rebalancing

As prices change, the weight of each asset in a portfolio drifts away from its intended share.

**Rebalancing** means periodically buying or selling assets to:

- restore and maintain the **desired asset allocation**, set by the investor's **risk and reward profile**;
- maximise portfolio return, or hedge another financial instrument.

> [!NOTE]
> **Added example:** A portfolio of 100 targets 60% stocks and 40% bonds.
>
> | | Stocks | Bonds | Total |
> |---|---|---|---|
> | Start | 60 (60%) | 40 (40%) | 100 |
> | Stocks rise 20% | 72 (64.3%) | 40 (35.7%) | 112 |
> | After rebalancing | 67.2 (60%) | 44.8 (40%) | 112 |
>
> To rebalance, sell 4.8 of stocks and buy 4.8 of bonds.

---

## 11. Summarising stock data: candlesticks

Prices move continuously through a trading period. Four values summarise that movement, known as **OHLC**:

| Value | Meaning |
|---|---|
| **Open** | First price of the period |
| **High** | Highest price |
| **Low** | Lowest price |
| **Close** | Last price of the period |

A **candlestick chart** is a common way to show them.

```text
        BULLISH (close > open)                BEARISH (close < open)

    High  ------->  |                     High  ------->  |
                    |                                     |
    Close ------> +---+                   Open  ------> +---+
                  |   |                                 |###|
                  |   |  <- Real body ->                |###|
                  |   |                                 |###|
    Open  ------> +---+                   Close ------> +---+
                    |                                     |
    Low   ------->  |                     Low   ------->  |

              hollow = green                        filled = red
```

| | Bullish candle | Bearish candle |
|---|---|---|
| **Condition** | Close > Open | Close < Open |
| **Colour on the slide** | Green | Red |
| **Top of real body** | Close | Open |
| **Bottom of real body** | Open | Close |

- The **real body** is the range between open and close.
- The thin lines extend to the high and the low.

> [!NOTE]
> **Added note:** The thin lines are called **wicks** or **shadows**. A candle can cover any period, such as a minute, an hour or a day. Colour schemes vary between platforms.

---

## 12. Quick revision

- **Four asset groups:** equities, fixed income, cash and equivalents, alternatives.
- **Futures payoff:** long S<sub>T</sub> − K, short K − S<sub>T</sub>.
- **Option payoff:** call max(S<sub>T</sub> − K, 0), put max(K − S<sub>T</sub>, 0); negate for the short side.
- **Short call:** unlimited risk. **Short put:** bounded risk.
- **Trade lifecycle:** information, routing, execution, confirmation and clearing and settlement.
- **Market structures:** open outcry vs program, call vs continuous, quote-driven vs order-driven.
- **Market maker:** quotes both sides and supplies liquidity.
- **Scalping:** many small, fast trades with a strict exit.
- **Rebalancing:** return the portfolio to its target weights.
- **Candlestick:** shows open, high, low and close.

**Next:** Lecture 1.3 covers downloading and visualising stock prices with Python.
