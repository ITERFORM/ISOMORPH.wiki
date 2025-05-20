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