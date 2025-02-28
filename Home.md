## Introduction

I spent nearly 5 years figuring out what I Need... The journey began during a period of depression when I decided to channel my negative energy into something productive. Remembering my experience mining Bitcoin in late 2013, I decided to explore automated crypto trading.
Not being interested in manual trading, I discovered "_BlueBot_" after some research. I became hooked, spending days and nights optimizing settings. Eventually, I managed impressive results - turning a 3% take profit into over 450% on a single trade that trailed the market for over a week. Later I discovered BlueBot was an abandoned project, primarily used to lure beginners like myself.

My exploration continued as I ventured into leveraged trading. I tested numerous trading bots but found them all lacking - either too complex, too slow to respond to market conditions, or poorly coded.
I tried Freqtrade, like many others, but found it disappointing. Despite writing complex strategies with hundreds of lines of code, the system responded too slowly and wasn't something I could trust with my capital.

Hummingbot followed, which operated profitably with its Marketmaker Strategy on spot markets after much trial and error. However, it too had limitations - the codebase had become so convoluted that even the developers struggled to understand or modify it. I then discovered Backtrader. Initially intimidating in its complexity, it delivered impressive results with minimal code. Depression intervened, and I temporarily returned to Freqtrade, but remained dissatisfied with its performance for high-frequency trading due to its REST API dependencies back then.

So then i developed numerous prototypes from scratch, but kept encountering problems with CCXT - a frustratingly slow codebase that frequently broke without warning, apart many other middleware. I spent more time debugging errors than actually trading.

The breakthrough came when I found a GitHub repository connecting Backtrader with CCXT. This inspired me to build something similar but tailored specifically to my requirements. After developing several prototypes over the last years, BTQuant was finally born.
My vision was straightforward: create a simple system combining dollar-cost averaging with high-frequency trading, while ensuring backtest results were accurate and the system could respond to market changes in seconds. Unlike Freqtrade and similar frameworks, I wanted reliable results that accounted for slippage and fees without requiring additional implementation.
Trading involves losses - my collection of liquidation emails attests to this fact. But each failure taught me something valuable. Meanwhile, Freqtrade's issues were consistently downplayed.

Backtrader, developed by genuine experts over a decade, has earned widespread respect in the community and is used by prop firms with substantial resources. It has been integral to countless quantitative trading studies, convincing me it was a reliable foundation that wouldn't require endless debugging.

After years of frustration, I'm proud to introduce BTQuant - a framework designed to unleash the true power of quantitative trading. I must acknowledge and honor the implementation of Jackrabbit Relay, which played a crucial role in making this vision a reality. Its contribution to the BTQuant framework has been invaluable, providing the reliability and performance needed to bring true quantitative trading capabilities to life.
It's important to note that BTQuant is still a work in progress, with many exciting features planned for future development, including:

* Support for new exchanges
* Implementation of a LiveTrading MsSQL database for improved data handling in forward/live trading scenarios
* Enhanced examples to help users get started
* Prebuild solutions for common trading configurations

As development continues, BTQuant will evolve to become an even more powerful tool for quantitative traders seeking reliable, responsive, and accurate trading solutions.