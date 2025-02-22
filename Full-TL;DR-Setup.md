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
STORE::FETCH SINCE: 1739873669955
Fetched data from 2025-02-18 10:14:30+00:00 to 2025-02-18 15:16:43+00:00
✅ Copied base session to .__!__6157391a7fb6463c8cf7aefb252e1d55.session
✅ Telegram client is now connected and ready to send messages.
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

BTQuant initialized for mimic
No buy orders found after the last sell.
Free USDT: 1000.000000000
Last modified: 1739891745.6134443
2025-02-18 16:16:47.894998 BTCUSDT Data Status: DELAYED
Starting live data...
Starting WebSocket connection...
2025-02-18 16:16:53.875011 BTCUSDT Data Status: LIVE
WebSocket connection opened
Current data - Buy or Short Condition:

{'close': 95410.72, 'high': 95427.6, 'low': 95410.72, 'open': 95427.6, 'volume': 0.14322, 'datetime': datetime.datetime(2025, 2, 18, 15, 16, 55)}
Current data - Buy or Short Condition:

{'close': 95406.95, 'high': 95409.01, 'low': 95406.95, 'open': 95409.01, 'volume': 0.01921, 'datetime': datetime.datetime(2025, 2, 18, 15, 16, 56)}
Current data - Buy or Short Condition:

{'close': 95406.95, 'high': 95406.96, 'low': 95406.95, 'open': 95406.95, 'volume': 0.01911, 'datetime': datetime.datetime(2025, 2, 18, 15, 16, 57)}
Current data - Buy or Short Condition:

{'close': 95406.95, 'high': 95406.96, 'low': 95406.95, 'open': 95406.95, 'volume': 0.0122, 'datetime': datetime.datetime(2025, 2, 18, 15, 16, 58)}
Current data - Buy or Short Condition:

{'close': 95406.96, 'high': 95406.96, 'low': 95406.95, 'open': 95406.95, 'volume': 0.00115, 'datetime': datetime.datetime(2025, 2, 18, 15, 16, 59)}
Current data - Buy or Short Condition:

{'close': 95376.96, 'high': 95406.95, 'low': 95376.96, 'open': 95406.95, 'volume': 1.45468, 'datetime': datetime.datetime(2025, 2, 18, 15, 17)}
Current data - Buy or Short Condition:

{'close': 95372.18, 'high': 95376.97, 'low': 95372.17, 'open': 95376.96, 'volume': 0.20124, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 1)}
Current data - Buy or Short Condition:

{'close': 95372.18, 'high': 95372.18, 'low': 95372.17, 'open': 95372.18, 'volume': 0.0345, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 2)}
Signal after volatility filter: -1
Signal after ADX filter: -1
Kernel filter zeroed signal. signal=-1, kernel_bullish=True, kernel_bearish=False
DEBUG: Final signal = 0
Current data - Buy or Short Condition:

{'close': 95376.81, 'high': 95376.82, 'low': 95372.17, 'open': 95372.17, 'volume': 0.23881, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 3)}
Signal after volatility filter: -1
Signal after ADX filter: -1
Kernel filter zeroed signal. signal=-1, kernel_bullish=True, kernel_bearish=False
DEBUG: Final signal = 0
Current data - Buy or Short Condition:

{'close': 95382.0, 'high': 95382.0, 'low': 95376.82, 'open': 95376.82, 'volume': 0.12611, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 4)}
Signal after volatility filter: -1
Signal after ADX filter: -1
Kernel filter zeroed signal. signal=-1, kernel_bullish=True, kernel_bearish=False
DEBUG: Final signal = 0
Current data - Buy or Short Condition:

{'close': 95386.36, 'high': 95386.36, 'low': 95382.0, 'open': 95382.0, 'volume': 0.13701, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 5)}
Signal after volatility filter: 1
Signal after ADX filter: 1
DEBUG: Final signal = 1


BUY EXECUTED AT 95386.360000000

Loaded 1 buy orders after the last sell.
Calculated average_entry_price: 95386.360000000 and take_profit_price: 95577.132720000
Free USDT: 1000.000000000
Last modified: 1739891745.6134443
Calculated average_entry_price: 95386.360000000 and take_profit_price: 95577.132720000
('buy', {'exchange': 'mimic', 'account': 'binance_machinelearning', 'asset': 'BTC/USDT', 'amount': 11.0})
✅ Telegram alert sent: 
Buy Alert arrived!
Exchange: mimic
Action: buy BTC/USDT
Entry Price: 95386.360000000
Take Profit: 95577.132720000
Leverage: cross 125x
Discord response status code: 204
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95388.18, 'high': 95388.18, 'low': 95386.35, 'open': 95386.36, 'volume': 0.03351, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 6)}
Signal after volatility filter: 1
Signal after ADX filter: 1
DEBUG: Final signal = 1
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95388.18, 'high': 95388.18, 'low': 95388.17, 'open': 95388.17, 'volume': 0.03703, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 7)}
Signal after volatility filter: -1
Signal after ADX filter: -1
Kernel filter zeroed signal. signal=-1, kernel_bullish=True, kernel_bearish=False
DEBUG: Final signal = 0
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95396.93, 'high': 95396.93, 'low': 95388.18, 'open': 95388.18, 'volume': 0.28925, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 8)}
Signal after volatility filter: 0
Signal after ADX filter: 0
DEBUG: Final signal = 0
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95396.92, 'high': 95396.93, 'low': 95396.92, 'open': 95396.92, 'volume': 0.02504, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 9)}
Signal after volatility filter: -1
Signal after ADX filter: -1
DEBUG: Final signal = -1
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95396.92, 'high': 95396.93, 'low': 95396.92, 'open': 95396.92, 'volume': 0.00895, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 10)}
Signal after volatility filter: -1
Signal after ADX filter: -1
DEBUG: Final signal = -1
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95397.96, 'high': 95397.96, 'low': 95396.92, 'open': 95396.92, 'volume': 0.3515, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 11)}
Signal after volatility filter: -1
Signal after ADX filter: -1
DEBUG: Final signal = -1
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95397.96, 'high': 95397.96, 'low': 95397.95, 'open': 95397.95, 'volume': 0.00214, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 12)}
Signal after volatility filter: -1
Signal after ADX filter: -1
DEBUG: Final signal = -1
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95422.5, 'high': 95422.5, 'low': 95397.96, 'open': 95397.96, 'volume': 0.9339, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 13)}
Signal after volatility filter: 1
Signal after ADX filter: 1
Kernel filter zeroed signal. signal=1, kernel_bullish=False, kernel_bearish=True
DEBUG: Final signal = 0
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95412.45, 'high': 95422.49, 'low': 95412.45, 'open': 95422.49, 'volume': 0.66741, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 14)}
Signal after volatility filter: 1
Signal after ADX filter: 1
Kernel filter zeroed signal. signal=1, kernel_bullish=False, kernel_bearish=True
DEBUG: Final signal = 0
Response status code: 200
Response content:
 
