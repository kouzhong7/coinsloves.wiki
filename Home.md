

请务必在header中设置user agent为 'User-Agent': 'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.71 Safari/537.36'

symbol 规则： 基础币种+计价币种。如BTC/USDT，symbol为btcusdt；ETH/BTC， symbol为ethbtc。以此类推

接口列表
接口数据类型	请求方法	类型	描述	需要验签
市场行情	GET /market/history/kline	GET	K线	N
市场行情	GET /market/detail/merged	GET	滚动24小时交易和最优报价聚合行情(单个symbol)	N
市场行情	GET /market/tickers	GET	全部symbol的交易行情	N
市场行情	GET /market/depth	GET	市场深度行情（单个symbol）	N
市场行情	GET /market/trade	GET	单个symbol最新成交记录	N
市场行情	GET /market/history/trade	GET	单个symbol批量成交记录	N
市场行情	GET /market/detail	GET	滚动24小时交易聚合行情(单个symbol)	N
交易品种信息	GET /v1/common/symbols	GET	交易品种的计价货币和报价精度	N
交易品种信息	GET /v1/common/currencys	GET	交易币种列表	N
系统信息	GET /v1/common/timestamp	GET	查询当前系统时间	N
账户信息	GET /v1/account/accounts	GET	查询用户的所有账户状态	Y
账户信息	GET /v1/account/accounts/{account-id}/balance	GET	查询指定账户余额	Y
交易	POST/v1/order/orders/place	POST	下单	Y
交易	POST/v1/order/orders/{order-id}/submitcancel	POST	按order-id撤销一个订单	Y
交易	POST /v1/order/orders/batchcancel	POST	按order_id, 批量撤销订单（up to 50)	Y
交易	POST /v1/order/orders/batchCancelOpenOrders	POST	按订单条件批量撤销订单（up to 100)	Y
用户订单信息	GET /v1/order/orders/{order-id}	GET	根据order-id查询订单详情	Y
用户订单信息	GET /v1/order/orders/{order-id}/matchresults	GET	根据order-id查询订单的成交明细	Y
用户订单信息	GET /v1/order/orders	GET	查询用户当前委托、或历史委托订单 (up to 100)	Y
用户订单信息	GET /v1/order/matchresults	GET	查询用户当前成交、历史成交	Y
用户订单信息	GET /v1/order/openOrders	GET	查询用户当前未成交订单 (up to 500)	Y
充提币	POST /v1/dw/withdraw/api/create	POST	申请提币	Y
充提币	POST /v1/dw/withdraw-virtual/{withdraw-id}/cancel	POST	撤销提币申请	Y
充提币	GET /v1/query/deposit-withdraw	GET	查询充提记录	Y
杠杆交易	POST /v1/dw/transfer-in/margin	POST	从币币交易账户划转至杠杆账户	Y
杠杆交易	POST /v1/dw/transfer-out/margin	POST	从杠杆账户划转至币币交易账户	Y
杠杆交易	POST /v1/margin/orders	POST	申请借贷	Y
杠杆交易	POST /v1/margin/orders/{order-id}/repay	POST	归还借贷	Y
杠杆交易	GET /v1/margin/loan-orders	GET	查询借贷记录	Y
杠杆交易	GET /v1/margin/accounts/balance	GET	查询杠杆账户余额	Y
ETF换入换出	GET /etf/swap/config	GET	ETF换入换出的基本信息，ETF换入换出状态，以及ETF的成分结构。	Y
ETF换入换出	POST/etf/swap/in	POST	用户可以通过该接口换入一定数量的ETF.	Y
ETF换入换出	POST/etf/swap/out	POST	用户可以通过该接口换出一定数量的ETF.	Y
ETF换入换出	GET/etf/list	GET	ETF换入换出操作的明细记录。最多返回 100 条记录。	Y
ETF换入换出	GET/quotation/market/history/kline