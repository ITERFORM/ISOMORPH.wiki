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