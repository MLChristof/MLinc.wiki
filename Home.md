Welcome to the MLinc wiki!

This github page contains some example scripts to communicate with the Oanda Rest V20 API, an autotrader
as well as some backtrading scripts.

You can set your Oanda accountID, token and other settings in a copy of the example configuration file (conf.ini).
Make sure to update the path in the scripts (most importantly in 'trader.py') and exclude this copy from your git as it contains personal data.

**Current status:**<br>
-Running live with Raspberry Pi on practice account with Python 3.6, best results on instrument [XCU_USD], granularity=H1, rrr=5, hma_window=14, min_hma_slope=0.00154, allow_simultaneous_trades=False.<br>
-The algorithm & scripts are not suitable to run on account with real money, unless your goal is to lose money.

**Background info on autotrade strategy 'Baconbuyer':**<br>
-This algorithm uses the Hull Moving Average (HMA) to go long or short on respectively a local minimum or maximum.<br>
-The Stop Loss is automatically set with each trade on the maximum/minimum of the HMA (if sl_multiplier=1 in conf.ini).<br>
-The HMA period can be set in the conf file.<br>
-The risk to return ratio (rrr) can also be set in the configuration file and is used to set the Take Profit <br>
-The lot size is calculated from the set max_exposure_percent in the conf.ini file: the percentage of your account balance you would lose per trade. The amount you win is this amount divided by rrr.<br>

**Tips:**<br>
-Use the pi's scheduler to program cron jobs (testing with 1 minute past the hour on week days)<br>
-Schedule the 'close_all_positions.py' near closing of the market to prevent holding positions over the weekend as the opening on Monday may be far beyond the set Stop Loss. 

Have fun!



