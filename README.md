[Cryptoprices API](https://apify.com/datastorm/cryptoprices-api?fpr=data)

# Crypto Price Scraper

Retrieve historical daily crypto prices, volumes and market caps.   Specify the crypto assets and time period to retrieve prices for.

- Prices and market cap are given in USD
- Daily prices are available

## Input Fields

### Symbols

Array of Symbols to retrieve prices for.  Use the ticker symbol (ex:  BTC, ETH, BCH, LTC, etc)

### Days

Data up to number of days ago (eg. 1,14,30,max).  Use max to retrieve all available dates

## Output Fields

The output dataset contains the following fields:

- Symbol: crypto asset symbol (eg. BTC)
- Date: date of the record
- Price: price of the asset for a particular date
- Volume: trading volume of the asset for a particular date
- Market Cap: market cap of the asset for a particular date