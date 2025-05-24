## Introduction

My five-year journey to develop BTQuant began during a difficult personal period when I channeled my energy into exploring automated crypto trading. Having briefly mined Bitcoin in late 2013, I was curious about automation possibilities in this space.

With no interest in manual trading, I began researching and discovered "BlueBot." I spent considerable time learning and optimizing settings, eventually achieving some positive results—including a trade that turned a 3% target into over 450% by following market momentum for over a week. Later, I learned that BlueBot was actually an abandoned project commonly used to attract beginners.

This experience led me to explore leveraged trading and test various trading bots. Each platform I tried had limitations—some were overly complex, others responded too slowly to market conditions, and many had implementation issues.

I experimented with Freqtrade, but despite creating detailed strategies, I found the system's response time insufficient for my needs. Hummingbot showed promise with its Marketmaker Strategy on spot markets after considerable experimentation, but its increasingly complex codebase presented challenges even for its developers.

Backtrader came next—initially daunting but impressively efficient with minimal code. During a personal setback, I temporarily returned to Freqtrade but remained concerned about its performance for high-frequency trading due to REST API dependencies.
My attempts to build from scratch repeatedly encountered obstacles with CCXT and other middleware components. Troubleshooting these issues consumed more time than actual trading development.

A turning point came when I discovered a GitHub repository connecting Backtrader with CCXT, inspiring me to create something similar but customized to my specific needs. After developing several iterations over the years, BTQuant emerged.
The goal was straightforward: develop a system combining dollar-cost averaging with high-frequency trading that offered accurate backtesting and could respond to market changes quickly. I wanted reliable results accounting for practical considerations like slippage and fees without requiring extensive additional configuration.
Trading inevitably involves losses—something I've experienced firsthand. Each setback provided valuable lessons that informed subsequent development decisions.

Backtrader's decade of development by experienced professionals, its adoption by professional trading firms, and its use in numerous quantitative trading studies suggested it would be a dependable foundation requiring less troubleshooting than alternatives.
Im pleased to share BTQuant—a framework designed to enhance quantitative trading capabilities. Im grateful for the contribution of Jackrabbit Relay, which was instrumental in realizing this vision by providing the reliability and performance needed.
BTQuant remains under active development, with several features planned for the future:

Support for alot of additional exchanges
Implementation of MicrosoftSQL database for improved data handling
More comprehensive examples for new users 
Prebuilt solutions for common trading configurations (Simple to Machine Learning)
Tweaked for Speed, get the maximum, for minimum hardware consumption

As development continues, BTQuant will evolve to offer increasingly robust solutions for quantitative traders seeking reliability, responsiveness, and accuracy.

This section provides you with all the information you need to set up BTQuant and begin trading.

### Pre-requisites

Before diving in, ensure you have the following installed and configured:
- **Linux VPS**: Recommended for running **JackRabbitRelay**. Tested on distributions such as **Arch (Garuda Linux)** and **Debian 12.5 (Bookworm)**.
- **Python 3.12+**: The framework is developed in Python; thus, the latest version ensures compatibility and performance.
- **Custom-Backtrader**: Located in the `dependencies` folder, this modified version of Backtrader is central to BTQuant’s backtesting module.

### Optional Enhancements