2025-02-18 16:17:13.121969 3581473 PlaceOrder MIMIC 0.0.0.1.1065
2025-02-18 16:17:13.122043 3581473 Order parsed
2025-02-18 16:17:13.122082 3581473 |- Exchange: mimic
2025-02-18 16:17:13.122118 3581473 |- Market: spot
2025-02-18 16:17:13.122154 3581473 |- Account: binance_machinelearning
2025-02-18 16:17:13.122186 3581473 |- Action: buy
2025-02-18 16:17:13.122218 3581473 |- Asset: BTC/USDT
2025-02-18 16:17:13.122249 3581473 |- USD: 11
2025-02-18 16:17:13.122280 3581473 |- OrderType: market
2025-02-18 16:17:14.815224 3581473 Previous Balance: 0.00034459 BTC
2025-02-18 16:17:14.815303 3581473 Placing Order
2025-02-18 16:17:14.815340 3581473 |- Asset: BTC/USDT
2025-02-18 16:17:14.815373 3581473 |- Action: buy
2025-02-18 16:17:14.815404 3581473 |- Amount: 0.00011530 requested
2025-02-18 16:17:14.815435 3581473 |- Price: 95407.41000000
2025-02-18 16:17:14.815466 3581473 |- Total: 11.00047437 estimated
2025-02-18 16:17:16.043969 3581473 |- Order Confirmation ID: 17398918360437078
2025-02-18 16:17:16.650805 3581473 New Balance: 0.00045984 BTC
2025-02-18 16:17:16.954518 3581473 Processing Completed: 0:00:09.317311 seconds

DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95440.0, 'high': 95440.0, 'low': 95412.45, 'open': 95412.45, 'volume': 8.51529, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 15)}
Signal after volatility filter: 1
Signal after ADX filter: 1
Kernel filter zeroed signal. signal=1, kernel_bullish=False, kernel_bearish=True
DEBUG: Final signal = 0
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95439.99, 'high': 95440.0, 'low': 95439.99, 'open': 95440.0, 'volume': 0.07691, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 16)}
Signal after volatility filter: 1
Signal after ADX filter: 1
Kernel filter zeroed signal. signal=1, kernel_bullish=False, kernel_bearish=True
DEBUG: Final signal = 0
Discord response status code: 204
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95439.99, 'high': 95439.99, 'low': 95439.99, 'open': 95439.99, 'volume': 0.01429, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 17)}
Signal after volatility filter: 1
Signal after ADX filter: 1
Kernel filter zeroed signal. signal=1, kernel_bullish=False, kernel_bearish=True
DEBUG: Final signal = 0
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95443.88, 'high': 95443.88, 'low': 95436.82, 'open': 95439.99, 'volume': 0.74783, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 18)}
Signal after volatility filter: 1
Signal after ADX filter: 1
Kernel filter zeroed signal. signal=1, kernel_bullish=False, kernel_bearish=True
DEBUG: Final signal = 0
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95481.29, 'high': 95481.29, 'low': 95443.88, 'open': 95443.88, 'volume': 1.28247, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 19)}
Signal after volatility filter: 1
Signal after ADX filter: 1
Kernel filter zeroed signal. signal=1, kernel_bullish=False, kernel_bearish=True
DEBUG: Final signal = 0
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95481.77, 'high': 95481.77, 'low': 95481.29, 'open': 95481.29, 'volume': 0.80518, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 20)}
Signal after volatility filter: 1
Signal after ADX filter: 1
Kernel filter zeroed signal. signal=1, kernel_bullish=False, kernel_bearish=True
DEBUG: Final signal = 0
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95483.19, 'high': 95483.2, 'low': 95481.77, 'open': 95481.77, 'volume': 0.03241, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 21)}
Signal after volatility filter: 1
Signal after ADX filter: 1
Kernel filter zeroed signal. signal=1, kernel_bullish=False, kernel_bearish=True
DEBUG: Final signal = 0
DCA FUNCTION Current data - Buy or Short Condition:

{'close': 95497.98, 'high': 95497.98, 'low': 95483.2, 'open': 95483.2, 'volume': 0.48983, 'datetime': datetime.datetime(2025, 2, 18, 15, 17, 22)}
Signal after volatility filter: 1
Signal after ADX filter: 1
Kernel filter zeroed signal. signal=1, kernel_bullish=False, kernel_bearish=True
DEBUG: Final signal = 0
```