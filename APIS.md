## Coingecko x sunny

```
curl 'https://api.coingecko.com/api/v3/simple/price?ids=bitcoin%2Cftx-token%2Cethereum%2Csaber%2Cserum%2Cterra-luna%2Csolana&vs_currencies=usd' \
  -H 'authority: api.coingecko.com' \
  -H 'user-agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/95.0.4638.69 Safari/537.36' \
  -H 'accept: */*' \
  -H 'sec-gpc: 1' \
  -H 'origin: https://app.sunny.ag' \
  -H 'sec-fetch-site: cross-site' \
  -H 'sec-fetch-mode: cors' \
  -H 'sec-fetch-dest: empty' \
  -H 'referer: https://app.sunny.ag/' \
  -H 'accept-language: en-US,en;q=0.9' \
  -H 'if-none-match: W/"18bacfa5de1887034d2787cb76be306f"' \
  --compressed
```

See [https://github.com/SunnyAggregator/react-coingecko](https://github.com/SunnyAggregator/react-coingecko)

##ExchangeRatesAPi IO (backoffice, 250/month

```
http://api.exchangeratesapi.io/v1/
```

[http://api.exchangeratesapi.io/v1/2021-11-20?access_key=7d4372d1fed613740d89636b078d3c98&symbols=usd](http://api.exchangeratesapi.io/v1/2021-11-20?access_key=7d4372d1fed613740d89636b078d3c98&symbols=usd)

```
curl 'http://api.exchangeratesapi.io/v1/2021-11-19?access_key=7d4372d1fed613740d89636b078d3c98&symbols=usd'
```

```
curl 'http://api.exchangeratesapi.io/v1/2021-11-19?access_key=7d4372d1fed613740d89636b078d3c98&symbols=usd'
{"success":true,"timestamp":1637366399,"historical":true,"base":"EUR","date":"2021-11-19","rates":{"USD":1.128026}}
```

```
curl 'http://api.exchangeratesapi.io/v1/2021-11-19?access_key=7d4372d1fed613740d89636b078d3c98&symbols=usd' {"success":true,"timestamp":1637366399,"historical":true,"base":"EUR","date":"2021-11-19","rates":{"USD":1.128026}}
```

API Key : `7d4372d1fed613740d89636b078d3c98`
Endpoint: `http://api.exchangeratesapi.io/v1/latest?access_key=7d4372d1fed613740d89636b078d3c98`

See [https://manage.exchangeratesapi.io/quickstart](https://exchangeratesapi.io/)


### APE Board

curl 'https://api.apeboard.finance/beefyArbitrum/0x68Ee959F2c67Ae3b93e9919cFF06905C74Fabf1c'   -H 'passcode: 5a102a34f60fa7ec9d643a8a0e72cab9'
curl 'https://api.apeboard.finance/wallet/matic/0xd4c8c58e8a69dd71249b4b29350a847d67e00caf' -H 'passcode: 5a102a34f60fa7ec9d643a8a0e72cab9'

curl 'https://api.apeboard.finance/transaction-history/matic/0xd4c8c58e8a69dd71249b4b29350a847d67e00caf' -H 'passcode: 5a102a34f60fa7ec9d643a8a0e72cab9' 
