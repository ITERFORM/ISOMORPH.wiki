BTQuant comes pre-loaded with a variety of trading strategies, allowing you to tailor your approach based on market conditions and risk preferences.

## Available Strategies:

- **RSI Strategy (`rsi`)**  
  >Utilizes the Relative Strength Index to identify overbought or oversold conditions.

- **SMAC Strategy (`smac`)**  
  >Implements a Simple Moving Average Crossover technique to capture market trends.

- **MACD Strategy (`macd`)**  
  >Employs the Moving Average Convergence Divergence indicator for momentum and trend following.

- **EMAC Strategy (`emac`)**  
  >A faster-reacting Exponential Moving Average Crossover strategy for dynamic trend trading.

- **BBands Strategy (`bbands`)**  
  >Leverages Bollinger Bands to identify volatility and potential mean reversion trades.

- **Buy And Hold Strategy (`buynhold`)**  
  >A straightforward strategy that advocates for long-term market exposure.

- **Ternary Strategy (`ternary`)**  
  >Uses a custom decision-making algorithm based on ternary logic.

- **QQE Example Strategy (`qqe`)**  
  >Combines quantitative and qualitative estimation to smooth out trading signals.

- **Order Chain by KioseffTrading (`OrChainKioseff`)**  
  >Advanced strategy for chaining orders to achieve complex execution patterns.

- **SMACross with MESAdaptivePrime Strategy (`msa`)**  
  >Enhances the moving average crossover with adaptive prime filtering for refined entries.

- **SuperSTrend Scalping Strategy (`STScalp`)**  
  >Designed for quick trades using SuperSTrend indicators.

- **Nearest Neighbors + Rational Quadratic Kernel (`NNRQK`)**  
  >Integrates machine learning (Nearest Neighbors with a Rational Quadratic Kernel) to enhance signal accuracy with minimal code.

---

## How to Choose a Strategy

Specify the desired strategy in your configuration file:

```python
strategy_name = "rsi"  # Replace "rsi" with your preferred strategy code.
