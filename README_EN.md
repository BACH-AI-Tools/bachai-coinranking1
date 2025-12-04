# Coinranking1 MCP Server

English | [简体中文](./README.md) | [繁體中文](./README_ZH-TW.md)

An MCP server for accessing Coinranking1 API.

## 🚀 Quick Start with EMCP Platform

**[EMCP](https://sit-emcp.kaleido.guru)** is a powerful MCP server management platform that allows you to quickly use various MCP servers without manual configuration!

### Quick Start:

1. 🌐 Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)**
2. 📝 Register and login
3. 🎯 Go to **MCP Marketplace** to browse all available MCP servers
4. 🔍 Search or find this server (`bach-coinranking1`)
5. 🎉 Click the **"Install MCP"** button
6. ✅ Done! You can now use it in your applications

### EMCP Platform Advantages:

- ✨ **Zero Configuration**: No need to manually edit config files
- 🎨 **Visual Management**: Easy-to-use GUI for managing all MCP servers
- 🔐 **Secure & Reliable**: Centralized API key and authentication management
- 🚀 **One-Click Install**: Rich selection of servers in MCP Marketplace
- 📊 **Usage Statistics**: Real-time service call monitoring

Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)** now to start your MCP journey!


---

## Introduction

This is an MCP server for accessing the Coinranking1 API.

- **PyPI Package**: `bach-coinranking1`
- **Version**: 1.0.0
- **Transport Protocol**: stdio


## 安装

### 从 PyPI 安装:

```bash
pip install bach-coinranking1
```

### 从源码安装:

```bash
pip install -e .
```

## 运行

### 方式 1: 使用 uvx（推荐，无需安装）

```bash
# 运行（uvx 会自动安装并运行）
uvx --from bach-coinranking1 bach_coinranking1

# 或指定版本
uvx --from bach-coinranking1@latest bach_coinranking1
```

### 方式 2: 直接运行（开发模式）

```bash
python server.py
```

### 方式 3: 安装后作为命令运行

```bash
# 安装
pip install bach-coinranking1

# 运行（命令名使用下划线）
bach_coinranking1
```

## Configuration

### API Authentication

This API requires authentication. Please set environment variable:

```bash
export API_KEY="your_api_key_here"
```

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `API_KEY` | API Key | Yes |
| `PORT` | N/A | No |
| `HOST` | N/A | No |



### Using with Cursor

Edit Cursor MCP config file `~/.cursor/mcp.json`:


