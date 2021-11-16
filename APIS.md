`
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
`

See [https://github.com/SunnyAggregator/react-coingecko](https://github.com/SunnyAggregator/react-coingecko)