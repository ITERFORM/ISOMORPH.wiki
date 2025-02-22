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

## Now to Configure ur First EXChange for Livetrading:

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






## Quick way for Framework itself below:

- git clone https://github.com/itsXactlY/BTQuant.git
- cd BTQuant
- python3 -m venv .btq
- source .btq/bin/activate
- cd dependencies
- pip install setuptools wheel
- pip install .
- cd BTQ_Exchanges
- pip install .
- cd ../fastquant
- pip install .


Optional for C++ PyBinding MsSQL Adapter

- cd Optional/MsSQL_CPP
- pip install -r requirements.txt
- python setup.py build_ext --inplace
- cd ../..

---

### **For Backtesting:**
```bash
python3 Crypto_CCXT_BollingerBands.py
```

### **For Forward/Live Trading:**
- **Setup**: Copy `dontcommit.py.template` to `dontcommit.py` and fill in the identification strings from your JackRabbitRelay setup, or Privatekey for Web3 Access.
- **Run Forward/Live Trading on Binance:**
```bash
python3 __LIVE__Binance.py
```
- **Run Forward/Live Trading on PancakeSwap:**
```bash
python3 __LIVE__PancakeSwap.py
```