- **Microsoft SQL Server**: For traders who require advanced data handling capabilities, SQL Server integration allows for streamlined and secure data management.
- **JackRabbitRelay**: Required for live trading operations. More information can be found on the [JackRabbitRelay GitHub](https://github.com/rapmd73/JackrabbitRelay) page.
- **JackRabbitRelay Mimic**: Ideal for forward trading, check out the [Mimic setup guide](https://github.com/rapmd73/JackrabbitRelay/wiki/Jackrabbit-Mimic).
- **Large CSV Datasets**: For example, the [Binance.com 1minute Candle Stash](https://drive.proton.me/urls/K19ADZ4DZM#D9s3zyRrZH1m) available on Protondrive.

---

## Installation

BTQuant has been designed for a hassle-free installation process on Linux systems.

### Quick Setup Command

Simply run the following command in your terminal (ensure that you have `build-essential`, `unixodbc-dev`, and `Python3-dev` installed):

```bash
curl -fsSL https://raw.githubusercontent.com/itsXactlY/BTQuant/refs/heads/mainv2/install.sh | bash

## Quick way for Framework itself below:

- git clone https://github.com/itsXactlY/BTQuant.git
- cd BTQuant
- python3 -m venv .btq
- source .btq/bin/activate
- cd dependencies
- pip install .
- cd ..


Optional for C++ PyBinding MsSQL Adapter (in case the precompiled versions are too new)

- cd MsSQL
- pip install .

---

### **For Backtesting:**
```bash
python3 Example_Backtest_CCXT.py
```

### **For Forward/Live Trading:**
- **Setup**: Fill in the identification strings from your JackRabbitRelay setup, Privatekey for Web3 Access, etc.
- **Run Forward/Live Trading on Binance:**
```bash
python3 Example_Trading_CCXT.py
```
- **Run Forward/Live Trading on PancakeSwap:**
```bash
python3 <missing :: comes back soon>
```

## Quick way for JackRabbitRelay:

- cd /home
- python3 -m venv /home/RAPMD
- source /home/RAPMD/bin/activate
- mkdir GitHub
- cd GitHub
- git clone https://github.com/rapmd73/JackrabbitRelay.git
- cd JackrabbitRelay
- ./install
- cd /home/JackrabbitRelay2/Config
- /home/JackrabbitRelay2/Extras/MakeIdentity
- cd /home/JackrabbitRelay2/Config
- /home/JackrabbitRelay2/Extras/MakeIdentity > Identity.cfg
- Open Identify.cfg -> Copy the string into dependencies/fastquant/dontcommit.py (Everything after: { "Identity":"< _random string to copy_ >" }
- cd /home/JackrabbitRelay2/Config
- cp /home/GitHub/JackrabbitRelay/Config/IPList.cfg .
- Open IPList.cfg and add ur prefered IP Addresses

---

## Now to Configure ur First Exchange for Livetrading:

- cd /home/GitHub/JackrabbitRelay
- ./Extras/TV2Exchange kucoin MAIN
- ./UpdatePlaceOrder kucoin

---

If u like any other Exchange, as example Binance:

- ./Extras/TV2Exchange binance MAIN
- ./UpdatePlaceOrder binance

---

## JackRabbit Mimic Setup (be ur own forward trading broker with as close as possible real results)

- /home/GitHub/JackrabbitRelay/Extras/AppendPublicConfig 80 (Or any other free Port u like to use)
- /home/GitHub/JackrabbitRelay/Extras/AppendMimicConfig 80 (Or any other free Port u like to use)

## Start JackRabbit:

- /home/JackrabbitRelay2/StartJackrabbit 80 (Or any other free Port u like to use)

To automatically Start JackRabbit after an Reboot:

- @reboot ( /home/JackrabbitRelay2/StartJackrabbit 80 & ) > /dev/null 2>&1




## Example Output when everything is setup well, and working as expected:
```py
╭─alca@aLca in repo: BTQuant on  mainv2 [!?] via  v3.13.1 (.btq) took 40s
 ╰─λ /home/alca/projects/BTQuant/.btq/bin/python /home/alca/projects/BTQuant/ML_Testing2.py
DataCollectorStrategy Init...
WebSocket URL: wss://stream.binance.com:9443/ws/btcusdt@kline_1s
Fetching historical data from: 2025-02-18 11:14:29.955529+01:00 (UTC+2)
Starting live trading with historical backfill...
Starting WebSocket connection...
WebSocket connection started.
✅ Alert system initialized successfully

               ...                            
             ;::::;                           
           ;::::; :;                          
         ;:::::'   :;                         
        ;:::::;     ;.                        
       ,:::::'       ;           OOa\         
       ::::::;       ;          OOOOL\        
       ;:::::;       ;         OOOOOOcO       
      ,;::::::;     ;'         / OOOOOaO      
    ;:::::::::`. ,,,;.        /  / DOOOWOO    
  .';:::::::::::::::::;,     /  /     OOAOO   
 ,::::::;::::::;;;;::::;,   /  /        OSOO  
;`::::::`'::::::;;;::::: ,#/  /          DHOO 
:`:::::::`;::::::;;::: ;::#  /            DEOO
::`:::::::`;:::::::: ;::::# /              ORO
`:`:::::::`;:::::: ;::::::#/               DOE
 :::`:::::::`;; ;:::::::::##                OO
 ::::`:::::::`;::::::::;:::#                OO
 `:::::`::::::::::::;'`:;::#                O 
  `:::::`::::::::;' /  / `:#                  
   ::::::`:::::;'  /  /   `#              
```

BTQuant comes pre-loaded with a variety of trading strategies, allowing you to tailor your approach based on market conditions and risk preferences.

## Available Strategies:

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

- **Many different ones ready to explore**
---

# Managing BTQuant Bots with PM2: A Comprehensive Guide

## Introduction to PM2

PM2 is a production process manager for Node.js applications, but its utility extends far beyond JavaScript. It's an incredibly powerful tool that can manage and monitor any process, including Python scripts like those used by BTQuant. When running multiple trading bots simultaneously, PM2 transforms from a useful utility into an essential component of your trading infrastructure.

## Why PM2 for BTQuant?

Running trading bots poses unique challenges. Your bots need to:

- Run continuously without interruption
- Restart automatically if they crash
- Be easily monitored for performance and errors
- Scale effortlessly as you add more trading pairs or strategies

PM2 solves all these problems elegantly. For a BTQuant implementation where you might be running dozens of bots across different exchanges and trading pairs, PM2 provides the stability and observability needed for serious algorithmic trading.

## Getting Started

### Installation

To get started with PM2, you'll need to install it via npm:

```bash
npm install pm2 -g
```

This installs PM2 globally on your system, making it available from any directory.

### Basic Usage with BTQuant

The command structure for starting a BTQuant bot with PM2 follows this pattern:

```bash
pm2 start script.py --interpreter=python3 --name="descriptive-name"
```

For example, to start a BTQuant bot trading XRP/USDT on the MEXC exchange:

```bash
pm2 start Example_Trading_Websocket_Tickdata_Mexc.py --interpreter=python3 --name="mexc-ws"
```

This command tells PM2 to:
- Run the `testing_ccxt.py` script 
- Use Python 3 as the interpreter
- Name this process "mexc-ws" for easy identification

## Essential PM2 Commands for BTQuant Bot Management

### Monitoring Your Bots

```bash
pm2 list
```
This displays a table of all running processes, including CPU and memory usage, uptime, and restart count. For BTQuant traders running multiple bots, this provides an immediate overview of your entire trading operation.

```bash
pm2 monit
```
This opens an interactive dashboard showing real-time metrics for all your bots. You can see CPU spikes during intense market activity or memory leaks that might affect performance.

### Managing Individual Bots

```bash
pm2 stop mexc-ws
```
Gracefully stops the bot trading XRP on MEXC.

```bash
pm2 restart mexc-ws
```
Restarts a specific bot, useful after configuration changes.

```bash
pm2 delete mexc-ws
```
Completely removes a bot from PM2's management.

### Log Management

```bash
pm2 logs
```
Shows logs from all running bots in real-time—critical for debugging trading issues.

```bash
pm2 logs mexc-ws
```
Shows logs for just the specified bot.

```bash
pm2 flush
```
Clears all log files when they become too large or cluttered.

## Automatic Restarts

PM2 can automatically restart your BTQuant bots if they crash or use too much memory:

```bash
pm2 start testing_ccxt.py --interpreter=python3 --name="mexc-ws" --max-memory-restart=550M
```

This ensures your trading continues even if unexpected errors occur.

### Startup Scripts

To ensure your BTQuant bots restart if your server reboots:

```bash
pm2 startup
```

PM2 will generate and configure a startup script specific to your operating system. After running the command it provides, your bots will automatically restart after system reboots.

### Saving Your Bot Configuration

After configuring your bots:

```bash
pm2 save
```

This saves the current state of all running processes, so they can be restored after a system restart.

## Conclusion

PM2 transforms BTQuant from a collection of trading scripts into a robust, enterprise-grade trading operation. The ability to manage numerous bots across different exchanges, trading pairs, and strategies while ensuring uptime and performance monitoring is invaluable. 

For the serious algorithmic trader using BTQuant, PM2 provides the infrastructure needed to scale from experimenting with a few trading pairs to running a comprehensive, automated trading system. The combination of BTQuant's trading capabilities with PM2's process management creates a powerful platform for quantitative trading success.

Whether you're running a single bot or dozens, PM2's ease of use, robust feature set, and reliability make it the perfect companion for BTQuant traders looking to build and maintain sophisticated trading systems.