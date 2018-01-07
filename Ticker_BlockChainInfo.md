```python
import requests

stats = requests.get("https://api.blockchain.info/stats").json()
#Average Confirmation Time
AveConfoTime = requests.get("https://api.blockchain.info/charts/avg-confirmation-time?timespan=5weeks&rollingAverage=24hours&format=json").json()
#n-orphaned-blocks
NofOrphanedBlocks = requests.get("https://api.blockchain.info/charts/n-orphaned-blocks?timespan=5weeks&rollingAverage=24hours&format=json").json()
#AverageNTransaction per day
AveNTxn = requests.get("https://api.blockchain.info/charts/n-transactions-per-block?timespan=5weeks&rollingAverage=24hours&format=json").json()
#Number of unique adress
UniqueAdress = requests.get("https://api.blockchain.info/charts/n-unique-addresses?timespan=5weeks&rollingAverage=24hours&format=json").json()
#Cost per transaction percent
CostPerTxn = requests.get("https://api.blockchain.info/charts/cost-per-transaction?timespan=5weeks&rollingAverage=24hours&format=json").json()
#Total Bitcoins
ToatlBTC = requests.get("https://api.blockchain.info/charts/total-bitcoins?timespan=5weeks&rollingAverage=24hours&format=json").json()
#Total TXN fees
ToatlTxnFee = requests.get("https://api.blockchain.info/charts/transaction-fees?timespan=5weeks&rollingAverage=24hours&format=json").json()
#Transaction to trade ratio
USDTxnValue = requests.get("https://api.blockchain.info/charts/estimated-transaction-volume-usd?timespan=5weeks&rollingAverage=24hours&format=json").json()
#Market Capitalization
Capital = requests.get("https://api.blockchain.info/charts/market-cap?timespan=5weeks&rollingAverage=24hours&format=json").json()
#Miners Revenue
Revenue = requests.get("https://api.blockchain.info/charts/miners-revenue?timespan=5weeks&rollingAverage=24hours&format=json").json()

#per block
Time = stats['timestamp']
NBlock = stats["n_blocks_total"]
BlockSize = stats["blocks_size"]
difficulty = stats["difficulty"]
EstTxnVolume = stats["estimated_transaction_volume_usd"]
HashRate = stats["hash_rate"]
VolumeUSD = stats["trade_volume_usd"]
NTxn = stats["n_tx"]

#per 6h
ConfoTime = AveConfoTime["values"][0]["x"]
AveConfoTime = AveConfoTime["values"][0]["y"]

#per day
OrphanBlockTime = NofOrphanedBlocks["values"][0]["x"]
OrphanBlock = NofOrphanedBlocks["values"][0]["y"]

AveNTxnTime = AveNTxn["values"][0]["x"]
AveNTxnTime = AveNTxn["values"][0]["y"]

UniqueAdressTime = UniqueAdress["values"][0]["x"]
UniqueAdress = UniqueAdress["values"][0]["y"]

CostTxnTime = CostPerTxn["values"][0]["x"]
CostTxn = CostPerTxn["values"][0]["y"]

ToatlBTCTime = ToatlBTC["values"][0]["x"]
ToatlBTC = ToatlBTC["values"][0]["y"]

ToatlTxnFeeTime = ToatlTxnFee["values"][0]["x"]
ToatlTxnFee = ToatlTxnFee["values"][0]["y"]

USDTxnValueTime = USDTxnValue["values"][0]["x"]
USDTxnValue = USDTxnValue["values"][0]["y"]

CapitalTime = capital["values"][0]["x"]
Capital = capital["values"][0]["y"]

RevenueTime = Revenue["values"][0]["x"]
Revenue = Revenue["values"][0]["y"]
```