```json
{
  "mcpServers": {
    "bach-coinranking1": {
      "command": "uvx",
      "args": ["--from", "bach-coinranking1", "bach_coinranking1"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### Using with Claude Desktop

Edit Claude Desktop config file `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "bach-coinranking1": {
      "command": "uvx",
      "args": ["--from", "bach-coinranking1", "bach_coinranking1"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```


## 可用工具

此服务器提供以下工具:


### `get_trending_coins`

Get a list of trending coins. Trending coins are ranked dynamically based on user engagement and popularity. By default, the API returns the top 50 trending coins along with the price of each trending coin in USD. The response not only returns a list of coins, but also statistics regarding the requested list, such as the volume in the last 24 hours.

**端点**: `GET /coins/trending`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, in which all the prices are calculated. This includes the price, the change and the sparkline. Defaults to US Dollar Default value: yhjMzLPhuIDl

- `timePeriod` (string): By setting the timeperiod the change percentage and sparkline in the response will be calculated accordingly Default value: 24h Allowed values: 3h 24h 7d 30d 3m 1y 3y 5y

- `tiers` (array): We seperate coins into three tiers. With this parameter you can filter coins on the tiers you need. Read more about out our tiers in our methodology Array parameters should be suffixed with brackets. Example: ?tiers[]=1&tiers[]=2.

- `limit` (number): Limit. Used for pagination. Default value: 50 Size range: 0-100

- `offset` (number): Offset. Used for pagination. Default value: 0



---


### `get_blockchain_uuid_by_contract_address`

Find a specific coin by the contract address on its blockchain. We use the term contract address, but the name differs per ecosystem. For example, in Ethereum, it's called a smart contract address, others call it a token address, assetID, or something else.

**端点**: `GET /blockchain/{blockchain}/{address}`


**参数**:

- `blockchain` (string) *必需*: Name of the blockchain you want to request. You can find a list of all possible values by making a request to our blockchains endpoint.

- `address` (string) *必需*: Address of the token you want to request. This is the same address as is used on the blockchain the token is minted on. For example, the Tether (USDT) contract address on Ethereum is 0xdac17f958d2ee523a2206206994597c13d831ec7. In our case, the address is case-insensitive.



---


### `get_blockchain_details`

Find a blockchain

**端点**: `GET /blockchain/{name}`


**参数**:

- `name` (string) *必需*: Name of the blockchain you want to request. You can find a list of all possible values by making a request to blockchains endpoint.



---


### `get_blockchains`

Get a list of all blockchains. You can use the names in the list to request more details about a specific blockchain in our blockchain details endpoint, and you can use our Get UUID by contract address endpoint to find out if we have listed a specific token on one of these chains.

**端点**: `GET /blockchains`



---


### `get_bulk_data_of_all_coins`

$237

**端点**: `GET /bulk/coins`



---


### `get_search_suggestions`

Search suggestions are a quick and easy way to find data on coinranking. The endpoint only accepts one parameter; a query. With this query you can find currencies (including fiat), exchanges and markets, by their symbol or name. The response always returns a set of the most prominent coins, exchanges and markets matching your query.

**端点**: `GET /search-suggestions`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, in which the coin prices are calculated. Defaults to US Dollar Default value: yhjMzLPhuIDl

- `query` (string): Value to search on



---


### `get_list_of_tags`

Get a list of all our tags. Each tag provides insights into the number of coins it encompasses, along with market-specific statistics like volume and market capitalization. The tags can also be used in the coins endpoint as a filter.

**端点**: `GET /tags`


**参数**:

- `referenceCurrencyUuid` (string): UUID of coin (either fiat or crypto), the price of the reference currency is used in all the values that represent a price, e.g. 24hVolume and marketCap. Defaults to US Dollar, but you can use any coin. You can find UUIDs for reference currencies in any coin endpoint, including a convenient dedicated reference currency endpoint Default value: yhjMzLPhuIDl

- `timePeriod` (string): Time period where the change and sparkline are based on Default value: 24h Allowed values: 1h 3h 12h 24h 7d 30d 3m 1y 3y 5y



---


### `get_tag_details`

Find information about a specific tag. On Coinranking, we use this data on our [coin categories page.](https://coinranking.com/categories)

**端点**: `GET /tag/{slug}`


**参数**:

- `referenceCurrencyUuid` (string): UUID of coin (either fiat or crypto), the price of the reference currency is used in all the values that represent a price, e.g. 24hVolume and marketCap. Defaults to US Dollar, but you can use any coin. You can find UUIDs for reference currencies in any coin endpoint, including a convenient dedicated reference currency endpoint Default value: yhjMzLPhuIDl

- `timePeriod` (string): Time period where the change and sparkline are based on Default value: 24h Allowed values: 1h 3h 12h 24h 7d 30d 3m 1y 3y 5y

- `slug` (string) *必需*: Slug of the tag you want to request. Consult the tags endpoint for possible slug values.



---


### `get_bitcoin_dominance_history`

Get a list of bitcoin dominance history along with the bitcoin market capitalization data.  On Coinranking, we use this endpoint on our [bitcoin dominance chart. ](https://coinranking.com/#bitcoin-dominance) On Coinranking, we use this endpoint on our [global trading volume chart.](https://coinranking.com/#global-trading-volume)  On Coinranking, we use this endpoint on our [global market cap chart](https://coinranking.com/#global-market-cap).

**端点**: `GET /stats/bitcoin-dominance-history`


**参数**:

- `referenceCurrencyUuid` (string): UUID of coin (either fiat or crypto), in which all the market caps are calculated. Defaults to US Dollar, but you can use any coin. You can find UUIDs for reference currencies in any coin endpoint, including a convenient dedicated reference currency endpoint Default value: yhjMzLPhuIDl

- `timePeriod` (string): Timeperiod where the percentage and marketCap are based on Default value: 24h Allowed values: 1h 3h 12h 24h 7d 30d 3m 1y 3y 5y Default value: day Allowed values: day week month



---


### `get_global_trading_volume_history`

With the global trading volume history endpoint, you can retrieve historical cryptocurrency trading data, enabling you to analyze market trends and track cryptocurrency trading activity over time.  On Coinranking, we use this endpoint on our [global trading volume chart.](https://coinranking.com/#global-trading-volume)  On Coinranking, we use this endpoint on our [global market cap chart](https://coinranking.com/#global-market-cap).

**端点**: `GET /stats/global-trading-volumes`


**参数**:

- `referenceCurrencyUuid` (string): UUID of coin (either fiat or crypto), in which all the market caps are calculated. Defaults to US Dollar, but you can use any coin. You can find UUIDs for reference currencies in any coin endpoint, including a convenient dedicated reference currency endpoint Default value: yhjMzLPhuIDl

- `interval` (string): The interval determines the time period over which each trading volume item is calculated. day: the total volume traded in a single day, week: the total volume traded over a week, month: the total volume traded over an entire month Default value: day Allowed values: day week month

- `limit` (number): Limit. Limit the amount of time periods for which the intervalVolume are retrieved. For example, when interval=day and limit is 10, data will be returned for the last 10 days. Default value: 50 Size range: 1-1000



---


### `get_global_market_cap_history`

With the global market caps history endpoint, you can retrieve historical cryptocurrency market capitalization data, enabling you to analyze trends and track market performance over time.  On Coinranking, we use this endpoint on our [global market cap chart](https://coinranking.com/#global-market-cap).

**端点**: `GET /stats/global-market-caps`


**参数**:

- `referenceCurrencyUuid` (string): UUID of coin (either fiat or crypto), in which all the market caps are calculated. Defaults to US Dollar, but you can use any coin. You can find UUIDs for reference currencies in any coin endpoint, including a convenient dedicated reference currency endpoint Default value: yhjMzLPhuIDl

- `timePeriod` (string): Timeperiod where the marketCap are based on Default value: 24h Allowed values: 1h 3h 12h 24h 7d 30d 3m 1y 3y 5y



---


### `get_global_stats`

These global statistics tell about the data available on coinranking.

**端点**: `GET /stats`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, in which all the prices are calculated. Defaults to US Dollar Default value: yhjMzLPhuIDl



---


### `get_stats_for_selection_of_coins`

Get stats for a selection of coins.

**端点**: `GET /stats/coins`


**参数**:

- `referenceCurrencyUuid` (string): UUID of coin (either fiat or crypto), in which all the prices are calculated. Defaults to US Dollar, but you can use any coin. You can find UUIDs for reference currencies in any coin endpoint, including a convenient dedicated reference currency endpoint. Default value: yhjMzLPhuIDl

- `timePeriod` (string): Negative changes, positive changes and the change in market cap are influenced by the time period. Default value: 24h Allowed values: 1h 3h 12h 24h 7d 30d 3m 1y 3y 5y

- `uuids` (array): UUIDs to filter the list on. If you know the UUIDs of the coins you want to fetch, you can use this filter to get the specific coins. Uuids does not work in combination with tags. If you use both filters, the tag filter takes precedence. Array parameters should be suffixed with brackets. Example: ?uuids[]=razxDUgYGNAdQ&uuids[]=Qwsogvtv82FCd.

- `tags` (string): Example value: defi



---


### `get_exchange_markets`

Find markets on a specific exchange. On Coinranking, we use this endpoint on our [exchange markets page](https://coinranking.com/exchange/-zdvbieRdZ+binance/markets). This endpoint requires the **ultra** plan or higher.

**端点**: `GET /exchange/{uuid}/markets`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, which rate is used to calculate the volume. Defaults to US Dollar Default value: yhjMzLPhuIDl

- `limit` (number): Limit. Used for pagination Default value: 50 Size range: 0-100

- `offset` (number): Offset. Used for pagination Default value: 0

- `orderBy` (string): Index to sort on. Default is 24h volume. Default value: 24hVolume Allowed values: 24hVolume price

- `orderDirection` (string): Order in ascending or descending order Default value: desc Allowed values: desc asc

- `uuid` (string) *必需*: UUID of the exchange you want to request markets for



---


### `get_exchange_coins`

Find coins listed on a specific exchange. This endpoint requires the **ultra** plan or higher.

**端点**: `GET /exchange/{uuid}/coins`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, which rate is used to calculate the volume. Defaults to US Dollar Default value: yhjMzLPhuIDl

- `limit` (number): Limit. Used for pagination Default value: 50 Size range: 0-100

- `offset` (number): Offset. Used for pagination Default value: 0

- `orderBy` (string): Index to sort on. Default is 24h volume Default value: 24hVolume Allowed values: 24hVolume price numberOfMarkets

- `orderDirection` (string): Order in ascending or descending order Default value: desc Allowed values: asc desc

- `uuid` (string) *必需*: UUID of the exchange you want to request



---


### `get_exchanges`

Get a list of exchanges. Exchanges are ranked based on their trading volume in the last 24 hours. This endpoint requires the **ultra** plan or higher.

**端点**: `GET /exchanges`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, in which all the prices are calculated. Defaults to US Dollar Default value: yhjMzLPhuIDl

- `uuids` (array): Exchange UUIDs to filter the exchanges on. Array parameters should be suffixed with brackets. Example: ?uuids[]=-zdvbieRdZ&uuids[]=8FXHCkosV.

- `limit` (number): Limit. Used for pagination. Only usable when no filters are applied Default value: 50 Size range: 0-100

- `offset` (number): Offset. Used for pagination. Only usable when no filters are applied Default value: 0

- `orderBy` (string): Order by either 24h volume, number of markets or latest ticker. Ordering can only be done when no filters are applied Default value: 24hVolume Allowed values: 24hVolume numberOfMarkets lastTickerCreatedAt

- `orderDirection` (string): Applies direction to the orderBy query, which can be in ascending or descending order. Only usable when no filters are applied Default value: desc Allowed values: desc asc



---


### `get_exchange`

Find information on a specific exchange listed on coinranking. An exchange is a place where cryptocurrencies are traded. This endpoint requires the **ultra** plan or higher.

**端点**: `GET /exchange/{uuid}`


**参数**:

- `uuid` (string) *必需*: UUID of the exchange you want to request

- `referenceCurrencyUuid` (string): UUID of reference currency, which rate is used to calculate the volume. Defaults to US Dollar Default value: yhjMzLPhuIDl

- `referenceCurrencyUuid` (string): UUID of reference currency, which rate is used to calculate the volume. Defaults to US Dollar Default value: yhjMzLPhuIDl



---


### `get_exchange_new_coins`

Retrieve the latest coin listings on a specific exchange. On Coinranking, we use this endpoint on our [exchange new coin listings page](https://coinranking.com/exchange/-zdvbieRdZ+binance/new-coins).

**端点**: `GET /exchange/{uuid}/coins/new`


**参数**:

- `referenceCurrencyUuid` (string): UUID of coin (either fiat or crypto), in which all the market caps are calculated. Defaults to US Dollar, but you can use any coin. You can find UUIDs for reference currencies in any coin endpoint, including a convenient dedicated reference currency endpoint.

- `uuid` (string) *必需*: UUID of the exchange you want to request

- `referenceCurrencyUuid` (string): UUID of reference currency, which rate is used to calculate the volume. Defaults to US Dollar Default value: yhjMzLPhuIDl



---


### `get_coin_rank_history`

With the coin ranks endpoint you can check out how a coin was ranked throughout its existence. We have different rankings available for coins; by [market cap](https://support.coinranking.com/article/104-why-do-we-rank-on-market-cap) (which is also the default ranking on coinranking.com), but also by 24 hour volume moving sum, by their sheer price in USD or in the [fully diluted market cap](https://support.coinranking.com/article/27-coinranking-terminology).

**端点**: `GET /coin/{uuid}/rank-history`


**参数**:

- `interval` (string): The interval determines the time period over which each rank item is determined. Default value: day Allowed values: hour day week month

- `limit` (number): Limit. Limit the amount of time periods for which the ranks are retrieved. For example, when interval=hour and limit is 10, data will be returned for the last 10 hours. Default value: 50 Size range: 0-5000

- `uuid` (string) *必需*: UUID of the coin you want to request the market cap data for. A UUID is our unique identifier for each coin. You can find them in all our coin endpoints, or look them up in the find UUID page.



---


### `get_coin_markets`

Find markets on different exchanges that trade a specific coin. This endpoint requires the **ultra** plan or higher.

**端点**: `GET /coin/{uuid}/markets`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, which rate is used to calculate the volume. Defaults to US Dollar Default value: yhjMzLPhuIDl

- `limit` (number): Limit. Used for pagination Default value: 50 Size range: 0-100

- `offset` (number): Offset. Used for pagination Default value: 0

- `orderBy` (string): Index to sort on. Default is 24h volume. Default value: 24hVolume Allowed values: 24hVolume price

- `orderDirection` (string): Order in ascending or descending order Default value: desc Allowed values: desc asc

- `uuid` (string) *必需*: UUID of the coin you want to request markets for



---


### `get_coin_ohlc_data`

Get OHLCV (Open High Low Close Volume) data for the coin throughout time. This endpoint requires the **ultra** plan or higher.

**端点**: `GET /coin/{uuid}/ohlc`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, in which all the prices are calculated. Defaults to US Dollar. Default value: yhjMzLPhuIDl

- `interval` (string): The interval determines the time period over which each OHLC item is determined. Default value: day Allowed values: minute 5minutes hour 8hours day week month

- `limit` (number): Limit the amount of time periods for which the OHLC data is retrieved. For example, when interval=hour and limit is 10, data will be returned for the last 10 hours. Default value: 50 Size range: 0-100

- `uuid` (string) *必需*: UUID of the coin you want to request. UUIDs of coins can be found using the Get coins endpoint or by checking the URL on coinranking.com, e.g. https://coinranking.com/coin/Qwsogvtv82FCd+bitcoin-btc is the URL for Bitcoin, and the part before the + (Qwsogvtv82FCd) is the UUID.



---


### `get_coin_market_cap_history`

With the coin market-caps endpoint you can check out a coin's historical market cap. The market cap for each coin is determined by the latest price for one coin, multiplied by the amount of coins in circulation.

**端点**: `GET /coin/{uuid}/market-cap-history`


**参数**:

- `interval` (string): The interval determines the time period over which each market cap item is determined. Default value: day Allowed values: hour day week month

- `limit` (number): Limit. Limit the amount of time periods for which the marketCaps are retrieved. For example, when interval=hour and limit is 10, data will be returned for the last 10 hours. Default value: 50 Size range: 0-5000

- `uuid` (string) *必需*: UUID of the coin you want to request the market cap data for. A UUID is our unique identifier for each coin. You can find them in all our coin endpoints, or look them up in the find UUID page.



---


### `get_coin_gains_and_losses`

Find gains and losses data for a specific coin over different time intervals. On Coinranking we use this endpoint on our coin detail page.

**端点**: `GET /coin/{uuid}/gains-and-losses`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, in which all the prices are calculated. Defaults to US Dollar. Default value: yhjMzLPhuIDl

- `interval` (string): Time interval for the gains and losses calculation. Default value: day Allowed values: day week month

- `limit` (number): Number of gains and losses entries to return. Default value: 50 Size range: 0-100

- `uuid` (string) *必需*: UUID of the coin you want to request. UUIDs of coins can be found using the Get coins endpoint or by checking the URL on coinranking.com, e.g. https://coinranking.com/coin/Qwsogvtv82FCd+bitcoin-btc is the URL for Bitcoin, and the part before the + (Qwsogvtv82FCd) is the UUID.



---


### `get_coin_price`

With the price endpoint the price can be requested for a specific coin on a specific time. The response is just a single price nearest to the requested time, including its timestamp.

**端点**: `GET /coin/{uuid}/price`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency. This is the currency the price is shown in, which defaults to US Dollar Default value: yhjMzLPhuIDl

- `timestamp` (number): Timestamp. Epoch timestamp in seconds. If it is not provided this endpoint will get the latest price

- `uuid` (string) *必需*: UUID of the coin you need the price



---


### `get_coin_price_history`

Coinranking keeps track of prices on all listed assets. The history endpoint lists prices and their timestamp for the requested time period, useful for making a chart.

**端点**: `GET /coin/{uuid}/history`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, in which all the prices are calculated. Defaults to US Dollar Default value: yhjMzLPhuIDl

- `timePeriod` (string): Timeperiod where the change and history are based on Default value: 24h Allowed values: 3h 24h 7d 30d 3m 1y 3y 5y

- `uuid` (string) *必需*: UUID of the coin you want to request



---


### `get_coins`

Get a list of coins. Coins are by default ordered by their rank, which - somewhat simplified - means that they are ordered on marketcap. The response not only returns a list of coins, but also statistics regarding the requested list, such as the volume in the last 24 hours.

**端点**: `GET /coins`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, in which all the prices are calculated. This includes the price, the change and the sparkline. Defaults to US Dollar Default value: yhjMzLPhuIDl

- `timePeriod` (string): By setting the timeperiod the change percentage and sparkline in the response will be calculated accordingly Default value: 24h Allowed values: 3h 24h 7d 30d 3m 1y 3y 5y

- `symbols` (array): Symbols to filter the list on. Array parameters should be suffixed with brackets. Example: ?symbols[]=BTC&symbols[]=ETH.

- `uuids` (array): UUIDs to filter the list on. If you know the UUIDs of the coins you want to fetch, you can use this filter to get the specific coins. Array parameters should be suffixed with brackets. Example: ?uuids[]=razxDUgYGNAdQ&uuids[]=Qwsogvtv82FCd.

- `tiers` (array): We seperate coins into three tiers. With this parameter you can filter coins on the tiers you need. Read more about out our tiers in our methodology Array parameters should be suffixed with brackets. Example: ?tiers[]=1&tiers[]=2.

- `tags` (array): Tags to filter the list on. Allowed values: defi, stablecoin, nft, dex, exchange, staking, dao, meme, privacy Array parameters should be suffixed with brackets. Example: ?tags[]=defi&tags[]=nft.

- `orderBy` (string): Index to order by. All sortings excluding listedAt still take our different tiers of coins into account, read more about it in our methodology. Default value: marketCap Allowed values: price marketCap 24hVolume change listedAt

- `orderDirection` (string): Applies direction to the orderBy query, which can be in ascending or descending order. Default value: desc Allowed values: desc asc

- `limit` (number): Limit. Used for pagination. Default value: 50 Size range: 0-100

- `offset` (number): Offset. Used for pagination. Default value: 0



---


### `get_coin`

Find information about a specific coin.

**端点**: `GET /coin/{uuid}`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, in which all the prices are calculated. Defaults to US Dollar Default value: yhjMzLPhuIDl

- `timePeriod` (string): Time period where the change and sparkline are based on Default value: 24h Allowed values: 24h 7d 30d

- `uuid` (string) *必需*: UUID of the coin you want to request. UUIDs of coins can be found using the Get coins endpoint or by checking the URL on coinranking.com, e.g. https://coinranking.com/coin/Qwsogvtv82FCd+bitcoin-btc is the URL for Bitcoin, and the part before the + (Qwsogvtv82FCd) is the UUID.



---


### `get_coin_fiat_price`

The coin fiat prices endpoint provides real-time cryptocurrency prices in all available fiat currencies, including USD, EUR, GBP, and more. These fiat currencies act as reference currencies in our system, forming the basis for conversions. To learn more about how reference currencies work, see our [reference currencies endpoint.](https://developers.coinranking.com/api/documentation/reference-currencies)

**端点**: `GET /coin/{uuid}/fiat-prices`


**参数**:

- `uuid` (string) *必需*: UUID of the coin you need the price



---


### `get_coin_modifiers`

Get the modifiers of a coin's supply and their balance. This endpoint requires the **ultra** plan or higher.

**端点**: `GET /coin/{uuid}/modifiers`


**参数**:

- `limit` (number): Limit. Used for pagination Default value: 50 Size range: 0-100

- `offset` (number): Offset. Used for pagination Default value: 0

- `uuid` (string) *必需*: UUID of the coin you want to request the modifiers for



---


### `get_coin_supply_history`

With the coin supplies endpoint you can check out a coin's historical amount of supplies. You can [read more about supplies in our FAQ.](https://support.coinranking.com/article/108-what-is-the-coin-supply)

**端点**: `GET /coin/{uuid}/supply-history`


**参数**:

- `interval` (string): The interval determines the time period over which each supply item is determined. Default value: day Allowed values: hour day week month

- `limit` (string): Limit. Limit the amount of time periods for which the supplies are retrieved. For example, when interval=hour and limit is 10, data will be returned for the last 10 hours. Default value: 50 Size range: 0-5000

- `uuid` (string) *必需*: UUID of the coin you want to request the supply for



---


### `get_coin_issuance_blockchains`

Get the issuance blockchains on which the coin is issued. This endpoint requires the **ultra** plan or higher.

**端点**: `GET /coin/{uuid}/issuance-blockchains`


**参数**:

- `limit` (number): Limit. Used for pagination Default value: 50 Size range: 0-100

- `offset` (number): Offset. Used for pagination Default value: 0

- `uuid` (string) *必需*: UUID of the coin you want to request the blockchains for



---


### `get_coin_exchanges`

Find exchanges where a specific coin can be traded. This endpoint requires the **ultra** plan or higher.

**端点**: `GET /coin/{uuid}/exchanges`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, which rate is used to calculate the volume. Defaults to US Dollar Default value: yhjMzLPhuIDl

- `limit` (number): Limit. Used for pagination Default value: 50 Size range: 0-100

- `offset` (number): Offset. Used for pagination Default value: 0

- `orderBy` (string): Index to order by. Default is 24h volume. Default value: 24hVolume Allowed values: 24hVolume price

- `orderDirection` (string): Order in ascending or descending order Default value: desc Allowed values: desc asc

- `uuid` (string) *必需*: UUID of the coin you want to request exchanges for



---


### `get_exchanges_index`

List of all exchanges currently available on Coinranking, for indexing purposes. This endpoint requires the **ultra** plan or higher.

**端点**: `GET /indexes/exchanges`



---


### `get_coins_index`

List of all coins currently available on coinranking, for indexing purposes. This endpoint requires the **ultra** plan or higher.

**端点**: `GET /indexes/coins`



---


### `get_market`

Find information on a specific market listed on Coinranking. This endpoint requires the **ultra** plan or higher.

**端点**: `GET /market/{uuid}`


**参数**:

- `referenceCurrencyUuid` (string): Uuid of reference currency, in which all the prices are calculated. Defaults to US Dollar Default value: yhjMzLPhuIDl

- `uuid` (string) *必需*: Uuid of the market you want to request



---


### `get_reference_currencies`

Get a list of reference currencies, which can be used as reference for coins. The response includes all the essentials for this use-case, such as the symbol (e.g. USD) and - if available - the sign (e.g. $).

**端点**: `GET /reference-currencies`


**参数**:

- `types` (array): A currency is one of three types: coin (e.g. Bitcoin, Ethereum, etc.), fiat (US Dollar, Euro, Yen, etc.) or a denominator (e.g. Satoshi). Filter the response by providing one or more types Allowed values: coin, fiat, denominator Array parameters should be suffixed with brackets. Example: ?types[]=coin&types[]=fiat.

- `limit` (number): Limit. Used for pagination Default value: 20 Size range: 0-100

- `offset` (number): Offset. Used for pagination Default value: 0



---


### `get_markets`

Get a list of markets. Markets are ranked by their volume over the last 24 hours. Use our filters to get a subset of the markets. This endpoint requires the **ultra** plan or higher.

**端点**: `GET /markets`


**参数**:

- `referenceCurrencyUuid` (string): UUID of reference currency, in which all the prices are calculated. Defaults to US Dollar Default value: yhjMzLPhuIDl

- `currencyUuid` (string): Filter markets with specific currency as either base or quote. Specifying a currencyUuid will also alter how prices are shown: By default all the markets will show the price of the base in the reference currency (e.g. an ETH/BTC market will show the price of ETH). By specifying a currencyUuid the prices of this currency will always be shown, disregarding whether or not this currency represents the base or the quote in the market (e.g. by specifying BTC as currency, both ETH/BTC as BTC/USD market

- `toCurrencyUuid` (string): Filter markets with specific currency as either base or quote. The toCurrencyUuid will not alter how the prices will be shown, but will keep the base price. This can be combined with the currencyUuid variable to get specific markets.

- `baseCurrencyUuid` (string): Filter markets with specific currency as base

- `quoteCurrencyUuid` (string): Filter markets with specific currency as quote

- `limit` (number): Limit. Used for pagination. Only usable when no filters are applied Default value: 50 Size range: 0-100

- `offset` (number): Offset. Used for pagination only usable when no filters are applied Default value: 0

- `orderBy` (string): Sort by either 24h volume or price. Only usable when no filters are applied Default value: 24hVolume Allowed values: 24hVolume price

- `orderDirection` (string): Sort in ascending or descending order. Only usable when no filters are applied. Default value: desc Allowed values: desc asc



---



## Tech Stack

- **Transport Protocol**: stdio
- **HTTP Client**: httpx


## License

MIT License - See [LICENSE](./LICENSE) file for details.

## Development

This server is generated by [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) tool.

Version: 1.0.0
