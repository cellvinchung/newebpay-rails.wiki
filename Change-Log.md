### Version 2.0

- 重構與錯誤修正

### Version 1.1

- Timestamp 由`Time.now.to_i`改為`Time.current.to_i`
- 交易查詢由`query_trade_info`改用`Newebpay::QueryTrade.new`
- 信用卡請退款由`close_fund`改用`Newebpay::CloseFund.new`
- Readme 文字修正
  - 信用卡取消授權與信用卡請退款的 `number_type` 非必填，預設為 1
  - 所有商店代號非必填，預設`config/initializers/newebpay.rb` 中的 `merchant_id`

### Version 1.0
  - 參考[5xRuby](https://github.com/5xRuby)的[spgateway-rails](https://github.com/5xRuby/spgateway-rails)、[ZneuRay](https://github.com/ZneuRay)的[spgateway_rails](https://github.com/ZneuRay/spgateway_rails)與[CalvertYang](https://github.com/CalvertYang)的[spgateway](https://github.com/CalvertYang/spgateway)而成，特此感謝前人種樹，後人才有機會造林。