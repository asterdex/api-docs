- [基本信息](#基本信息)
	- [Rest 基本信息](#rest-基本信息)
		- [HTTP 返回代码](#http-返回代码)
		- [接口错误代码](#接口错误代码)
		- [接口的基本信息](#接口的基本信息)
		- [V3 Nonce 机制](#v3-nonce-机制)
	- [访问限制](#访问限制)
		- [IP 访问限制](#ip-访问限制)
		- [下单频率限制](#下单频率限制)
	- [接口鉴权类型](#接口鉴权类型)
	- [鉴权签名体](#鉴权签名体)
	- [需要签名的接口](#需要签名的接口)
	- [POST /fapi/v3/order 的示例](#post-fapiv3order-的示例)
	- [公开API参数](#公开api参数)
		- [术语解释](#术语解释)
		- [枚举定义](#枚举定义)
	- [过滤器](#过滤器)
		- [交易对过滤器](#交易对过滤器)
			- [PRICE_FILTER 价格过滤器](#price_filter-价格过滤器)
			- [LOT_SIZE 订单尺寸](#lot_size-订单尺寸)
			- [MARKET_LOT_SIZE 市价订单尺寸](#market_lot_size-市价订单尺寸)
			- [MAX_NUM_ORDERS 最多订单数](#max_num_orders-最多订单数)
			- [MAX_NUM_ALGO_ORDERS 最多条件订单数](#max_num_algo_orders-最多条件订单数)
			- [PERCENT_PRICE 价格振幅过滤器](#percent_price-价格振幅过滤器)
			- [MIN_NOTIONAL 最小名义价值](#min_notional-最小名义价值)
- [行情接口](#行情接口)
    - [Noop](#noop)
	- [测试服务器连通性 PING](#测试服务器连通性-ping)
	- [获取服务器时间](#获取服务器时间)
	- [获取交易规则和交易对](#获取交易规则和交易对)
	- [深度信息](#深度信息)
	- [近期成交](#近期成交)
	- [查询历史成交(MARKET_DATA)](#查询历史成交market_data)
	- [近期成交(归集)](#近期成交归集)
	- [K线数据](#k线数据)
	- [价格指数K线数据](#价格指数k线数据)
	- [标记价格K线数据](#标记价格k线数据)
	- [最新标记价格和资金费率](#最新标记价格和资金费率)
	- [查询资金费率历史](#查询资金费率历史)
	- [24hr价格变动情况](#24hr价格变动情况)
	- [最新价格](#最新价格)
	- [当前最优挂单](#当前最优挂单)
	- [获取指数价格成分](#获取指数价格成分)
	- [查询剩余可开仓名义价值](#查询剩余可开仓名义价值)
	- [持仓多空人数比](#持仓多空人数比)
	- [挂单多空人数比](#挂单多空人数比)
- [Websocket 行情推送](#websocket-行情推送)
	- [实时订阅/取消数据流](#实时订阅取消数据流)
		- [订阅一个信息流](#订阅一个信息流)
		- [取消订阅一个信息流](#取消订阅一个信息流)
		- [已订阅信息流](#已订阅信息流)
		- [设定属性](#设定属性)
		- [检索属性](#检索属性)
		- [错误信息](#错误信息)
	- [最新合约价格](#最新合约价格)
	- [归集交易](#归集交易)
	- [最新标记价格](#最新标记价格)
	- [全市场最新标记价格](#全市场最新标记价格)
	- [K线](#k线)
	- [按Symbol的精简Ticker](#按symbol的精简ticker)
	- [全市场的精简Ticker](#全市场的精简ticker)
	- [按Symbol的完整Ticker](#按symbol的完整ticker)
	- [全市场的完整Ticker](#全市场的完整ticker)
	- [按Symbol的最优挂单信息](#按symbol的最优挂单信息)
	- [全市场最优挂单信息](#全市场最优挂单信息)
	- [有限档深度信息](#有限档深度信息)
	- [增量深度信息](#增量深度信息)
	- [如何正确在本地维护一个orderbook副本](#如何正确在本地维护一个orderbook副本)
- [账户和交易接口](#账户和交易接口)
	- [更改持仓模式(TRADE)](#更改持仓模式trade)
	- [查询持仓模式(USER_DATA)](#查询持仓模式user_data)
	- [更改STP模式(TRADE)](#更改stp模式trade)
	- [查询STP模式(USER_DATA)](#查询stp模式user_data)
	- [更改联合保证金模式(TRADE)](#更改联合保证金模式trade)
	- [查询联合保证金模式(USER_DATA)](#查询联合保证金模式user_data)
	- [资产兑换 (TRADE)](#资产兑换-trade)
	- [下单 (TRADE)](#下单-trade)
	- [测试下单接口 (TRADE)](#测试下单接口-trade)
	- [修改订单 (TRADE)](#修改订单-trade)
	- [追单 (TRADE)](#追单-trade)
	- [修改追单 (TRADE)](#修改追单-trade)
	- [批量下单 (TRADE)](#批量下单-trade)
	- [批量修改订单 (TRADE)](#批量修改订单-trade)
	- [查询订单 (USER_DATA)](#查询订单-user_data)
	- [撤销订单 (TRADE)](#撤销订单-trade)
	- [撤销订单(带保护) (TRADE)](#撤销订单带保护-trade)
	- [撤销全部订单 (TRADE)](#撤销全部订单-trade)
	- [批量撤销订单 (TRADE)](#批量撤销订单-trade)
	- [批量撤销订单(带保护) (TRADE)](#批量撤销订单带保护-trade)
	- [倒计时撤销所有订单 (TRADE)](#倒计时撤销所有订单-trade)
	- [查询当前挂单 (USER_DATA)](#查询当前挂单-user_data)
	- [查看当前全部挂单 (USER_DATA)](#查看当前全部挂单-user_data)
	- [查询所有订单(包括历史订单) (USER_DATA)](#查询所有订单包括历史订单-user_data)
	- [账户余额v3 (USER_DATA)](#账户余额v3-user_data)
	- [账户信息v3 (USER_DATA)](#账户信息v3-user_data)
	- [调整开仓杠杆 (TRADE)](#调整开仓杠杆-trade)
	- [变换逐全仓模式 (TRADE)](#变换逐全仓模式-trade)
	- [调整逐仓保证金 (TRADE)](#调整逐仓保证金-trade)
	- [逐仓保证金变动历史 (TRADE)](#逐仓保证金变动历史-trade)
	- [用户持仓风险v3 (USER_DATA)](#用户持仓风险v3-user_data)
	- [账户成交历史 (USER_DATA)](#账户成交历史-user_data)
	- [获取账户损益资金流水(USER_DATA)](#获取账户损益资金流水user_data)
	- [分页获取账户损益资金流水(USER_DATA)](#分页获取账户损益资金流水user_data)
	- [杠杆分层标准 (USER_DATA)](#杠杆分层标准-user_data)
	- [持仓ADL队列估算 (USER_DATA)](#持仓adl队列估算-user_data)
	- [用户强平单历史 (USER_DATA)](#用户强平单历史-user_data)
	- [用户手续费率 (USER_DATA)](#用户手续费率-user_data)
	- [查询被邀请人信息 (USER_DATA)](#查询被邀请人信息-user_data)
	- [更新用户MMP (USER_DATA)](#更新用户mmp-user_data)
	- [获取用户MMP (USER_DATA)](#获取用户mmp-user_data)
	- [删除用户MMP (USER_DATA)](#删除用户mmp-user_data)
	- [重置用户MMP (USER_DATA)](#重置用户mmp-user_data)		
	- [策略下单 (TRADE)](#策略下单-trade)
	- [更新策略订单 (TRADE)](#更新策略订单-trade)
	- [查询策略当前挂单 (USER_DATA)](#查询策略当前挂单-user_data)
	- [查询策略历史订单 (USER_DATA)](#查询策略历史订单-user_data)
	- [绑定子账户 (USER_DATA)](#绑定子账户-user_data)		
	- [创建子账户 (TRADE)](#创建子账户-trade)		
	- [查询子账户列表 (USER_DATA)](#查询子账户列表-user_data)		
	- [更新子账户 (TRADE)](#更新子账户-trade)		
	- [子账户划转 (TRADE)](#子账户划转-trade)		
	- [用户资产迁移 (WITHDRAW)](#用户资产迁移-withdraw)		
	- [用户资产迁移历史 (USER_DATA)](#用户资产迁移历史-user_data)		
	- [注册并授权 Agent (PUBLIC)](#注册并授权-agent-public)		
	- [查询直发公告列表 (USER_DATA)](#查询直发公告列表-user_data)
	- [按ID查询直发公告 (USER_DATA)](#按id查询直发公告-user_data)
	- [查询Builder用户账户信息 (USER_DATA)](#查询builder用户账户信息-user_data)
	- [查询Builder用户当前挂单 (USER_DATA)](#查询builder用户当前挂单-user_data)
	- [查询Builder用户余额 (USER_DATA)](#查询builder用户余额-user_data)
	- [查询Builder用户持仓风险 (USER_DATA)](#查询builder用户持仓风险-user_data)
	- [查询Builder用户手续费率 (USER_DATA)](#查询builder用户手续费率-user_data)
	- [查询Builder交易记录 (USER_DATA)](#查询builder交易记录-user_data)
	- [查询Builder用户佣金 (USER_DATA)](#查询builder用户佣金-user_data)
	- [查询Builder全部订单 (USER_DATA)](#查询builder全部订单-user_data)
	- [查询Builder已授权用户列表 (USER_DATA)](#查询builder已授权用户列表-user_data)
	- [查询全部资产Logo](#查询全部资产logo)
- [Websocket 账户信息推送](#websocket-账户信息推送)
	- [生成listenKey (USER_STREAM)](#生成listenkey-user_stream)
	- [延长listenKey有效期 (USER_STREAM)](#延长listenkey有效期-user_stream)
	- [关闭listenKey (USER_STREAM)](#关闭listenkey-user_stream)
	- [listenKey 过期推送](#listenkey-过期推送)
	- [追加保证金通知](#追加保证金通知)
	- [Balance和Position更新推送](#balance和position更新推送)
	- [订单/交易 更新推送](#订单交易-更新推送)
	- [杠杆倍数等账户配置 更新推送](#杠杆倍数等账户配置-更新推送)
	- [Event: TradePro](#event-tradepro)
	- [Event: Public Announcement](#event-public-announcement)
	- [Event: Direct Announcement](#event-direct-announcement)
- [错误代码](#错误代码)
	- [10xx - 常规服务器或网络问题](#10xx---常规服务器或网络问题)
	- [11xx - Request issues](#11xx---request-issues)
	- [20xx - Processing Issues](#20xx---processing-issues)
	- [40xx - Filters and other Issues](#40xx---filters-and-other-issues)
	- [50xx - Deposit and Withdrawal Issues](#50xx---deposit-and-withdrawal-issues)

# 基本信息


## Rest 基本信息

* 接口可能需要用户的AGENT
* AGENT创建请[点击这里](https://www.asterdex.com/zh-CN/api-wallet) 并且切换到API管理上方的`专业API`
* 本篇列出REST接口的baseurl **https://fapi.asterdex.com**
* 所有接口的响应都是JSON格式
* 响应中如有数组，数组元素以时间升序排列，越早的数据越提前。
* 所有时间、时间戳均为UNIX时间，单位为毫秒
* 所有数据类型采用JAVA的数据类型定义

### HTTP 返回代码
* HTTP `4XX` 错误码用于指示错误的请求内容、行为、格式。
* HTTP `403` 错误码表示违反WAF限制(Web应用程序防火墙)。
* HTTP `429` 错误码表示警告访问频次超限，即将被封IP
* HTTP `418` 表示收到429后继续访问，于是被封了。
* HTTP `5XX` 错误码用于指示Aster Finance服务侧的问题。    
* HTTP `503` 表示API服务端已经向业务核心提交了请求但未能获取响应，特别需要注意的是其不代表请求失败，而是未知。很可能已经得到了执行，也有可能执行失败，需要做进一步确认。


### 接口错误代码
* 每个接口都有可能抛出异常

> 异常响应格式如下：

```javascript
{
  "code": -1121,
  "msg": "Invalid symbol."
}
```

* 具体的错误码及其解释在[错误代码](#错误代码)

### 接口的基本信息
* `GET`方法的接口, 参数必须在`query string`中发送.
* `POST`, `PUT`, 和 `DELETE` 方法的接口, 在 `request body`中发送(content type `application/x-www-form-urlencoded`)
* 对参数的顺序不做要求。

### V3 Nonce 机制

* **Nonce** 用于校验请求的**有效性、唯一性和防重放**。客户端应使用**当前时间戳（微秒级）****作为 nonce**，且仅在服务端时间**前后 60 秒**的窗口内有效。

* 请求处理流程：

  1. 若 nonce **已使用过** → 判定为**重复请求并拒绝**
  2. 否则判断是否**过旧**

* nonce 状态（近期 nonce 列表及上述校验）维护在 **Agent 地址级别**，而非账户/用户级别——同一账户下的每个 Agent 地址独立维护、互不影响。

* 为提升性能，每个 Agent 地址仅维护**最近 100 个 nonce**：

  * 若已满且新 nonce **小于当前最小值** → 判定为**过期并拒绝**
  * 否则**移除最旧的 nonce**，加入新的

* 总体效果：**防重复、防过期，仅保留近期有效请求**

* **可选的请求截止时间（`nonceWindow`）**

  * `nonceWindow` 为**可选**参数，用于给请求设置截止时间：取值为整数，单位**毫秒**，从该请求 `nonce` 所表示的时间起算。若请求在 `nonce + nonceWindow` 之前仍未被 sequencer 处理，则会被**拒绝，且不会被打包进区块**，并返回明确的失败结果。截止时间一过，该请求之后不会再被执行。
  * 有效范围：**1 – 60000**（毫秒）。非整数或超出该范围的值会按 `INVALID_PARAMETER` 拒绝（HTTP 400）。
  * 不传 `nonceWindow` 时，请求行为与之前完全一致。
  * 请与其他请求参数一起在签名前加入。整个参数串都会参与签名，因此 `nonceWindow` 已包含在签名内。
  * 适用于经 sequencer 提交的请求（例如下单、改单、撤单和划转）；对只读接口无影响。
  * 截止时间已过时返回：`{"code": -4227, "msg": "Request was not processed within the nonceWindow"}`
  * Guarded 撤单接口的 `nonce` 为原订单的 nonce，因此截止时间从该 nonce 起算，而不是从撤单请求的发送时间起算。

## 访问限制
* 在 `/fapi/v3/exchangeInfo`接口中`rateLimits`数组里包含有REST接口(不限于本篇的REST接口)的访问限制。包括带权重的访问频次限制、下单速率限制。本篇`枚举定义`章节有限制类型的进一步说明。
* 违反上述任何一个访问限制都会收到HTTP 429，这是一个警告.

<aside class="notice">
请注意，若用户被认定利用频繁挂撤单且故意低效交易意图发起攻击行为，Aster Finance有权视具体情况进一步加强对其访问限制。
</aside>


### IP 访问限制
* 每个请求将包含一个`X-MBX-USED-WEIGHT-(intervalNum)(intervalLetter)`的头，其中包含当前IP所有请求的已使用权重。
* 每个路由都有一个"权重"，该权重确定每个接口计数的请求数。较重的接口和对多个交易对进行操作的接口将具有较重的"权重"。
* 收到429时，您有责任作为API退回而不向其发送更多的请求。
* **如果屡次违反速率限制和/或在收到429后未能退回，将导致API的IP被禁(http状态418)。**
* 频繁违反限制，封禁时间会逐渐延长 ，**对于重复违反者，将会被封从2分钟到3天**。
* **访问限制是基于IP的，而不是AGENT**

<aside class="notice">
强烈建议您尽可能多地使用websocket消息获取相应数据,既可以保障消息的及时性，也可以减少请求带来的访问限制压力。
</aside>


### 下单频率限制
* 每个下单请求回报将包含一个`X-MBX-ORDER-COUNT-(intervalNum)(intervalLetter)`的头，其中包含当前账户已用的下单限制数量。
* 被拒绝或不成功的下单并不保证回报中包含以上头内容。
* **下单频率限制是基于每个账户计数的。**>

## 接口鉴权类型
* 每个接口都有自己的鉴权类型，鉴权类型决定了访问时应当进行何种鉴权
* 如果需要使用API_WALLET鉴权，应当在请求体中添加signer
* 如果需要使用主地址鉴权，应当在请求体中添加user

鉴权类型 | 描述
------------ | ------------
NONE | 不需要鉴权的接口
TRADE | 需要有效的signer和签名
USER_DATA | 需要有效的signer和签名
USER_STREAM | 需要有效的signer和签名
MARKET_DATA | 不需要鉴权的接口
TRANSFER | 需要有效的signer和签名
WITHDRAW | 需要有效的signer和签名

## 鉴权签名体
参数 | 描述
------------ | ------------
user | 母账户钱包地址
signer | API钱包地址
nonce | 当前时间戳,单位为微秒
signature | 签名

## POST /fapi/v3/order 的示例 


#### 示例 : 以下参数为api注册信息,user,signer,privateKey仅供示范(privateKey为signer的私钥)


Key | Value | Desc
------------ | ------------ | ------------
user | 0x63DD5aCC6b1aa0f563956C0e534DD30B6dcF7C4e  | 登陆钱包地址
signer | 0x21cF8Ae13Bb72632562c6Fff438652Ba1a151bb0 | [点击这里获取](https://www.asterdex.com/zh-CN/api-wallet)
privateKey | 0x4fd0a42218f3eae43a6ce26d22544e986139a01e5b34a62db53757ffca81bae1 | [点击这里获取](https://www.asterdex.com/zh-CN/api-wallet)

#### 示例 : nonce参数为当前系统微秒值,超过系统时间,或者落后系统时间超过60s为非法请求
```python
#python
nonce = math.trunc(time.time()*1000000)
print(nonce)
#1748310859508867
```
```java
//java
Instant now = Instant.now();
long microsecond = now.getEpochSecond() * 1000000 + now.getNano() / 1000;
```

#### 示例 : 下单 (方法以python为例) 

```python
import time
import urllib
import threading

import requests
from eth_account.messages import  encode_structured_data
from eth_account import Account

typed_data = {
  "types": {
    "EIP712Domain": [
      {"name": "name", "type": "string"},
      {"name": "version", "type": "string"},
      {"name": "chainId", "type": "uint256"},
      {"name": "verifyingContract", "type": "address"}
    ],
    "Message": [
      { "name": "msg", "type": "string" }
    ]
  },
  "primaryType": "Message",
  "domain": {
    "name": "AsterSignTransaction",
    "version": "1",
    "chainId": 1666,
    "verifyingContract": "0x0000000000000000000000000000000000000000"
  },
  "message": {
    "msg": "$msg"
  }
}

headers = {
    'Content-Type': 'application/x-www-form-urlencoded',
    'User-Agent': 'PythonApp/1.0'
}
host = 'https://fapi3.asterdex.com'

# config your user and agent info here
user = '*'
signer = '*'
private_key = '*'

place_order = {"url":"/fapi/v3/order","method":"POST","params":{"symbol": "ASTERUSDT", "type": "LIMIT", "side": "BUY",
                  "timeInForce": "GTC", "quantity": "20", "price": "0.5"}}
batch_orders = {"url":"/fapi/v3/batchOrders","method":"POST","params":{
          "batchOrders":"[{'symbol':'ASTERUSDT','type':'LIMIT','side':'BUY','timeInForce':'GTC','quantity':'20','price':'0.5'},{'symbol':'ASTERUSDT','type':'LIMIT','side':'BUY','timeInForce':'GTC','quantity':'20','price':'0.5'}]" }}

batch_orders_delete = {"url": "/fapi/v3/batchOrders", "method": "DELETE",
                       "params": {"symbol": "BTCUSDT", "origClientOrderIdList": '["123aaaa","111ccc","321313"]'}}

_last_ms = 0
_i = 0
_nonce_lock = threading.Lock()

def get_nonce():
    global _last_ms, _i
    with _nonce_lock:
        now_ms = int(time.time())

        if now_ms == _last_ms:
            _i += 1
        else:
            _last_ms = now_ms
            _i = 0

        return now_ms * 1_000_000 + _i

def send_by_url(api) :
    my_dict = api['params']
    url = host + api['url']
    method = api['method']

    my_dict['nonce'] = str(get_nonce())
    my_dict['signer'] = signer

    param = urllib.parse.urlencode(my_dict)

    print(param)
    typed_data['message']['msg'] = param
    message = encode_structured_data(typed_data)
    signed = Account.sign_message(message, private_key=private_key)

    url = url + '?' + param + '&signature=' + signed.signature.hex()
    print(url)

    if method == 'DELETE':
        res = requests.delete(url, headers=headers)
        print(res.text)
    if method == 'POST':
        res = requests.post(url, headers=headers)
        print(res.text)

def send_by_body(api) :
       my_dict = api['params']
       url = host +api['url']
       method = api['method']

       my_dict['nonce'] = str(get_nonce())
       my_dict['signer'] = signer

       param = urllib.parse.urlencode(my_dict)
       typed_data['message']['msg'] = param
       message = encode_structured_data(typed_data)

       signed = Account.sign_message(message, private_key=private_key)
       print(signed.signature.hex())

       my_dict['signature'] = signed.signature.hex()

       print(my_dict)
       if method == 'DELETE':
           res = requests.delete(url, data=my_dict, headers=headers)
           print(res.text)
       if method == 'POST':
           res = requests.post(url, data=my_dict, headers=headers)
           print(res.text)

if __name__ == '__main__':
    send_by_url(place_order)
    # send_by_body(place_order)
    # send_by_body(batch_orders)
    # send_by_url(batch_orders_delete)
    # send_by_body(batch_orders_delete)

```

## 公开API参数
### 术语解释
* `base asset` 指一个交易对的交易对象，即写在靠前部分的资产名
* `quote asset` 指一个交易对的定价资产，即写在靠后部分资产名


### 枚举定义

**交易对类型:**

* FUTURE 期货

**合约类型 (contractType):**

* PERPETUAL 永续合约


**合约状态 (contractStatus, status):**

* PENDING_TRADING   待上市
* TRADING          	交易中
* PRE_SETTLE			预结算
* SETTLING			结算中
* CLOSE				已下架


**保证金模式限制 (marginModeRestriction):**

* NORMAL 全仓、逐仓都可以
* ISOLATED_ONLY 仅逐仓，可以手动增减逐仓保证金
* STRICT_ISOLATED 仅逐仓，且不能手动增减逐仓保证金


**订单状态 (status):**

* NEW 新建订单
* PARTIALLY_FILLED  部分成交
* FILLED  全部成交
* CANCELED  已撤销
* REJECTED 订单被拒绝
* EXPIRED 订单过期(根据timeInForce参数规则)

**订单种类 (orderTypes, type):**

* LIMIT 限价单
* MARKET 市价单
* STOP 止损限价单
* STOP_MARKET 止损市价单
* TAKE_PROFIT 止盈限价单
* TAKE_PROFIT_MARKET 止盈市价单
* TRAILING_STOP_MARKET 跟踪止损单

**订单方向 (side):**

* BUY 买入
* SELL 卖出

**持仓方向:**

* BOTH 单一持仓方向
* LONG 多头(双向持仓下)
* SHORT 空头(双向持仓下)

**有效方式 (timeInForce):**

* GTC - Good Till Cancel 成交为止
* IOC - Immediate or Cancel 无法立即成交(吃单)的部分就撤销
* GTX - Good Till Crossing 无法成为挂单方就撤销
* HIDDEN - HIDDEN 该类型订单在订单薄里不可见

**条件价格触发类型 (workingType)**

* MARK_PRICE
* CONTRACT_PRICE 

**响应类型 (newOrderRespType)**

* ACK
* RESULT

**自成交防止模式 (stpMode)**

* EXPIRE_TAKER 撤销taker订单
* EXPIRE_MAKER 撤销maker订单
* EXPIRE_BOTH 同时撤销双方订单

**K线间隔:**

m -> 分钟; h -> 小时; d -> 天; w -> 周; M -> 月

* 1m
* 3m
* 5m
* 15m
* 30m
* 1h
* 2h
* 4h
* 6h
* 8h
* 12h
* 1d
* 3d
* 1w
* 1M

**限制种类 (rateLimitType)**

> REQUEST_WEIGHT

```javascript
  {
  	"rateLimitType": "REQUEST_WEIGHT",
  	"interval": "MINUTE",
  	"intervalNum": 1,
  	"limit": 2400
  }
```

> ORDERS

```javascript
  {
  	"rateLimitType": "ORDERS",
  	"interval": "MINUTE",
  	"intervalNum": 1,
  	"limit": 1200
   }
```

* REQUESTS_WEIGHT  单位时间请求权重之和上限

* ORDERS    单位时间下单(撤单)次数上限


**限制间隔**

* SECOND
* TEN_SECONDS
* MINUTE
* DAY



## 过滤器
过滤器，即Filter，定义了一系列交易规则。
共有两类，分别是针对交易对的过滤器`symbol filters`，和针对整个交易所的过滤器`exchange filters`(暂不支持)

### 交易对过滤器
#### PRICE_FILTER 价格过滤器

> **/exchangeInfo 响应中的格式:**

```javascript
  {
    "filterType": "PRICE_FILTER",
    "minPrice": "0.00000100",
    "maxPrice": "100000.00000000",
    "tickSize": "0.00000100"
  }
```

价格过滤器用于检测order订单中price参数的合法性

* `minPrice` 定义了 `price`/`stopPrice` 允许的最小值
* `maxPrice` 定义了 `price`/`stopPrice` 允许的最大值。
* `tickSize` 定义了 `price`/`stopPrice` 的步进间隔，即price必须等于minPrice+(tickSize的整数倍)
以上每一项均可为0，为0时代表这一项不再做限制。

逻辑伪代码如下：

* `price` >= `minPrice`
* `price` <= `maxPrice`
* (`price`-`minPrice`) % `tickSize` == 0



#### LOT_SIZE 订单尺寸

> */exchangeInfo 响应中的格式:**

```javascript
  {
    "filterType": "LOT_SIZE",
    "minQty": "0.00100000",
    "maxQty": "100000.00000000",
    "stepSize": "0.00100000"
  }
```

lots是拍卖术语，这个过滤器对订单中的`quantity`也就是数量参数进行合法性检查。包含三个部分：

* `minQty` 表示 `quantity` 允许的最小值.
* `maxQty` 表示 `quantity` 允许的最大值
* `stepSize` 表示 `quantity`允许的步进值。

逻辑伪代码如下：

* `quantity` >= `minQty`
* `quantity` <= `maxQty`
* (`quantity`-`minQty`) % `stepSize` == 0


#### MARKET_LOT_SIZE 市价订单尺寸
参考LOT_SIZE，区别仅在于对市价单还是限价单生效

#### MAX_NUM_ORDERS 最多订单数


> **/exchangeInfo 响应中的格式:**

```javascript
  {
    "filterType": "MAX_NUM_ORDERS",
    "limit": 200
  }
```

定义了某个交易对最多允许的挂单数量(不包括已关闭的订单)

普通订单与条件订单均计算在内


#### MAX_NUM_ALGO_ORDERS 最多条件订单数

> **/exchangeInfo format:**

```javascript
  {
    "filterType": "MAX_NUM_ALGO_ORDERS",
    "limit": 100
  }
```

定义了某个交易对最多允许的条件订单的挂单数量(不包括已关闭的订单)。   

条件订单目前包括`STOP`, `STOP_MARKET`, `TAKE_PROFIT`, `TAKE_PROFIT_MARKET`, 和 `TRAILING_STOP_MARKET`


#### PERCENT_PRICE 价格振幅过滤器

> **/exchangeInfo 响应中的格式:**

```javascript
  {
    "filterType": "PERCENT_PRICE",
    "multiplierUp": "1.1500",
    "multiplierDown": "0.8500",
    "multiplierDecimal": 4
  }
```

`PERCENT_PRICE` 定义了基于标记价格计算的挂单价格的可接受区间.

挂单价格必须同时满足以下条件：

* 买单: `price` <= `markPrice` * `multiplierUp`
* 卖单: `price` >= `markPrice` * `multiplierDown`


#### MIN_NOTIONAL 最小名义价值

> **/exchangeInfo 响应中的格式:**

```javascript
  {
    "filterType": "MIN_NOTIONAL",
    "notioanl": "1"
  }
```

MIN_NOTIONAL过滤器定义了交易对订单所允许的最小名义价值(成交额)。
订单的名义价值是`价格`*`数量`。 
由于`MARKET`订单没有价格，因此会使用 mark price 计算。   






---


# 行情接口

## Noop (TRADE)

> **Response:**

```javascript
{
	"code": 200,
	"msg": "success"
}
```

``POST /fapi/v3/noop``

通过此请求，可以高效取消已发送但仍在队列中且尚未完成链上操作的交易（Nonce需与该请求一致,不保证成功）

#### 示例 : Noop (方法以python为例) 

```python
import time
import urllib

import aiohttp
from eth_account.messages import  encode_structured_data
from eth_account import Account
import asyncio

typed_data = {
  "types": {
    "EIP712Domain": [
      {"name": "name", "type": "string"},
      {"name": "version", "type": "string"},
      {"name": "chainId", "type": "uint256"},
      {"name": "verifyingContract", "type": "address"}
    ],
    "Message": [
      { "name": "msg", "type": "string" }
    ]
  },
  "primaryType": "Message",
  "domain": {
    "name": "AsterSignTransaction",
    "version": "1",
    "chainId": 1666,
    "verifyingContract": "0x0000000000000000000000000000000000000000"
  },
  "message": {
    "msg": "$msg"
  }
}

headers = {
    'Content-Type': 'application/x-www-form-urlencoded',
    'User-Agent': 'PythonApp/1.0'
}
host = 'https://fapi3.asterdex.com'

# config your user and agent info here
user = '*'
signer = '*'
private_key = "**"

noop = {'url':'/fapi/v3/noop','method':'POST','params':{}}
place_order = {"url":"/fapi/v3/order","method":"POST","params":{"symbol": "ASTERUSDT", "type": "LIMIT", "side": "BUY",
                  "timeInForce": "GTC", "quantity": "20", "price": "0.5"}}
_last_ms = 0
_i = 0

def get_nonce():
    global _last_ms, _i
    now_ms = int(time.time())

    if now_ms == _last_ms:
        _i += 1
    else:
        _last_ms = now_ms
        _i = 0

    return now_ms * 1_000_000 + _i

async def send_by_url(api,nonce) :
    my_dict = api['params']
    url = host + api['url']

    my_dict['nonce'] = nonce
    my_dict['user'] = user
    my_dict['signer'] = signer
    param = urllib.parse.urlencode(my_dict)

    typed_data['message']['msg'] = param
    message = encode_structured_data(typed_data)
    signed = Account.sign_message(message, private_key=private_key)

    url = url + '?' + param + '&signature=' + signed.signature.hex()
    print(url)
    async with aiohttp.ClientSession() as session:
        async with session.post(url, headers=headers) as resp:
            text = await resp.text()
            return {"status_code": resp.status, "text": text,'nonce': nonce}

async def main():
    _place_order_nonce = get_nonce()
    task_place_order =asyncio.create_task( send_by_url(place_order, _place_order_nonce))
    task_noop= asyncio.create_task( send_by_url(noop, _place_order_nonce))
    place_order_result, noop_result = await asyncio.gather(task_place_order, task_noop)
    print(f"place_order_result : {place_order_result['text']},nonce: {place_order_result['nonce']}")
    print(f"noop_result : {noop_result['text']},nonce: {noop_result['nonce']}")

if __name__ == '__main__':
     asyncio.run(main())

# This operation may not succeed every time. Please retry.
# place_order_result : {"code":-4225,"msg":"Nonce Expired"},nonce: 1773321233000000
# noop_result : {"code": 200,"msg": "success"},nonce: 1773321233000000

```

**Weight:**
1

## 测试服务器连通性 PING
``
GET /fapi/v3/ping
``

> **响应:**

```javascript
{}
```

测试能否联通

**权重:**
1

**参数:**
NONE



## 获取服务器时间

> **响应:**

```javascript
{
  "serverTime": 1499827319559 // 当前的系统时间
}
```

``
GET /fapi/v3/time
``

获取服务器时间

**权重:**
1

**参数:**
NONE


## 获取交易规则和交易对

> **响应:**

```javascript
{
	"futuresType": "U_MARGINED",
	"exchangeFilters": [],
 	"rateLimits": [ // API访问的限制
 		{
 			"interval": "MINUTE", // 按照分钟计算
   			"intervalNum": 1, // 按照1分钟计算
   			"limit": 2400, // 上限次数
   			"rateLimitType": "REQUEST_WEIGHT" // 按照访问权重来计算
   		},
  		{
  			"interval": "MINUTE",
   			"intervalNum": 1,
   			"limit": 1200,
   			"rateLimitType": "ORDERS" // 按照订单数量来计算
   		}
   	],
 	"serverTime": 1565613908500, // 请忽略。如果需要获取当前系统时间，请查询接口 “GET /fapi/v3/time”
 	"assets": [ // 资产信息
 		{
 			"asset": "BUSD",
   			"marginAvailable": true, // 是否可用作保证金
   			"autoAssetExchange": 0 // 保证金资产自动兑换阈值
   		},
 		{
 			"asset": "USDT",
   			"marginAvailable": true, // 是否可用作保证金
   			"autoAssetExchange": 0 // 保证金资产自动兑换阈值
   		},
 		{
 			"asset": "BNB",
   			"marginAvailable": false, // 是否可用作保证金
   			"autoAssetExchange": null // 保证金资产自动兑换阈值
   		}
   	],
 	"symbols": [ // 交易对信息
 		{
 			"symbol": "BLZUSDT",  // 交易对
 			"pair": "BLZUSDT",  // 标的交易对
 			"contractType": "PERPETUAL",	// 合约类型
 			"deliveryDate": 4133404800000,  // 交割日期
 			"onboardDate": 1598252400000,	  // 上线日期
 			"status": "TRADING",  // 交易对状态
 			"maintMarginPercent": "2.5000",  // 请忽略
 			"requiredMarginPercent": "5.0000", // 请忽略
 			"baseAsset": "BLZ",  // 标的资产
 			"quoteAsset": "USDT", // 报价资产
 			"marginAsset": "USDT", // 保证金资产
 			"pricePrecision": 5,  // 价格小数点位数(仅作为系统精度使用，注意同tickSize 区分）
 			"quantityPrecision": 0,  // 数量小数点位数(仅作为系统精度使用，注意同stepSize 区分）
 			"baseAssetPrecision": 8,  // 标的资产精度
 			"quotePrecision": 8,  // 报价资产精度
 			"underlyingType": "COIN",
 			"underlyingSubType": ["STORAGE"],
 			"settlePlan": 0,
 			"triggerProtect": "0.15", // 开启"priceProtect"的条件订单的触发阈值
 			"marginModeRestriction": "NORMAL", // 保证金模式限制，见枚举定义「保证金模式限制」
 			"filters": [
 				{
 					"filterType": "PRICE_FILTER", // 价格限制
     				"maxPrice": "300", // 价格上限, 最大价格
     				"minPrice": "0.0001", // 价格下限, 最小价格
     				"tickSize": "0.0001" // 订单最小价格间隔
     			},
    			{
    				"filterType": "LOT_SIZE", // 数量限制
     				"maxQty": "10000000", // 数量上限, 最大数量
     				"minQty": "1", // 数量下限, 最小数量
     				"stepSize": "1" // 订单最小数量间隔
     			},
    			{
    				"filterType": "MARKET_LOT_SIZE", // 市价订单数量限制
     				"maxQty": "590119", // 数量上限, 最大数量
     				"minQty": "1", // 数量下限, 最小数量
     				"stepSize": "1" // 允许的步进值
     			},
     			{
    				"filterType": "MAX_NUM_ORDERS", // 最多订单数限制
    				"limit": 200
  				},
  				{
    				"filterType": "MAX_NUM_ALGO_ORDERS", // 最多条件订单数限制
    				"limit": 100
  				},
  				{
  					"filterType": "MIN_NOTIONAL",  // 最小名义价值
  					"notional": "1", 
  				},
  				{
    				"filterType": "PERCENT_PRICE", // 价格比限制
    				"multiplierUp": "1.1500", // 价格上限百分比
    				"multiplierDown": "0.8500", // 价格下限百分比
    				"multiplierDecimal": 4
    			}
   			],
 			"orderTypes": [ // 订单类型
   				"LIMIT",  // 限价单
   				"MARKET",  // 市价单
   				"STOP", // 止损单
   				"STOP_MARKET", // 止损市价单
   				"TAKE_PROFIT", // 止盈单
   				"TAKE_PROFIT_MARKET", // 止盈暑市价单
   				"TRAILING_STOP_MARKET" // 跟踪止损市价单
   			],
   			"timeInForce": [ // 有效方式
   				"GTC", // 成交为止, 一直有效
   				"IOC", // 无法立即成交(吃单)的部分就撤销
   				"GTX", // 无法成为挂单方就撤销
				"HIDDEN"
 			],
 			"liquidationFee": "0.010000",	// 强平费率
   			"marketTakeBound": "0.30",	// 市价吃单(相对于标记价格)允许可造成的最大价格偏离比例
 		}
   	],
	"timezone": "UTC" // 服务器所用的时间区域
}

```

``
GET /fapi/v3/exchangeInfo
``

获取交易规则和交易对

**权重:**
1

**参数:**
NONE



## 深度信息

> **响应:**

```javascript
{
  "lastUpdateId": 1027024,
  "E": 1589436922972,   // 消息时间
  "T": 1589436922959,   // 撮合引擎时间
  "bids": [				// 买单
    [
      "4.00000000",     // 价格
      "431.00000000"    // 数量
    ]
  ],
  "asks": [				// 卖单
    [
      "4.00000200",		// 价格
      "12.00000000"		// 数量
    ]
  ]
}
```

``
GET /fapi/v3/depth
``

**权重:**

limit         | 权重
------------  | ------------
5, 10, 20, 50 | 2
100           | 5
500           | 10
1000          | 20

**参数:**

 名称  |  类型  | 是否必需 |                            描述
------ | ------ | -------- | -----------------------------------------------------------
symbol | STRING | YES      | 交易对
limit  | INT    | NO       | 默认 500; 可选值:[5, 10, 20, 50, 100, 500, 1000]



## 近期成交

> **响应:**

```javascript
[
  {
    "id": 28457,				// 成交ID
    "price": "4.00000100",		// 成交价格
    "qty": "12.00000000",		// 成交量
    "quoteQty": "48.00",		// 成交额
    "time": 1499865549590,		// 时间
    "isBuyerMaker": true		// 买方是否为挂单方
  }
]
```

``
GET /fapi/v3/trades
``

获取近期订单簿成交

**权重:**
1

**参数:**

 名称  |  类型  | 是否必需 |          描述
------ | ------ | -------- | ----------------------
symbol | STRING | YES      | 交易对
limit  | INT    | NO       | 默认:500，最大1000 

* 仅返回订单簿成交，即不会返回保险基金和自动减仓(ADL)成交

## 查询历史成交

> **响应:**

```javascript
[
  {
    "id": 28457,				// 成交ID
    "price": "4.00000100",		// 成交价格
    "qty": "12.00000000",		// 成交量
    "quoteQty": "48.00",		// 成交额
    "time": 1499865549590,		// 时间
    "isBuyerMaker": true		// 买方是否为挂单方
  }
]
```

``
GET /fapi/v3/historicalTrades
``

查询订单簿历史成交

**权重:**
20

**参数:**

 名称  |  类型  | 是否必需 |                      描述
------ | ------ | -------- | ----------------------------------------------
symbol | STRING | YES      | 交易对
limit  | INT    | NO       | 默认值:500 最大值:1000.
fromId | LONG   | NO       | 从哪一条成交id开始返回. 缺省返回最近的成交记录

* 仅返回订单簿成交，即不会返回保险基金和自动减仓(ADL)成交

## 近期成交(归集)

> **响应:**

```javascript
[
  {
    "a": 26129,         // 归集成交ID
    "p": "0.01633102",  // 成交价
    "q": "4.70443515",  // 成交量
    "f": 27781,         // 被归集的首个成交ID
    "l": 27781,         // 被归集的末个成交ID
    "T": 1498793709153, // 成交时间
    "m": true,          // 是否为主动卖出单
  }
]
```

``
GET /fapi/v3/aggTrades
``

归集交易与逐笔交易的区别在于，同一价格、同一方向、同一时间(按秒计算)的订单簿trade会被聚合为一条

**权重:**
20

**参数:**

  名称    |  类型  | 是否必需 |                描述
--------- | ------ | -------- | ----------------------------------
symbol    | STRING | YES      | 交易对
fromId    | LONG   | NO       | 从包含fromID的成交开始返回结果
startTime | LONG   | NO       | 从该时刻之后的成交记录开始返回结果
endTime   | LONG   | NO       | 返回该时刻为止的成交记录
limit     | INT    | NO       | 默认 500; 最大 1000.

* 如果没有发送任何筛选参数(`fromId`, `startTime`, `endTime`)，默认返回最近的成交记录
* 保险基金和自动减仓(ADL)成交不属于订单簿成交，故不会被归并聚合


## K线数据

> **响应:**

```javascript
[
  [
    1499040000000,      // 开盘时间
    "0.01634790",       // 开盘价
    "0.80000000",       // 最高价
    "0.01575800",       // 最低价
    "0.01577100",       // 收盘价(当前K线未结束的即为最新价)
    "148976.11427815",  // 成交量
    1499644799999,      // 收盘时间
    "2434.19055334",    // 成交额
    308,                // 成交笔数
    "1756.87402397",    // 主动买入成交量
    "28.46694368",      // 主动买入成交额
    "17928899.62484339" // 请忽略该参数
  ]
]
```

``
GET /fapi/v3/klines
``

每根K线的开盘时间可视为唯一ID

**权重:** 取决于请求中的LIMIT参数

LIMIT参数 | 权重
---|---
[1,100) | 1
[100, 500) | 2
[500, 1000] | 5
> 1000 | 10

**参数:**

  名称    |  类型  | 是否必需 |          描述
--------- | ------ | -------- | ----------------------
symbol    | STRING | YES      | 交易对
interval  | ENUM   | YES      | 时间间隔
startTime | LONG   | NO       | 起始时间
endTime   | LONG   | NO       | 结束时间
limit     | INT    | NO       | 默认值:500 最大值:1500.

* 缺省返回最近的数据



## 价格指数K线数据

**注意：此接口未能通过当前服务端实现验证——线上服务端目前只暴露了 `GET /fapi/v3/marketKlines`（以 `symbol` 为键）。在依赖本节内容前，请与API团队确认正确的路径。**

> **响应:**

```javascript
[
  [
    1591256400000,      	// 开盘时间
    "9653.69440000",    	// 开盘价
    "9653.69640000",     	// 最高价
    "9651.38600000",     	// 最低价
    "9651.55200000",     	// 收盘价(当前K线未结束的即为最新价)
    "0	", 					// 请忽略
    1591256459999,      	// 收盘时间
    "0",    				// 请忽略
    60,                		// 构成记录数
    "0",    				// 请忽略
    "0",      				// 请忽略
    "0" 					// 请忽略
  ]
]
```

``
GET /fapi/v3/indexPriceKlines
``

每根K线的开盘时间可视为唯一ID

**权重:** 取决于请求中的LIMIT参数

LIMIT参数 | 权重
---|---
[1,100) | 1
[100, 500) | 2
[500, 1000] | 5
> 1000 | 10

**参数:**

  名称    |  类型  | 是否必需 |          描述
--------- | ------ | -------- | ----------------------
pair    	| STRING | YES      | 标的交易对
interval  | ENUM   | YES      | 时间间隔
startTime | LONG   | NO       | 起始时间
endTime   | LONG   | NO       | 结束时间
limit     | INT    | NO       | 默认值:500 最大值:1500

* 缺省返回最近的数据


## 标记价格K线数据

**注意：此接口未能通过当前服务端实现验证——线上服务端目前只暴露了 `GET /fapi/v3/marketKlines`（以 `symbol` 为键）。在依赖本节内容前，请与API团队确认正确的路径。**

> **响应:**

```javascript
[
  [
    1591256400000,      	// 开盘时间
    "9653.69440000",    	// 开盘价
    "9653.69640000",     	// 最高价
    "9651.38600000",     	// 最低价
    "9651.55200000",     	// 收盘价(当前K线未结束的即为最新价)
    "0	", 					// 请忽略
    1591256459999,      	// 收盘时间
    "0",    				// 请忽略
    60,                		// 构成记录数
    "0",    				// 请忽略
    "0",      				// 请忽略
    "0" 					// 请忽略
  ]
]
```

``
GET /fapi/v3/markPriceKlines
``
每根K线的开盘时间可视为唯一ID

**权重:** 取决于请求中的LIMIT参数

LIMIT参数 | 权重
---|---
[1,100) | 1
[100, 500) | 2
[500, 1000] | 5
> 1000 | 10

**参数:**

  名称    |  类型  | 是否必需 |          描述
--------- | ------ | -------- | ----------------------
symbol   	| STRING | YES      | 交易对
interval  | ENUM   | YES      | 时间间隔
startTime | LONG   | NO       | 起始时间
endTime   | LONG   | NO       | 结束时间
limit     | INT    | NO       | 默认值:500 最大值:1500

* 缺省返回最近的数据


## 最新标记价格和资金费率 

> **响应:**

```javascript
{
    "symbol": "BTCUSDT",				// 交易对
    "markPrice": "11793.63104562",		// 标记价格
    "indexPrice": "11781.80495970",		// 指数价格
    "estimatedSettlePrice": "11781.16138815",  // 预估结算价,仅在交割开始前最后一小时有意义
    "lastFundingRate": "0.00038246",	// 最近更新的资金费率
    "nextFundingTime": 1597392000000,	// 下次资金费时间
    "interestRate": "0.00010000",		// 标的资产基础利率
    "time": 1597370495002				// 更新时间
}
```

> **当不指定symbol时相应**

```javascript
[
	{
    	"symbol": "BTCUSDT",			// 交易对
    	"markPrice": "11793.63104562",	// 标记价格
    	"indexPrice": "11781.80495970",	// 指数价格
    	"estimatedSettlePrice": "11781.16138815",  // 预估结算价,仅在交割开始前最后一小时有意义
    	"lastFundingRate": "0.00038246",	// 最近更新的资金费率
    	"nextFundingTime": 1597392000000,	// 下次资金费时间
    	"interestRate": "0.00010000",		// 标的资产基础利率
    	"time": 1597370495002				// 更新时间
	}
]
```


``
GET /fapi/v3/premiumIndex
``

采集各大交易所数据加权平均

**权重:**
1

**参数:**

 名称  |  类型  | 是否必需 |  描述
------ | ------ | -------- | ------
symbol | STRING | NO       | 交易对


## 查询资金费率历史

> **响应:**

```javascript
[
	{
    	"symbol": "BTCUSDT",			// 交易对
    	"fundingRate": "-0.03750000",	// 资金费率
    	"fundingTime": 1570608000000,	// 资金费时间
	},
	{
   		"symbol": "BTCUSDT",
    	"fundingRate": "0.00010000",
    	"fundingTime": 1570636800000,
	}
]
```

``
GET /fapi/v3/fundingRate
``

**权重:**
1

**参数:**

  名称    |  类型  | 是否必需 |                         描述
--------- | ------ | -------- | -----------------------------------------------------
symbol    | STRING | NO      | 交易对
startTime | LONG   | NO       | 起始时间
endTime   | LONG   | NO       | 结束时间
limit     | INT    | NO       | 默认值:100 最大值:1000

* 如果 `startTime` 和 `endTime` 都未发送, 返回最近 `limit` 条数据.
* 如果 `startTime` 和 `endTime` 之间的数据量大于 `limit`, 返回 `startTime` + `limit`情况下的数据。


## 查询资金费率配置

> **响应:**

```javascript
[
	{
		"symbol": "INJUSDT",            // 交易对
		"interestRate": "0.00010000",   // 利率
		"time": 1756197479000,          // 更新时间
		"fundingIntervalHours": 8,      // 资金费间隔小时数
		"fundingFeeCap": 0.03,          // 资金费上限
		"fundingFeeFloor": -0.03        // 资金费下限
	},
	{
		"symbol": "ZORAUSDT",
		"interestRate": "0.00005000",
		"time": 1756197479000,
		"fundingIntervalHours": 4,
		"fundingFeeCap": 0.02,
		"fundingFeeFloor": -0.02
	}
]
```

``
GET /fapi/v3/fundingInfo
``

**权重:**
1

**参数:**

  名称    |  类型  | 是否必需 |                         描述
--------- | ------ | -------- | -----------------------------------------------------
symbol    | STRING | NO      | 交易对


## 24hr价格变动情况

> **响应:**

```javascript
{
  "symbol": "BTCUSDT",
  "priceChange": "-94.99999800",    //24小时价格变动
  "priceChangePercent": "-95.960",  //24小时价格变动百分比
  "weightedAvgPrice": "0.29628482", //加权平均价
  "lastPrice": "4.00000200",        //最近一次成交价
  "lastQty": "200.00000000",        //最近一次成交额
  "openPrice": "99.00000000",       //24小时内第一次成交的价格
  "highPrice": "100.00000000",      //24小时最高价
  "lowPrice": "0.10000000",         //24小时最低价
  "volume": "8913.30000000",        //24小时成交量
  "quoteVolume": "15.30000000",     //24小时成交额
  "openTime": 1499783499040,        //24小时内，第一笔交易的发生时间
  "closeTime": 1499869899040,       //24小时内，最后一笔交易的发生时间
  "firstId": 28385,   // 首笔成交id
  "lastId": 28460,    // 末笔成交id
  "count": 76         // 成交笔数
}
```

> 或(当不发送交易对信息)

```javascript
[
	{
  		"symbol": "BTCUSDT",
  		"priceChange": "-94.99999800",    //24小时价格变动
  		"priceChangePercent": "-95.960",  //24小时价格变动百分比
  		"weightedAvgPrice": "0.29628482", //加权平均价
  		"lastPrice": "4.00000200",        //最近一次成交价
  		"lastQty": "200.00000000",        //最近一次成交额
  		"openPrice": "99.00000000",       //24小时内第一次成交的价格
  		"highPrice": "100.00000000",      //24小时最高价
  		"lowPrice": "0.10000000",         //24小时最低价
  		"volume": "8913.30000000",        //24小时成交量
  		"quoteVolume": "15.30000000",     //24小时成交额
  		"openTime": 1499783499040,        //24小时内，第一笔交易的发生时间
  		"closeTime": 1499869899040,       //24小时内，最后一笔交易的发生时间
  		"firstId": 28385,   // 首笔成交id
  		"lastId": 28460,    // 末笔成交id
  		"count": 76         // 成交笔数
    }
]
```

``
GET /fapi/v3/ticker/24hr
``

请注意，不携带symbol参数会返回全部交易对数据，不仅数据庞大，而且权重极高

**权重:**
* 带symbol为`1`
* 不带为`40`

**参数:**

 名称  |  类型  | 是否必需 |  描述
------ | ------ | -------- | ------
symbol | STRING | NO       | 交易对

* 不发送交易对参数，则会返回所有交易对信息


## 最新价格

> **响应:**

```javascript
{
  "symbol": "LTCBTC",		// 交易对
  "price": "4.00000200",		// 价格
  "time": 1589437530011   // 撮合引擎时间
}
```

> 或(当不发送symbol)

```javascript
[
	{
  		"symbol": "BTCUSDT",	// 交易对
  		"price": "6000.01",		// 价格
  		"time": 1589437530011   // 撮合引擎时间
	}
]
```

``
GET /fapi/v3/ticker/price
``

返回最近价格

**权重:**
* 单交易对`1`
* 无交易对`2`

**参数:**

 名称  |  类型  | 是否必需 |  描述
------ | ------ | -------- | ------
symbol | STRING | NO       | 交易对

* 不发送交易对参数，则会返回所有交易对信息


## 当前最优挂单

> **响应:**

```javascript
{
  "symbol": "BTCUSDT", // 交易对
  "bidPrice": "4.00000000", //最优买单价
  "bidQty": "431.00000000", //挂单量
  "askPrice": "4.00000200", //最优卖单价
  "askQty": "9.00000000", //挂单量
  "time": 1589437530011   // 撮合引擎时间
}
```
> 或(当不发送symbol)

```javascript
[
	{
  		"symbol": "BTCUSDT", // 交易对
  		"bidPrice": "4.00000000", //最优买单价
  		"bidQty": "431.00000000", //挂单量
  		"askPrice": "4.00000200", //最优卖单价
  		"askQty": "9.00000000", //挂单量
  		"time": 1589437530011   // 撮合引擎时间
	}
]
```

``
GET /fapi/v3/ticker/bookTicker
``

返回当前最优的挂单(最高买单，最低卖单)

**权重:**
* 单交易对`1`   
* 无交易对`2`

**参数:**

 名称  |  类型  | 是否必需 |  描述
------ | ------ | -------- | ------
symbol | STRING | NO       | 交易对

* 不发送交易对参数，则会返回所有交易对信息


## 获取指数价格成分

> **响应:**

```javascript
{
  "symbol": "BTCUSDT",         // 交易对
  "time": 1774077572319,       // 数据时间
  "references": [
    {
      "exchange": "binance",   // 来源交易所
      "symbol": "BTCUSDT",     // 来源交易所交易对
      "weight": "0.41441441"   // 权重
    },
    {
      "exchange": "okex",
      "symbol": "BTC-USDT",
      "weight": "0.13513513"
    },
    {
      "exchange": "coinbase",
      "symbol": "BTC-USDT",
      "weight": "0.13513513"
    },
    {
      "exchange": "gateio",
      "symbol": "BTC_USDT",
      "weight": "0.04504504"
    },
    {
      "exchange": "kucoin",
      "symbol": "BTC-USDT",
      "weight": "0.06756756"
    },
    {
      "exchange": "mxc",
      "symbol": "BTCUSDT",
      "weight": "0.06756756"
    },
    {
      "exchange": "bybit",
      "symbol": "BTCUSDT",
      "weight": "0.06756756"
    },
    {
      "exchange": "bitget",
      "symbol": "BTCUSDT",
      "weight": "0.06756756"
    }
  ]
}
```

> **错误响应(无效交易对):**

```javascript
{
  "code": -1000,
  "msg": "Invalid symbol."
}
```

``
GET /fapi/v3/indexreferences
``

查询指数价格的成分交易所及各交易所的权重

**权重:**
1

**参数:**

 名称  |  类型  | 是否必需 |  描述
------ | ------ | -------- | ------
symbol | STRING | YES      | 交易对


## 查询剩余可开仓名义价值

> **响应:**

```javascript
{
  "remainingOpenableNotionalValue": "200000" // 该交易对在指定杠杆下剩余可开仓的名义价值（USDT）；"-1" 表示不限制
}
```

``
GET /fapi/v3/remainingOpenableNotionalValue``

查询某交易对在指定杠杆下剩余可开仓的名义价值。该值为交易对维度的持仓量上限，与具体账户无关。

**权重:**
50

**参数:**

   名称    |  类型  | 是否必需 |       描述
---------- | ------ | -------- | -----------------
symbol     | STRING | YES      | 交易对
leverage   | INT    | YES      | 杠杆倍数，须为正整数

* 返回值为 `leverage` 所在杠杆档位的剩余可开仓额度。
* 若该交易对未配置持仓量上限，返回 `"-1"`。
* 若 `leverage` 小于等于 0 或超过已配置的最高杠杆档位，返回 `-4028 INVALID_LEVERAGE`。


## 持仓多空人数比

> **响应:**

```javascript
[
  {
    "symbol": "BTCUSDT",
    "longPct": "0.673",          // 多头人数占比
    "shortPct": "0.327",         // 空头人数占比
    "longShortRatio": "2.058",   // 多头人数 / 空头人数; 空头人数为 0 时返回 null
    "time": 1766400000000        // 数据统计时间
  }
]
```

``GET /fapi/v3/positionLongShortRatio``

查询各交易对持有多头仓位与持有空头仓位的用户人数比。

**权重:**

带 symbol 参数为 **1**;

不带 symbol 参数为 **10**

**参数:**

| 名称   | 类型   | 是否必需 | 描述   |
| ------ | ------ | -------- | ------ |
| symbol | STRING | NO       | 交易对 |

* 无论是否带 `symbol`，返回值都是数组。
* 统计的是用户人数，不是数量或名义价值。单向持仓与双向持仓不区分：多空两边都有的用户，两边各计 1 次。
* 数值均为保留 3 位小数的字符串。
* 带 `symbol` 且该交易对没有持仓时，`longPct` 和 `shortPct` 为 `"0.000"`，`longShortRatio` 为 `null`。
* 不带 `symbol` 时，只返回在交易中且有持仓的交易对。
* 数据每 30 秒刷新一次，相对实时数据可能有约 30 到 60 秒的延迟。
* 错误码：交易对无效返回 `-1121`；交易对不在可交易状态(如已下架或待上线)返回 `-4108`；数据暂时不可用返回 `-1000`。


## 挂单多空人数比

> **响应:**

```javascript
[
  {
    "symbol": "BTCUSDT",
    "longPct": "0.673",          // 买单人数占比
    "shortPct": "0.327",         // 卖单人数占比
    "longShortRatio": "2.058",   // 买单人数 / 卖单人数; 卖单人数为 0 时返回 null
    "time": 1766400000000        // 数据统计时间
  }
]
```

``GET /fapi/v3/openOrderLongShortRatio``

查询各交易对挂有买单与挂有卖单的用户人数比。

**权重:**

带 symbol 参数为 **1**;

不带 symbol 参数为 **10**

**参数:**

| 名称   | 类型   | 是否必需 | 描述   |
| ------ | ------ | -------- | ------ |
| symbol | STRING | NO       | 交易对 |

* 无论是否带 `symbol`，返回值都是数组。
* 统计的是用户人数，不是数量或名义价值。单向持仓与双向持仓不区分：多空两边都有的用户，两边各计 1 次。
* 数值均为保留 3 位小数的字符串。
* 带 `symbol` 且该交易对没有挂单时，`longPct` 和 `shortPct` 为 `"0.000"`，`longShortRatio` 为 `null`。
* 不带 `symbol` 时，只返回在交易中且有挂单的交易对。
* 数据每 30 秒刷新一次，相对实时数据可能有约 30 到 60 秒的延迟。
* 错误码：交易对无效返回 `-1121`；交易对不在可交易状态(如已下架或待上线)返回 `-4108`；数据暂时不可用返回 `-1000`。


# Websocket 行情推送

* 本篇所列出的所有wss接口baseurl: **wss://fstream.asterdex.com**
* 订阅单一stream格式为 **/ws/\<streamName\>**
* 组合streams的URL格式为 **/stream?streams=\<streamName1\>/\<streamName2\>/\<streamName3\>**
* 订阅组合streams时，事件payload会以这样的格式封装 **{"stream":"\<streamName\>","data":\<rawPayload\>}**
* stream名称中所有交易对均为**小写**
* 服务端每5分钟会发送ping帧，客户端应当在15分钟内回复pong帧，否则服务端会主动断开链接。允许客户端发送不成对的pong帧(即客户端可以以高于15分钟每次的频率发送pong帧保持链接)。
* Websocket服务器每秒最多接受10个订阅消息。
* 如果用户发送的消息超过限制，连接会被断开连接。反复被断开连接的IP有可能被服务器屏蔽。
* 单个连接最多可以订阅 **200** 个Streams。




## 实时订阅/取消数据流

* 以下数据可以通过websocket发送以实现订阅或取消订阅数据流。示例如下。
* 响应内容中的`id`是无符号整数，作为往来信息的唯一标识。

### 订阅一个信息流

> **响应**

  ```javascript
  {
    "result": null,
    "id": 1
  }
  ```

* **请求**

  	{    
    	"method": "SUBSCRIBE",    
    	"params":     
    	[   
      	"btcusdt@aggTrade",    
      	"btcusdt@depth"     
    	],    
    	"id": 1   
  	}



### 取消订阅一个信息流

> **响应**
  
  ```javascript
  {
    "result": null,
    "id": 312
  }
  ```

* **请求**

  {   
    "method": "UNSUBSCRIBE",    
    "params":     
    [    
      "btcusdt@depth"   
    ],    
    "id": 312   
  }



### 已订阅信息流

> **响应**
  
  ```javascript
  {
    "result": [
      "btcusdt@aggTrade"
    ],
    "id": 3
  }
  ```


* **请求**

  {   
    "method": "LIST_SUBSCRIPTIONS",    
    "id": 3   
  }     
 


### 设定属性
当前，唯一可以设置的属性是设置是否启用`combined`("组合")信息流。   
当使用`/ws/`("原始信息流")进行连接时，combined属性设置为`false`，而使用 `/stream/`进行连接时则将属性设置为`true`。


> **响应**
  
  ```javascript
  {
    "result": null
    "id": 5
  }
  ```

* **请求**

  {    
    "method": "SET_PROPERTY",    
    "params":     
    [   
      "combined",    
      true   
    ],    
    "id": 5   
  }




### 检索属性

> **响应**

  ```javascript
  {
    "result": true, // Indicates that combined is set to true.
    "id": 2
  }
  ```
  
* **请求**
  
  {   
    "method": "GET_PROPERTY",    
    "params":     
    [   
      "combined"   
    ],    
    "id": 2   
  }   
 



### 错误信息

错误信息 | 描述
---|---
{"code": 0, "msg": "Unknown property"} |  `SET_PROPERTY` 或 `GET_PROPERTY`中应用的参数无效
{"code": 1, "msg": "Invalid value type: expected Boolean"} | 仅接受`true`或`false`
{"code": 2, "msg": "Invalid request: property name must be a string"}| 提供的属性名无效
{"code": 2, "msg": "Invalid request: request ID must be an unsigned integer"}| 参数`id`未提供或`id`值是无效类型
{"code": 2, "msg": "Invalid request: unknown variant %s, expected one of `SUBSCRIBE`, `UNSUBSCRIBE`, `LIST_SUBSCRIPTIONS`, `SET_PROPERTY`, `GET_PROPERTY` at line 1 column 28"} | 错字提醒，或提供的值不是预期类型
{"code": 2, "msg": "Invalid request: too many parameters"}| 数据中提供了不必要参数
{"code": 2, "msg": "Invalid request: property name must be a string"} | 未提供属性名
{"code": 2, "msg": "Invalid request: missing field `method` at line 1 column 73"} | 数据未提供`method`
{"code":3,"msg":"Invalid JSON: expected value at line %s column %s"} | JSON 语法有误.




## 最新合约价格
aggTrade中的价格'p'或ticker/miniTicker中的价格'c'均可以作为最新成交价。

## 归集交易

> **Payload:**

```javascript
{
  "e": "aggTrade",  // 事件类型
  "E": 123456789,   // 事件时间
  "s": "BNBUSDT",    // 交易对
  "a": 5933014,		// 归集成交 ID
  "p": "0.001",     // 成交价格
  "q": "100",       // 成交量
  "f": 100,         // 被归集的首个交易ID
  "l": 105,         // 被归集的末次交易ID
  "T": 123456785,   // 成交时间
  "m": true         // 买方是否是做市方。如true，则此次成交是一个主动卖出单，否则是一个主动买入单。
}
```

同一价格、同一方向、同一时间(100ms计算)的trade会被聚合为一条.

**Stream Name:**       
``<symbol>@aggTrade``

**Update Speed:** 100ms





## 最新标记价格

> **Payload:**

```javascript
  {
    "e": "markPriceUpdate",  	// 事件类型
    "E": 1562305380000,      	// 事件时间
    "s": "BTCUSDT",          	// 交易对
    "p": "11794.15000000",   	// 标记价格
    "i": "11784.62659091",		// 现货指数价格
    "P": "11784.25641265",		// 预估结算价,仅在结算前最后一小时有参考价值
    "r": "0.00038167",       	// 资金费率
    "T": 1562306400000       	// 下次资金时间
  }
```


**Stream Name:**    
``<symbol>@markPrice`` 或 ``<symbol>@markPrice@1s``

**Update Speed:** 3000ms 或 1000ms






## 全市场最新标记价格

> **Payload:**

```javascript
[
  {
    "e": "markPriceUpdate",  	// 事件类型
    "E": 1562305380000,      	// 事件时间
    "s": "BTCUSDT",          	// 交易对
    "p": "11185.87786614",   	// 标记价格
    "i": "11784.62659091"		// 现货指数价格
    "P": "11784.25641265",		// 预估结算价,仅在结算前最后一小时有参考价值
    "r": "0.00030000",       	// 资金费率
    "T": 1562306400000       	// 下个资金时间
  }
]
```


**Stream Name:**    
``!markPrice@arr`` 或 ``!markPrice@arr@1s``

**Update Speed:** 3000ms 或 1000ms





## K线

> **Payload:**

```javascript
{
  "e": "kline",     // 事件类型
  "E": 123456789,   // 事件时间
  "s": "BNBUSDT",    // 交易对
  "k": {
    "t": 123400000, // 这根K线的起始时间
    "T": 123460000, // 这根K线的结束时间
    "s": "BNBUSDT",  // 交易对
    "i": "1m",      // K线间隔
    "f": 100,       // 这根K线期间第一笔成交ID
    "L": 200,       // 这根K线期间末一笔成交ID
    "o": "0.0010",  // 这根K线期间第一笔成交价
    "c": "0.0020",  // 这根K线期间末一笔成交价
    "h": "0.0025",  // 这根K线期间最高成交价
    "l": "0.0015",  // 这根K线期间最低成交价
    "v": "1000",    // 这根K线期间成交量
    "n": 100,       // 这根K线期间成交笔数
    "x": false,     // 这根K线是否完结(是否已经开始下一根K线)
    "q": "1.0000",  // 这根K线期间成交额
    "V": "500",     // 主动买入的成交量
    "Q": "0.500",   // 主动买入的成交额
    "B": "123456"   // 忽略此参数
  }
}
```

K线stream逐秒推送所请求的K线种类(最新一根K线)的更新。推送间隔250毫秒(如有刷新)

**订阅Kline需要提供间隔参数，最短为分钟线，最长为月线。支持以下间隔:**

m -> 分钟; h -> 小时; d -> 天; w -> 周; M -> 月

* 1m
* 3m
* 5m
* 15m
* 30m
* 1h
* 2h
* 4h
* 6h
* 8h
* 12h
* 1d
* 3d
* 1w
* 1M

**Stream Name:**    
``<symbol>@kline_<interval>``

**Update Speed:** 250ms




## 按Symbol的精简Ticker

> **Payload:**

```javascript
  {
    "e": "24hrMiniTicker",  // 事件类型
    "E": 123456789,         // 事件时间(毫秒)
    "s": "BNBUSDT",          // 交易对
    "c": "0.0025",          // 最新成交价格
    "o": "0.0010",          // 24小时前开始第一笔成交价格
    "h": "0.0025",          // 24小时内最高成交价
    "l": "0.0010",          // 24小时内最低成交价
    "v": "10000",           // 成交量
    "q": "18"               // 成交额
  }
```

按Symbol刷新的24小时精简ticker信息.

**Stream Name:**     
``<symbol>@miniTicker`

**Update Speed:** 500ms



## 全市场的精简Ticker

> **Payload:**

```javascript
[  
  {
    "e": "24hrMiniTicker",  // 事件类型
    "E": 123456789,         // 事件时间(毫秒)
    "s": "BNBUSDT",          // 交易对
    "c": "0.0025",          // 最新成交价格
    "o": "0.0010",          // 24小时前开始第一笔成交价格
    "h": "0.0025",          // 24小时内最高成交价
    "l": "0.0010",          // 24小时内最低成交价
    "v": "10000",           // 成交量
    "q": "18"               // 成交额
  }
]
```

所有symbol24小时精简ticker信息.需要注意的是，只有发生变化的ticker更新才会被推送。

**Stream Name:**     
`!miniTicker@arr`

**Update Speed:** 1000ms




## 按Symbol的完整Ticker


> **Payload:**

```javascript
{
  "e": "24hrTicker",  // 事件类型
  "E": 123456789,     // 事件时间
  "s": "BNBUSDT",      // 交易对
  "p": "0.0015",      // 24小时价格变化
  "P": "250.00",      // 24小时价格变化(百分比)
  "w": "0.0018",      // 平均价格
  "c": "0.0025",      // 最新成交价格
  "Q": "10",          // 最新成交价格上的成交量
  "o": "0.0010",      // 24小时内第一比成交的价格
  "h": "0.0025",      // 24小时内最高成交价
  "l": "0.0010",      // 24小时内最低成交价
  "v": "10000",       // 24小时内成交量
  "q": "18",          // 24小时内成交额
  "O": 0,             // 统计开始时间
  "C": 86400000,      // 统计关闭时间
  "F": 0,             // 24小时内第一笔成交交易ID
  "L": 18150,         // 24小时内最后一笔成交交易ID
  "n": 18151          // 24小时内成交数
}
```

按Symbol刷新的24小时完整ticker信息

**Stream Name:**     
``<symbol>@ticker``

**Update Speed:** 500ms



## 全市场的完整Ticker


> **Payload:**

```javascript
[
	{
	  "e": "24hrTicker",  // 事件类型
	  "E": 123456789,     // 事件时间
	  "s": "BNBUSDT",      // 交易对
	  "p": "0.0015",      // 24小时价格变化
	  "P": "250.00",      // 24小时价格变化(百分比)
	  "w": "0.0018",      // 平均价格
	  "c": "0.0025",      // 最新成交价格
	  "Q": "10",          // 最新成交价格上的成交量
	  "o": "0.0010",      // 24小时内第一比成交的价格
	  "h": "0.0025",      // 24小时内最高成交价
	  "l": "0.0010",      // 24小时内最低成交价
	  "v": "10000",       // 24小时内成交量
	  "q": "18",          // 24小时内成交额
	  "O": 0,             // 统计开始时间
	  "C": 86400000,      // 统计结束时间
	  "F": 0,             // 24小时内第一笔成交交易ID
	  "L": 18150,         // 24小时内最后一笔成交交易ID
	  "n": 18151          // 24小时内成交数
	}
]	
```

所有symbol 24小时完整ticker信息.需要注意的是，只有发生变化的ticker更新才会被推送。

**Stream Name:**     
``!ticker@arr``

**Update Speed:** 1000ms


## 按Symbol的最优挂单信息

> **Payload:**

```javascript
{
  "e":"bookTicker",		// 事件类型
  "u":400900217,     	// 更新ID
  "E": 1568014460893,	// 事件推送时间
  "T": 1568014460891,	// 撮合时间
  "s":"BNBUSDT",     	// 交易对
  "b":"25.35190000", 	// 买单最优挂单价格
  "B":"31.21000000", 	// 买单最优挂单数量
  "a":"25.36520000", 	// 卖单最优挂单价格
  "A":"40.66000000"  	// 卖单最优挂单数量
}
```


实时推送指定交易对最优挂单信息

**Stream Name:** `<symbol>@bookTicker`

**Update Speed:** 实时





## 全市场最优挂单信息

> **Payload:**

```javascript
{
  // Same as <symbol>@bookTicker payload
}
```

所有交易对交易对最优挂单信息

**Stream Name:** `!bookTicker`

**Update Speed:** 实时



##强平订单

> **Payload:**

```javascript
{

	"e":"forceOrder",                   // 事件类型
	"E":1568014460893,                  // 事件时间
	"o":{
	
		"s":"BTCUSDT",                   // 交易对
		"S":"SELL",                      // 订单方向
		"o":"LIMIT",                     // 订单类型
		"f":"IOC",                       // 有效方式
		"q":"0.014",                     // 订单数量
		"p":"9910",                      // 订单价格
		"ap":"9910",                     // 平均价格
		"X":"FILLED",                    // 订单状态
		"l":"0.014",                     // 订单最近成交量
		"z":"0.014",                     // 订单累计成交量
		"T":1568014460893,          	 // 交易时间
	
	}

}
```

推送特定`symbol`的强平订单快照信息。

1000ms内至多仅推送一条最近的强平订单作为快照

**Stream Name:**  ``<symbol>@forceOrder``

**Update Speed:** 1000ms





## 有限档深度信息

> **Payload:**

```javascript
{
  "e": "depthUpdate", 			// 事件类型
  "E": 1571889248277, 			// 事件时间
  "T": 1571889248276, 			// 交易时间
  "s": "BTCUSDT",
  "U": 390497796,
  "u": 390497878,
  "pu": 390497794,
  "b": [          				// 买方
    [
      "7403.89",  				// 价格
      "0.002"     				// 数量
    ],
    [
      "7403.90",
      "3.906"
    ],
    [
      "7404.00",
      "1.428"
    ],
    [
      "7404.85",
      "5.239"
    ],
    [
      "7405.43",
      "2.562"
    ]
  ],
  "a": [          				// 卖方
    [
      "7405.96",  				// 价格
      "3.340"     				// 数量
    ],
    [
      "7406.63",
      "4.525"
    ],
    [
      "7407.08",
      "2.475"
    ],
    [
      "7407.15",
      "4.800"
    ],
    [
      "7407.20",
      "0.175"
    ]
  ]
}
```

推送有限档深度信息。levels表示几档买卖单信息, 可选 5/10/20档

**Stream Names:** `<symbol>@depth<levels>` 或 `<symbol>@depth<levels>@500ms` 或 `<symbol>@depth<levels>@100ms`.  

**Update Speed:** 250ms 或 500ms 或 100ms




## 增量深度信息

> **Payload:**

```javascript
{
  "e": "depthUpdate", 	// 事件类型
  "E": 123456789,     	// 事件时间
  "T": 123456788,     	// 撮合时间
  "s": "BNBUSDT",      	// 交易对
  "U": 157,           	// 从上次推送至今新增的第一个 update Id
  "u": 160,           	// 从上次推送至今新增的最后一个 update Id
  "pu": 149,          	// 上次推送的最后一个update Id(即上条消息的‘u’)
  "b": [              	// 变动的买单深度
    [
      "0.0024",       	// 价格
      "10"           	// 数量
    ]
  ],
  "a": [              	// 变动的卖单深度
    [
      "0.0026",       	// 价格
      "100"          	// 数量
    ]
  ]
}
```

orderbook的变化部分，推送间隔250毫秒,500毫秒，100毫秒(如有刷新)

**Stream 名称:**     
``<symbol>@depth`` OR ``<symbol>@depth@500ms`` OR ``<symbol>@depth@100ms``

**Update Speed:** 250ms 或 500ms 或 100ms


## 如何正确在本地维护一个orderbook副本
1. 订阅 **wss://fstream.asterdex.com/stream?streams=btcusdt@depth**
2. 开始缓存收到的更新。同一个价位，后收到的更新覆盖前面的。
3. 访问Rest接口 **https://fapi.asterdex.com/fapi/v3/depth?symbol=BTCUSDT&limit=1000**获得一个1000档的深度快照
4. 将目前缓存到的信息中`u`< 步骤3中获取到的快照中的`lastUpdateId`的部分丢弃(丢弃更早的信息，已经过期)。
5. 将深度快照中的内容更新到本地orderbook副本中，并从websocket接收到的第一个`U` <= `lastUpdateId` **且** `u` >= `lastUpdateId` 的event开始继续更新本地副本。
6. 每一个新event的`pu`应该等于上一个event的`u`，否则可能出现了丢包，请从step3重新进行初始化。
7. 每一个event中的挂单量代表这个价格目前的挂单量**绝对值**，而不是相对变化。
8. 如果某个价格对应的挂单量为0，表示该价位的挂单已经撤单或者被吃，应该移除这个价位。




# 账户和交易接口

<aside class="warning">
考虑到剧烈行情下, RESTful接口可能存在查询延迟，我们强烈建议您优先从Websocket user data stream推送的消息来获取订单，成交，仓位等信息。
</aside>


## 更改持仓模式(TRADE)

> **响应:**

```javascript
{
	"code": 200,
	"msg": "success"
}
```

``
POST /fapi/v3/positionSide/dual``

变换用户在 ***所有symbol*** 合约上的持仓模式：双向持仓或单向持仓。   

**权重:**
1

**参数:**

   名称    |  类型  | 是否必需 |       描述
---------- | ------ | -------- | -----------------
dualSidePosition | STRING   | YES      | "true": 双向持仓模式；"false": 单向持仓模式



## 查询持仓模式(USER_DATA)

> **响应:**

```javascript
{
	"dualSidePosition": true // "true": 双向持仓模式；"false": 单向持仓模式
}
```

``
GET /fapi/v3/positionSide/dual``

查询用户目前在 ***所有symbol*** 合约上的持仓模式：双向持仓或单向持仓。     

**权重:**
30

## 更改STP模式(TRADE)

> **响应:**

```javascript
{
	"code": 200,
	"msg": "success"
}
```

``
POST /fapi/v3/stpMode``

变换用户在 ***所有symbol*** 合约上的STP（自成交防止）模式。

**权重:**
1

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| stpMode | ENUM | YES | `EXPIRE_TAKER`: 撤销taker订单；`EXPIRE_MAKER`: 撤销maker订单；`EXPIRE_BOTH`: 同时撤销双方订单 |
| nonce | LONG | YES | 微秒级时间戳 |
| signer | STRING | YES | API钱包地址 |
| signature | STRING | YES | 签名 |

## 查询STP模式(USER_DATA)

> **响应:**

```javascript
{
	"stpMode": "EXPIRE_TAKER" // 当前STP模式
}
```

``
GET /fapi/v3/stpMode``

查询用户目前在 ***所有symbol*** 合约上的STP（自成交防止）模式。

**权重:**
30

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| nonce | LONG | YES | 微秒级时间戳 |
| signer | STRING | YES | API钱包地址 |
| signature | STRING | YES | 签名 |

## 更改联合保证金模式(TRADE)

> **响应:**

```javascript
{
	"code": 200,
	"msg": "success"
}
```

``
POST /fapi/v3/multiAssetsMargin``

变换用户在 ***所有symbol*** 合约上的联合保证金模式：开启或关闭联合保证金模式。   

**权重:**
1

**参数:**

   名称    |  类型  | 是否必需 |       描述
---------- | ------ | -------- | -----------------
multiAssetsMargin | STRING   | YES      | "true": 联合保证金模式开启；"false": 联合保证金模式关闭



## 查询联合保证金模式(USER_DATA)

> **响应:**

```javascript
{
	"multiAssetsMargin": true // "true": 联合保证金模式开启；"false": 联合保证金模式关闭
}
```

``
GET /fapi/v3/multiAssetsMargin``

查询用户目前在 ***所有symbol*** 合约上的联合保证金模式。      

**权重:**
30

**参数:**

   名称    |  类型  | 是否必需 |       描述
---------- | ------ | -------- | -----------------


## 资产兑换 (TRADE)

> **响应:**

```javascript
{
  "accountId": 123456,
  "asset": "USDT",      // 兑换后余额发生变动的资产
  "balance": "100.50",  // 兑换后该资产的钱包余额
  "updateTime": 1774077572319
}
```

``
POST /fapi/v3/assetExchange``

在联合保证金模式下手动触发账户的资产兑换（等同于阈值为 0 的自动资产兑换）。

**权重:**
1

**参数:**

   名称    |  类型  | 是否必需 |       描述
---------- | ------ | -------- | -----------------
signer     | STRING | YES      | API钱包地址
nonce      | LONG   | YES      | 微秒级时间戳
signature  | STRING | YES      | 签名

* 无需业务参数，只需传入上述通用鉴权参数。
* 仅在联合保证金模式下可用，否则返回 `-4212` "User can not asset exchange while not in joint margin mode"。
* 若本次未发生兑换，响应体为空。


## 下单 (TRADE)


> **响应:**

```javascript
{
 	"clientOrderId": "testOrder", // 用户自定义的订单号
 	"cumQty": "0",
 	"cumQuote": "0", // 成交金额
 	"executedQty": "0", // 成交量
 	"orderId": 22542179, // 系统订单号
 	"avgPrice": "0.00000",	// 平均成交价
 	"origQty": "10", // 原始委托数量
 	"price": "0", // 委托价格
 	"reduceOnly": false, // 仅减仓
 	"side": "SELL", // 买卖方向
 	"positionSide": "SHORT", // 持仓方向
 	"status": "NEW", // 订单状态
 	"stopPrice": "0", // 触发价，对`TRAILING_STOP_MARKET`无效
 	"closePosition": false,   // 是否条件全平仓
 	"symbol": "BTCUSDT", // 交易对
 	"timeInForce": "GTC", // 有效方法
 	"type": "TRAILING_STOP_MARKET", // 订单类型
 	"origType": "TRAILING_STOP_MARKET",  // 触发前订单类型
 	"activatePrice": "9020", // 跟踪止损激活价格, 仅`TRAILING_STOP_MARKET` 订单返回此字段
  	"priceRate": "0.3",	// 跟踪止损回调比例, 仅`TRAILING_STOP_MARKET` 订单返回此字段
 	"updateTime": 1566818724722, // 更新时间
 	"workingType": "CONTRACT_PRICE", // 条件价格触发类型
 	"priceProtect": false,           // 是否开启条件单触发保护
 	"pegPriceType": "",              // BBO peg 模式，仅 peg 订单返回
 	"stpMode": ""                    // 自成交防止（STP）模式，仅设置了该字段的订单返回
}
```

``
POST /fapi/v3/order ``

**权重:**
0

**参数:**

名称              |  类型   | 是否必需   | 描述
---------------- | ------- | -------- | ---
symbol           | STRING  | YES      | 交易对
side             | ENUM    | YES      | 买卖方向 `SELL`, `BUY`
positionSide     | ENUM	    | NO       | 持仓方向，单向持仓模式下非必填，默认且仅可填`BOTH`;在双向持仓模式下必填,且仅可选择 `LONG` 或 `SHORT`  
type             | ENUM    | YES      | 订单类型 `LIMIT`, `MARKET`, `STOP`, `TAKE_PROFIT`, `STOP_MARKET`, `TAKE_PROFIT_MARKET`, `TRAILING_STOP_MARKET`
reduceOnly       | STRING  | NO       | `true`, `false`; 非双开模式下默认`false`；双开模式下不接受此参数； 使用`closePosition`不支持此参数。
quantity         | DECIMAL | NO     	 | 下单数量,使用`closePosition`不支持此参数。
price            | DECIMAL | NO       | 委托价格
newClientOrderId | STRING  | NO       | 用户自定义的订单号，不可以重复出现在挂单中。如空缺系统会自动赋值。必须满足正则规则 `^[\.A-Z\:/a-z0-9_-]{1,36}$`
stopPrice        | DECIMAL | NO       | 触发价, 仅 `STOP`, `STOP_MARKET`, `TAKE_PROFIT`, `TAKE_PROFIT_MARKET` 需要此参数
closePosition    | STRING  | NO       | `true`, `false`；触发后全部平仓，仅支持`STOP_MARKET`和`TAKE_PROFIT_MARKET`；不与`quantity`合用；自带只平仓效果，不与`reduceOnly` 合用
activationPrice  | DECIMAL | NO       | 追踪止损激活价格，仅`TRAILING_STOP_MARKET` 需要此参数, 默认为下单当前市场价格(支持不同`workingType`)
callbackRate     | DECIMAL | NO       | 追踪止损回调比例，可取值范围[0.1, 5],其中 1代表1% ,仅`TRAILING_STOP_MARKET` 需要此参数
timeInForce      | ENUM    | NO       | [有效方法](#枚举定义)
workingType      | ENUM    | NO       | stopPrice 触发类型: `MARK_PRICE`(标记价格), `CONTRACT_PRICE`(合约最新价). 默认 `CONTRACT_PRICE`
priceProtect | STRING | NO | 条件单触发保护："TRUE","FALSE", 默认"FALSE". 仅 `STOP`, `STOP_MARKET`, `TAKE_PROFIT`, `TAKE_PROFIT_MARKET` 需要此参数
newOrderRespType | ENUM    | NO       | "ACK", "RESULT", 默认 "ACK"
pegPriceType     | ENUM    | NO       | BBO peg 模式: `COUNTERPARTY_1` 或 `QUEUE_1`。撮合引擎基于订单簿的 BBO 解析实际价格：`LIMIT` 订单在下单时解析，`STOP` / `TAKE_PROFIT` 订单在触发时解析。默认不使用 peg。
stpMode          | ENUM    | NO       | 本订单的自成交防止（STP）模式，覆盖账户级默认设置。`EXPIRE_TAKER`：撤销taker订单；`EXPIRE_MAKER`：撤销maker订单；`EXPIRE_BOTH`：同时撤销双方订单。

根据 order `type`的不同，某些参数强制要求，具体如下:

Type                 |           强制要求的参数
----------------------------------- | ----------------------------------
`LIMIT`                             | `timeInForce`, `quantity`, `price`
`MARKET`                            | `quantity`
`STOP`, `TAKE_PROFIT`               | `quantity`,  `price`, `stopPrice`
`STOP_MARKET`, `TAKE_PROFIT_MARKET` | `stopPrice`
`TRAILING_STOP_MARKET`              | `callbackRate`



* 订单类型为 `STOP`, 参数 `timeInForce` 可以传（默认 `GTC`）。
* 订单类型为 `TAKE_PROFIT`, 参数 `timeInForce` 可以传（默认 `GTC`）。
* 对于 `STOP_MARKET`, `TAKE_PROFIT_MARKET`, `TRAILING_STOP_MARKET`：若传入 `timeInForce`，只接受 `GTC`，传入其他值将被拒绝。
* 传入与所选 `type` 不匹配的参数（如 `LIMIT` 携带 `stopPrice`；`MARKET` 携带 `timeInForce`、`price` 或 `stopPrice`；`STOP_MARKET`/`TAKE_PROFIT_MARKET` 携带 `price`）会返回错误 (`PARAM_NOT_REQUIRED`)，而不是被静默忽略。
* 条件单的触发必须:
	
	* 如果订单参数`priceProtect`为true:
		* 达到触发价时，`MARK_PRICE`(标记价格)与`CONTRACT_PRICE`(合约最新价)之间的价差不能超过改symbol触发保护阈值
		* 触发保护阈值请参考接口`GET /fapi/v3/exchangeInfo` 返回内容相应symbol中"triggerProtect"字段

	* `STOP`, `STOP_MARKET` 止损单:
		* 买入: 最新合约价格/标记价格高于等于触发价`stopPrice`
		* 卖出: 最新合约价格/标记价格低于等于触发价`stopPrice`
	* `TAKE_PROFIT`, `TAKE_PROFIT_MARKET` 止盈单:
		* 买入: 最新合约价格/标记价格低于等于触发价`stopPrice`
		* 卖出: 最新合约价格/标记价格高于等于触发价`stopPrice`

	* `TRAILING_STOP_MARKET` 跟踪止损单:
		* 买入: 当合约价格/标记价格区间最低价格低于激活价格`activationPrice`,且最新合约价格/标记价高于等于最低价设定回调幅度。
		* 卖出: 当合约价格/标记价格区间最高价格高于激活价格`activationPrice`,且最新合约价格/标记价低于等于最高价设定回调幅度。

* `TRAILING_STOP_MARKET` 跟踪止损单如果遇到报错 ``{"code": -2021, "msg": "Order would immediately trigger."}``    
表示订单不满足以下条件:
	* 买入: 指定的`activationPrice` 必须小于 latest price
	* 卖出: 指定的`activationPrice` 必须大于 latest price

* `newOrderRespType` 如果传 `RESULT`:
	* `MARKET` 订单将直接返回成交结果；
	* 配合使用特殊 `timeInForce` 的 `LIMIT` 订单将直接返回成交或过期拒绝结果。

* `STOP_MARKET`, `TAKE_PROFIT_MARKET` 配合 `closePosition`=`true`:
	* 条件单触发依照上述条件单触发逻辑
	* 条件触发后，平掉当时持有所有多头仓位(若为卖单)或当时持有所有空头仓位(若为买单)
	* 不支持 `quantity` 参数
	* 自带只平仓属性，不支持`reduceOnly`参数
	* 双开模式下,`LONG`方向上不支持`BUY`; `SHORT` 方向上不支持`SELL`


## 测试下单接口 (TRADE)


> **响应:**

```javascript
字段与下单接口一致，但均为无效值
```


``
POST /fapi/v3/order/test``

用于测试订单请求，但不会提交到撮合引擎

**权重:**
1

**参数:**

参考 `POST /fapi/v3/order`

## 修改订单 (TRADE)

> **响应:**

```javascript
{ 
	'orderId': 405,  //订单号
	'symbol': 'GOOGLUSDT', //交易对
	'status': 'NEW', //订单状态
	'clientOrderId': 'uOLCC3aiCou3z2YL0sxWIX',  //用户自定义的订单号
	'price': '295.50',  //委托价格
	'avgPrice': '0.00000', // 平均成交价
	'origQty': '0.150',  // 原始委托数量
	'executedQty': '0', // 成交量
	'cumQty': '0', 
	'cumQuote': '0',  // 成交金额
	'timeInForce': 'GTC',  // 有效方法
	'type': 'LIMIT',  // 订单类型
	'reduceOnly': False,  // 仅减仓
	'closePosition': False,  // 是否条件全平仓
	'side': 'BUY',   //买卖方向
	'positionSide': 'BOTH',   // 持仓方向
	'stopPrice': '0',  // 触发价，对`TRAILING_STOP_MARKET`无效
	'workingType': 'CONTRACT_PRICE',  // 条件价格触发类型
	'priceProtect': False,  // 是否开启条件单触发保护
	'origType': 'LIMIT',  // 触发前订单类型
	'updateTime': 1776311274450, //更新时间
	'pegPriceType': '',  // BBO peg 模式，仅 peg 订单返回
	'stpMode': ''  // 自成交防止（STP）模式，仅设置了该字段的订单返回
}
```

``
PUT /fapi/v3/order  ``

**权重:**
1

**参数:**

名称              |  类型   | 是否必需   | 描述
---------------- | ------- | -------- | ----
orderId | LONG  |  NO  |系统订单号
origClientOrderId  |  STRING |  NO |  用户自定义的订单号
symbol |  STRING |  YES|  交易对
side | ENUM | NO | 可选的订单方向；若传入，会与订单实际方向进行校验。
quantity  |   DECIMAL|  YES | 下单数量
price  |  DECIMAL | YES | 委托价格


* orderId 与 origClientOrderId 必须至少发送一个，同时发送则以 order id为准
* quantity 与 price 均必须发送
* 当新订单的quantity 或 price不满足PRICE_FILTER / PERCENT_FILTER / LOT_SIZE限制，修改会被拒绝，原订单依旧被保留
订单只支持limit类型
* 同一订单修改次数最多10000次
* 改单成功后，订单时间优先级重置，重新排至同价位队列末尾。注：该规则对仅调整数量、不调整价格的改单同样适用。
* **BBO peg 订单**（使用 `pegPriceType` = `COUNTERPARTY_1` / `QUEUE_1` 下的订单）：撮合引擎依据订单簿解析实际价格（`LIMIT` 订单在下单时解析，`STOP` / `TAKE_PROFIT` 订单在触发时解析）。普通 modify 无法改变 peg 解析后的价格。若需要持续追踪 BBO，请使用追单接口 `POST /fapi/v3/chase`。

## 追单 (TRADE)

> **响应:**

```javascript
{
    "strategyId": 12345,
    "clientStrategyId": "my_chase_1",
    "symbol": "BTCUSDT",
    "side": "BUY",
    "positionSide": "BOTH",
    "quantity": "0.1",
    "quantityUnit": "BASE",
    "reduceOnly": false,
    "chaseOffset": "0.5",
    "chaseOffsetType": "ABSOLUTE",
    "maxChaseOffset": "10.0",
    "maxChaseOffsetType": "ABSOLUTE",
    "timeInForce": "GTX",
    "strategyStatus": "NEW",
    "bookTime": 1747728000000,
    "updateTime": 1747728000000
}
```

``POST /fapi/v3/chase``

下一笔**追单策略订单** —— BBO peg GTX 限价单，自动跟随最优买/卖价重新挂单。策略服务每个 tick 轮询订单簿，实时修改委托价格，使订单保持在盘口前列，直到成交或市场偏离原始 BBO 超过 `maxChaseOffset`。

**权重:** 1

**参数:**

| 名称               | 类型    | 是否必需   | 描述                                                                                                                                                              |
| ------------------ | ------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| symbol             | STRING  | YES        | 交易对。                                                                                                                                                          |
| side               | ENUM    | YES        | `BUY` 或 `SELL`。缺失/空值返回 `"Mandatory parameter 'side' was not sent, was empty/null, or malformed."`                                                          |
| positionSide       | ENUM    | NO         | 单向持仓模式默认 `BOTH`；双向持仓模式必须传 `LONG` 或 `SHORT`。                                                                                                    |
| quantityUnit       | STRING  | YES        | `BASE`（数量以标的资产计价，如 BTC）或 `QUOTE`（数量以计价资产计价，如 USDT）。`QUOTE` 时系统按 mark price 换算到 BASE，并按 `stepSize` 向下取整（见校验规则）。                    |
| quantity           | DECIMAL | YES        | 数量，单位由 `quantityUnit` 决定。                                                                                                                                |
| reduceOnly         | STRING  | NO         | `"true"` 或 `"false"`（大小写不敏感）。任何其他值会被拒绝。默认 `"false"`。                                                                                        |
| chaseOffset        | DECIMAL | NO         | 距 BBO 的偏移量。默认 `"0"`（完全贴近 BBO）。必须 ≥ 0 且为 `tickSize` 的倍数。买单价 = `bid1 − chaseOffset`；卖单价 = `ask1 + chaseOffset`。                          |
| chaseOffsetType    | STRING  | NO         | `ABSOLUTE`（默认）。v1 仅支持 `ABSOLUTE`。`PERCENTAGE` 后续支持。                                                                                                          |
| maxChaseOffset     | DECIMAL | NO         | 相对原始 BBO 允许偏移的最大距离，超出后追单自动撤销。必须 > 0。若不传，则不应用基于距离的自动撤销，且所传的 `maxChaseOffsetType` 将被忽略。                          |
| maxChaseOffsetType | STRING  | NO         | `ABSOLUTE` 或 `PERCENTAGE`（默认 `ABSOLUTE`）。`ABSOLUTE`：同价格单位，必须为 `tickSize` 倍数；`PERCENTAGE`：≤ 2 位小数。                                            |
| timeInForce        | ENUM    | NO         | 默认 `GTX`（post-only）。详见[枚举定义：有效方式](#枚举定义)。                                                                                            |
| clientStrategyId   | STRING  | NO         | 用户自定义策略 id。未传则自动生成。**长度 ≤ 28 字符**（DB 字段为 `varchar(28)`）。须满足 `^[\.A-Z\:/a-z0-9_-]{1,28}$`。                                              |

**校验规则:**

* `side` 必填。
* `reduceOnly` 仅接受 `"true"` / `"false"`（大小写不敏感）。其他值返回 `INVALID_PARAMETER`，参数名为 `reduceOnly`。
* `chaseOffset` 必须 ≥ 0 且为 `tickSize` 倍数。
* `chaseOffsetType` / `maxChaseOffsetType` 必须为 `ABSOLUTE` 或 `PERCENTAGE`；非法值返回 `INVALID_PARAMETER`（不再误用 `INVALID_CHASE_OFFSET`）。
* `chaseOffsetType` 目前仅支持 `ABSOLUTE`。`PERCENTAGE` 为合法值，但 `chaseOffset` 尚未实现，返回 `UNSUPPORTED_OPERATION`。（`maxChaseOffsetType` 两者均支持。）
* 数量 / 名义价值下限（仅开仓单；`reduceOnly` 单豁免名义价值下限）：`quantityUnit = BASE` 时，`quantity` 必须 ≥ 交易对 `marketMinQty`（否则 `QTY_LESS_THAN_MIN_QTY`），且 `quantity × markPrice` 必须 ≥ 交易对 `minNotional`（否则 `MIN_NOTIONAL`）；`quantityUnit = QUOTE` 时，计价金额必须 ≥ `minNotional`（否则 `MIN_NOTIONAL`），且 `quoteQty / markPrice` 必须 ≥ `marketMinQty`（否则 `QTY_LESS_THAN_MIN_QTY`）。
* `maxChaseOffsetType = PERCENTAGE` 时，输入值小数位数 ≤ 2（线上以 ×100 存储，如 `"1"` → 1.00%，`"100"` → 100.00%）。
* `maxChaseOffsetType = ABSOLUTE` 时，`maxChaseOffset` 必须为 `tickSize` 倍数。
* `clientStrategyId` 长度必须 ≤ 28 字符。
* OI cap 校验：`quantityUnit = QUOTE` 时按 mark price 换算到 BASE 数量进行 symbol-leverage OI 档位校验，公式 `qtyBase = qtyQuote × 10^quantityDecimal / markPrice`。
* `quantityUnit = QUOTE` 换算：按当前 mark price 将计价金额换算为 BASE 数量，并按交易对 `stepSize` **向下**取整，随后再次校验：换算后数量必须 > 0 且 ≥ `minQty`（否则 `QTY_LESS_THAN_MIN_QTY`），且 ≤ `maxQty`（否则 `QTY_GREATER_THAN_MAX_QTY`）；开仓单换算后数量 × `markPrice` 仍须 ≥ `minNotional`（否则 `MIN_NOTIONAL`）——按 `stepSize` 向下取整可能使订单价值低于 `minNotional`，即使提交的金额高于它（例如 mark price 2.00、`stepSize` 1 时，5.5 USDT → 2 个 = 4 USDT）。mark price 不可用时拒单，返回 `-4125 STRATEGY_ORDER_TRIGGER_FAILURE`。

**行为:**

* 初始订单以 GTX（post-only）LIMIT 形式发出，`pegPriceType = QUEUE_1`、`pegOffset` 取符号（买单为负，卖单为正）。
* 策略服务每秒轮询，将订单价格修改为 `bid1 − chaseOffset`（买单）或 `ask1 + chaseOffset`（卖单），跟随 BBO 移动。
* 当市场偏移超过 `maxChaseOffset` 时**自动撤销**，原因为 `OFFSET_CANCELLED`。
* 追单在以下情形终止：成交、用户撤单（`DELETE /fapi/v3/order`）、`maxChaseOffset` 触发。
* 修改进行中追单的 `quantity`、`chaseOffset`、`maxChaseOffset`，请使用 `POST /fapi/v3/updateChase`（见[修改追单](#修改追单-trade)）。

## 修改追单 (TRADE)

> **响应:**

```javascript
{
    "strategyId": 12345,
    "clientStrategyId": "my_chase_1",
    "strategyType": "CHASE",
    "strategyStatus": "WORKING",
    "updateStatus": "SUCCESS",
    "updateTime": 1747728060000,
    "failureCode": 0,
    "quantity": "0.200",          // 总数量，单位为追单的 quantityUnit
    "executedQty": "0.050",       // 已成交数量，币数量
    "chaseOffset": "0.5",
    "maxChaseOffset": "10.0",     // 追单没有边界时不返回
    "maxChaseOffsetType": "ABSOLUTE",
    "maxChasePrice": "67010.5",   // 追单没有边界时不返回
    "currentPrice": "67000.5",    // 追单挂单的当前价格
    "currentQty": "0.200"         // 追单挂单的总数量（币数量），含已成交部分
}
```

> **响应（策略服务拒绝改单）:**

```javascript
{
    "strategyId": 12345,
    "clientStrategyId": "my_chase_1",
    "strategyType": "CHASE",
    "strategyStatus": "WORKING",
    "updateStatus": "FAIL",
    "updateTime": 1747728060000,
    "failureCode": -1130,
    "failureReason": "nothing to update"
}
```

``POST /fapi/v3/updateChase``

修改一笔进行中的**追单**：可以改总数量 `quantity`、`chaseOffset`、`maxChaseOffset`。追单的 `strategyId`、`side`、`positionSide`、`reduceOnly`、`quantityUnit`、`maxChaseOffsetType` 保持不变。传 `query=true` 时不做任何修改，只返回追单的当前参数。

**权重:** 1。同时计入下单频率限制（权重 1，与 `PUT /fapi/v3/order` 相同）。

**参数:**

| 名称             | 类型    | 是否必需 | 描述                                                                                                                                       |
| ---------------- | ------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| symbol           | STRING  | YES      | 追单的交易对。                                                                                                                             |
| strategyId       | LONG    | NO       | 要修改的追单。`strategyId` 与 `clientStrategyId` 至少传一个；都传时以 `strategyId` 为准。                                                 |
| clientStrategyId | STRING  | NO       | 按进行中追单的 `clientStrategyId` 指定要修改的追单。长度 ≤ 28 个字符。                                                                     |
| quantity         | DECIMAL | NO       | 改单后的**总数量**（含已成交部分），单位由 `quantityUnit` 指定。必须大于已成交数量。                                                       |
| quantityUnit     | STRING  | NO       | 传 `quantity` 时必填：`BASE` 或 `QUOTE`（不区分大小写），表示 `quantity` 的单位。见校验规则。                                              |
| chaseOffset      | DECIMAL | NO       | 新的距 BBO 偏移量。必须 ≥ 0 且为 `tickSize` 的倍数。`0` 表示完全贴近 BBO。                                                                 |
| maxChaseOffset   | DECIMAL | NO       | 新的边界，按追单当前的 `maxChaseOffsetType` 解读（追单没有边界时按 `ABSOLUTE`）。传 `0` 表示删除边界。**传入新值时，边界按本次 `updateChase` 请求时刻的盘口价格重新计算，而不是下单时的盘口**（见行为说明）。 |
| query            | STRING  | NO       | `"true"` 或 `"false"`（默认，不区分大小写）。`"true"` 为只读查询：返回追单的当前参数、已成交数量和边界价。不能与 `quantity`、`chaseOffset`、`maxChaseOffset` 同时传。 |

**校验规则:**

* 除 `query=true` 外，`quantity`、`chaseOffset`、`maxChaseOffset` 至少传一个。所有传入的值都与当前值相同时，改单被拒绝，`failureReason` 为 `nothing to update`。
* `maxChaseOffsetType` 不可修改，传入的 `maxChaseOffsetType` 参数会被忽略。
* `quantityUnit`：
  * 与追单下单时的单位相同，总是接受。
  * `QUOTE` 追单也可以传 `BASE`：按币数量和追单当前的币数量比较；追单仍是 `QUOTE` 单，其 USDT 金额按改单时的标记价格重算（新数量 × 标记价格）。
  * `BASE` 追单传 `QUOTE` 会被拒绝。
* `quantityUnit = QUOTE`：USDT 金额按当前标记价格换算成币数量，并**向下**取整到 LOT_SIZE 网格（`minQty + k × stepSize`），再校验 `minQty`（`QTY_LESS_THAN_MIN_QTY`）和 `maxQty`（`QTY_GREATER_THAN_MAX_QTY`）。取不到标记价格时拒绝，返回 `-4125 STRATEGY_ORDER_TRIGGER_FAILURE`。
* `quantityUnit = BASE`：`quantity` 必须已经在 LOT_SIZE 网格上，并在 `minQty` / `maxQty` 范围内。
* 新数量必须大于已成交数量，剩余数量（新数量 − 已成交）必须 ≥ `minQty`。数量增加时需通过交易对杠杆的持仓上限（OI cap）检查。
* `chaseOffset` 必须 ≥ 0 且为 `tickSize` 的倍数，否则返回 `INVALID_CHASE_OFFSET`。
* `maxChaseOffset`：`ABSOLUTE` 必须为 `tickSize` 的倍数；`PERCENTAGE` 小数位数 ≤ 2，卖单必须 < 100。追单没有边界时传 `0` 会被拒绝。格式错误返回 `INVALID_MAX_CHASE_OFFSET`。
* 数字参数超过 64 个字符会被拒绝。支持范围内的科学计数法。
* 只能撤单的账户可以改 `chaseOffset` / `maxChaseOffset`，不能改 `quantity`。处于只减仓模式的账户不能修改追单，需要撤单后下 `reduceOnly` 单。两种情况都返回 `INVALID_ACCOUNT_STATUS`。
* 追单必须处于进行中（`WORKING`），挂单已生效且不在撤单中。同一追单同时只能有一个改单（`another modify is in progress, please retry`）；策略服务正在重新挂单时改单会被拒绝（`amend in flight, please retry`）。盘口已越过追单当前边界时改单会被拒绝（`chase is already past its boundary`）。
* 改单后的追价价格按重新挂单的规则校验：必须在 `PRICE_FILTER` 和交易对价格限制范围内。

**响应说明:**

* 请求到达策略服务之前发现的参数错误，与其他接口一样返回 HTTP 错误和 `code` / `msg`。
* 其余情况 HTTP 状态码为 200，`updateStatus` 为 `SUCCESS` 或 `FAIL`。`FAIL` 时由 `failureCode` / `failureReason` 给出原因（例如 `-1130` 加原因文本、`-4124` 追单不存在或已结束、`-8005` / `-8011` 数量超出范围），只返回标识和状态字段。

| 名称               | 描述                                                                                         |
| ------------------ | -------------------------------------------------------------------------------------------- |
| strategyId         | 追单的策略 id。                                                                              |
| clientStrategyId   | 追单的 clientStrategyId。                                                                    |
| strategyType       | `CHASE`。                                                                                    |
| strategyStatus     | 追单状态，如 `NEW`、`WORKING`、`CANCELLED`、`EXPIRED`、`FINISHED`、`REJECTED`。               |
| updateStatus       | `SUCCESS` 或 `FAIL`。                                                                        |
| updateTime         | 更新时间（毫秒）。                                                                           |
| failureCode        | 成功时为 `0`。                                                                               |
| failureReason      | `FAIL` 时返回。                                                                              |
| quantity           | 总数量，单位为追单的 `quantityUnit`（`QUOTE`：USDT 金额）。                                  |
| executedQty        | 已成交数量，币数量。                                                                         |
| chaseOffset        | 当前 `chaseOffset`。                                                                         |
| maxChaseOffset     | 当前边界；追单没有边界时不返回。`PERCENTAGE` 的值为百分数（`"1.50"` 即 1.50%）。             |
| maxChaseOffsetType | `ABSOLUTE` 或 `PERCENTAGE`；追单没有边界时不返回。                                           |
| maxChasePrice      | 追价价格越过该价格时追单自动撤销；追单没有边界时不返回。                                     |
| currentPrice       | 追单挂单的当前价格。                                                                         |
| currentQty         | 追单挂单的总数量（币数量），含已成交部分。                                                   |

**行为说明:**

> **重要：`maxChaseOffset` 的边界按 `updateChase` 请求时刻的价格重新计算。** 把 `maxChaseOffset` 改成新值时，边界**不再**相对下单时的盘口计算，而是按策略服务处理本次 `updateChase` 请求时读到的盘口价格（买单取 bid1，卖单取 ask1）重新计算。买单：`maxChasePrice = 盘口价 − chaseOffset + delta`；卖单：`maxChasePrice = 盘口价 + chaseOffset − delta`（`ABSOLUTE` 时 `delta` = `maxChaseOffset`；`PERCENTAGE` 时 `delta` = `(盘口价 ∓ chaseOffset) × 百分比`）。同时改了 `quantity` / `chaseOffset` 时也一样：使用请求时刻的盘口价格计算，新边界在撮合确认改单后生效。

* 只改 `maxChaseOffset` 时立即生效，不会重新挂单：挂单价格不变，可能落在新边界之外。订单不会因此被撤，只有追价价格越过新边界时才自动撤销。
* 改 `quantity` 或 `chaseOffset` 会向撮合发送一次改单。这次改单的所有修改（包括边界）在撮合确认后一起生效；撮合拒绝则全部不生效，`updateStatus` 为 `FAIL`。
* 撮合约 2.5 秒内未确认时，`updateStatus` 为 `FAIL`，`failureReason` 为 `chase modify result unknown, please query the order`。修改仍可能生效，请用 `query=true` 确认。此后约 10 秒内，该追单的其他改单会被拒绝（`previous modify result unknown, please query the order and retry`），`query=true` 仍可使用。
* `QUOTE` 金额改动后换算出的币数量不变时，只更新追单的 USDT 金额，不向撮合发送改单。
* 由于边界按请求时刻的盘口重新计算，新边界在改单时刻不可能已被突破，改小 `maxChaseOffset` 不会立即撤单。如果市场已经朝追价方向移动，新的撤单触发点可能比原来更远：买单 `chaseOffset = 5`，下单时 bid1 = 100、`maxChaseOffset = 10` → bid1 > 110 时撤单；bid1 涨到 108 后把 `maxChaseOffset` 改成 5，锚点变为 108 → bid1 > 113 时撤单。
* 以下情况不重新锚定：不传 `maxChaseOffset`；传入与当前相同的值；传 `0` 删除边界；只改 `quantity` / `chaseOffset`。

## 批量下单 (TRADE)


> **响应:**

```javascript
[
	{
	 	"clientOrderId": "testOrder", // 用户自定义的订单号
	 	"cumQty": "0",
	 	"cumQuote": "0", // 成交金额
	 	"executedQty": "0", // 成交量
	 	"orderId": 22542179, // 系统订单号
	 	"avgPrice": "0.00000",	// 平均成交价
	 	"origQty": "10", // 原始委托数量
	 	"price": "0", // 委托价格
	 	"reduceOnly": false, // 仅减仓
	 	"side": "SELL", // 买卖方向
	 	"positionSide": "SHORT", // 持仓方向
	 	"status": "NEW", // 订单状态
	 	"stopPrice": "0", // 触发价，对`TRAILING_STOP_MARKET`无效
	 	"closePosition": false,   // 是否条件全平仓
	 	"symbol": "BTCUSDT", // 交易对
	 	"timeInForce": "GTC", // 有效方法
	 	"type": "TRAILING_STOP_MARKET", // 订单类型
	 	"origType": "TRAILING_STOP_MARKET",  // 触发前订单类型
	 	"activatePrice": "9020", // 跟踪止损激活价格, 仅`TRAILING_STOP_MARKET` 订单返回此字段
	  	"priceRate": "0.3",	// 跟踪止损回调比例, 仅`TRAILING_STOP_MARKET` 订单返回此字段
	 	"updateTime": 1566818724722, // 更新时间
	 	"workingType": "CONTRACT_PRICE", // 条件价格触发类型
	 	"priceProtect": false,           // 是否开启条件单触发保护
	 	"pegPriceType": "",              // BBO peg 模式，仅 peg 订单返回
	 	"stpMode": ""                    // 自成交防止（STP）模式，仅设置了该字段的订单返回
	},
	{
		"code": -2022, 
		"msg": "ReduceOnly Order is rejected."
	}
]
```

``
POST /fapi/v3/batchOrders ``

**权重:**
5

**参数:**


名称              |  类型   | 是否必需   | 描述
---------------- | ------- | -------- | ----
batchOrders |	list<JSON> | 	YES |	订单列表，最多支持5个订单

**其中``batchOrders``应以list of JSON格式填写订单参数**

名称              |  类型   | 是否必需   | 描述
---------------- | ------- | -------- | ----
symbol           | STRING  | YES      | 交易对
side             | ENUM    | YES      | 买卖方向 `SELL`, `BUY`
positionSide     | ENUM	    | NO       | 持仓方向，单向持仓模式下非必填，默认且仅可填`BOTH`;在双向持仓模式下必填,且仅可选择 `LONG` 或 `SHORT`   
type             | ENUM    | YES      | 订单类型 `LIMIT`, `MARKET`, `STOP`, `TAKE_PROFIT`, `STOP_MARKET`, `TAKE_PROFIT_MARKET`, `TRAILING_STOP_MARKET`
reduceOnly       | STRING  | NO       | `true`, `false`; 非双开模式下默认`false`；双开模式下不接受此参数。
quantity         | DECIMAL | YES      | 下单数量
price            | DECIMAL | NO       | 委托价格
newClientOrderId | STRING  | NO       | 用户自定义的订单号，不可以重复出现在挂单中。如空缺系统会自动赋值. 必须满足正则规则 `^[\.A-Z\:/a-z0-9_-]{1,36}$`
stopPrice        | DECIMAL | NO       | 触发价, 仅 `STOP`, `STOP_MARKET`, `TAKE_PROFIT`, `TAKE_PROFIT_MARKET` 需要此参数
activationPrice  | DECIMAL | NO       | 追踪止损激活价格，仅`TRAILING_STOP_MARKET` 需要此参数, 默认为下单当前市场价格(支持不同`workingType`)
callbackRate     | DECIMAL | NO       | 追踪止损回调比例，可取值范围[0.1, 4],其中 1代表1% ,仅`TRAILING_STOP_MARKET` 需要此参数
timeInForce      | ENUM    | NO       | [有效方法](#枚举定义)
workingType      | ENUM    | NO       | stopPrice 触发类型: `MARK_PRICE`(标记价格), `CONTRACT_PRICE`(合约最新价). 默认 `CONTRACT_PRICE`
priceProtect | STRING | NO | 条件单触发保护："TRUE","FALSE", 默认"FALSE". 仅 `STOP`, `STOP_MARKET`, `TAKE_PROFIT`, `TAKE_PROFIT_MARKET` 需要此参数
newOrderRespType | ENUM    | NO       | "ACK", "RESULT", 默认 "ACK"


* 具体订单条件规则，与普通下单一致
* 批量下单采取并发处理，不保证订单撮合顺序
* 批量下单的返回内容顺序，与订单列表顺序一致

## 批量修改订单 (TRADE)

> **响应:**

```javascript
[
	{
		"orderId": 20072994001, // 系统订单号
		"symbol": "BTCUSDT", // 交易对
		"status": "NEW", // 订单状态
		"clientOrderId": "myBuyOrder001", // 用户自定义的订单号
		"price": "65000.0", // 委托价格
		"avgPrice": "0.00000", // 平均成交价
		"origQty": "0.010", // 原始委托数量
		"executedQty": "0", // 成交量
		"cumQty": "0",
		"cumQuote": "0", // 成交金额
		"timeInForce": "GTC", // 有效方法
		"type": "LIMIT", // 订单类型
		"reduceOnly": false, // 仅减仓
		"closePosition": false, // 是否条件全平仓
		"side": "BUY", // 买卖方向
		"positionSide": "BOTH", // 持仓方向
		"stopPrice": "0", // 触发价，对`TRAILING_STOP_MARKET`无效
		"workingType": "CONTRACT_PRICE", // 条件价格触发类型
		"priceProtect": false, // 是否开启条件单触发保护
		"origType": "LIMIT", // 触发前订单类型
		"updateTime": 1700000001100, // 更新时间
		"pegPriceType": "", // BBO peg 模式，仅 peg 订单返回
		"stpMode": "" // 自成交防止（STP）模式，仅设置了该字段的订单返回
	},
	{
		"code": -2013,
		"msg": "Order does not exist."
	},
	{
		"orderId": 20072994099,
		"symbol": "ETHUSDT",
		"status": "NEW",
		"clientOrderId": "autoGenerated_xyz",
		"price": "3500.0",
		"avgPrice": "0.00000",
		"origQty": "0.200",
		"executedQty": "0",
		"cumQty": "0",
		"cumQuote": "0",
		"timeInForce": "GTC",
		"type": "LIMIT",
		"reduceOnly": false,
		"closePosition": false,
		"side": "SELL",
		"positionSide": "BOTH",
		"stopPrice": "0",
		"workingType": "CONTRACT_PRICE",
		"priceProtect": false,
		"origType": "LIMIT",
		"updateTime": 1700000001234,
		"pegPriceType": "",
		"stpMode": ""
	}
]
```

``
PUT /fapi/v3/batchOrders ``

**权重:**
5

**参数:**


名称              |  类型   | 是否必需   | 描述
---------------- | ------- | -------- | ----
batchOrders |	LIST | 	YES |	订单列表，最多支持5个订单（做市商白名单账户最多支持10个）

**其中``batchOrders``应以list of JSON格式填写订单参数**

名称              |  类型   | 是否必需   | 描述
---------------- | ------- | -------- | ----
symbol             | STRING  | YES      | 交易对
orderId            | STRING  | NO       | 系统订单号
origClientOrderId  | STRING  | NO       | 用户自定义的订单号
side               | ENUM    | NO       | 可选的订单方向；若传入，会与订单实际方向进行校验。
quantity           | STRING  | YES      | 下单数量
price              | STRING  | YES      | 委托价格

* orderId 与 origClientOrderId 每个订单至少发送一个，同时发送则以 orderId 为准
* quantity 与 price 每个订单均必须发送
* 每个订单的参数规则与「修改订单」一致——仅支持 `LIMIT` 类型订单，受 `PRICE_FILTER` / `PERCENT_FILTER` / `LOT_SIZE` 限制，且同一订单修改次数最多10000次
* 改单成功后，每个被修改订单的时间优先级重置，重新排至同价位队列末尾。注：该规则对仅调整数量、不调整价格的改单同样适用。
* 批量修改采取并发处理，不保证撮合顺序，但返回结果顺序始终与请求订单列表顺序一致
* 非原子操作——批量中的每个订单独立成功或失败，某个订单修改失败不会撤销该订单，也不影响批量中的其他订单
* 超出批量数量限制时返回：`"Illegal characters found in parameter 'batchOrders'; legal range is '1 to 5'."`（做市商白名单账户为 `'1 to 10'`）



## 期货现货互转 (TRANSFER)

> **响应:**

```javascript
{
    "tranId": 21841, //交易id
    "status": "SUCCESS" //状态
}
```

``
POST /fapi/v3/asset/wallet/transfer  (TRANSFER)
``

**权重:**
50

**参数:**


名称              |  类型   | 是否必需   | 描述
---------------- | ------- | -------- | ----
amount |	DECIMAL | 	YES |	数量
asset |	STRING | 	YES |	资产
clientTranId |	STRING | 	YES |	交易id 
kindType |	STRING | 	YES |	交易类型

* kindType 取值为FUTURE_SPOT(期货转现货),SPOT_FUTURE(现货转期货)


## 查询订单 (USER_DATA)


> **响应:**

```javascript
{
  	"avgPrice": "0.00000",				// 平均成交价
  	"clientOrderId": "abc",				// 用户自定义的订单号
  	"cumQuote": "0",					// 成交金额
  	"executedQty": "0",					// 成交量
  	"orderId": 1573346959,				// 系统订单号
  	"origQty": "0.40",					// 原始委托数量
  	"origType": "TRAILING_STOP_MARKET",	// 触发前订单类型
  	"price": "0",						// 委托价格
  	"reduceOnly": false,				// 是否仅减仓
  	"side": "BUY",						// 买卖方向
  	"positionSide": "SHORT", 			// 持仓方向
  	"status": "NEW",					// 订单状态
  	"stopPrice": "9300",					// 触发价，对`TRAILING_STOP_MARKET`无效
  	"closePosition": false,   // 是否条件全平仓
  	"symbol": "BTCUSDT",				// 交易对
  	"time": 1579276756075,				// 订单时间
  	"timeInForce": "GTC",				// 有效方法
  	"type": "TRAILING_STOP_MARKET",		// 订单类型
  	"activatePrice": "9020",			// 跟踪止损激活价格, 仅`TRAILING_STOP_MARKET` 订单返回此字段
  	"priceRate": "0.3",					// 跟踪止损回调比例, 仅`TRAILING_STOP_MARKET` 订单返回此字段
  	"updateTime": 1579276756075,		// 更新时间
  	"workingType": "CONTRACT_PRICE", // 条件价格触发类型
 	"priceProtect": false,           // 是否开启条件单触发保护
 	"pegPriceType": "",              // BBO peg 模式，仅 peg 订单返回
 	"stpMode": ""                    // 自成交防止（STP）模式，仅设置了该字段的订单返回
}
```

``
GET /fapi/v3/order``

查询订单状态

* 请注意，如果订单满足如下条件，不会被查询到：
	* 订单的最终状态为 `CANCELED` 或者 `EXPIRED`, **并且** 
	* 订单没有任何的成交记录, **并且**
	* 订单生成时间 + 7天 < 当前时间

**权重:**
1

**参数:**

名称        |  类型  | 是否必需 | 描述
----------------- | ------ | -------- | ----
symbol            | STRING | YES      | 交易对
orderId           | LONG   | NO       | 系统订单号
origClientOrderId | STRING | NO       | 用户自定义的订单号

注意:

* 至少需要发送 `orderId` 与 `origClientOrderId`中的一个


## 撤销订单 (TRADE)

> **响应:**

```javascript
{
 	"clientOrderId": "myOrder1", // 用户自定义的订单号
 	"cumQty": "0",
 	"cumQuote": "0", // 成交金额
 	"executedQty": "0", // 成交量
 	"orderId": 283194212, // 系统订单号
 	"origQty": "11", // 原始委托数量
 	"price": "0", // 委托价格
	"reduceOnly": false, // 仅减仓
	"side": "BUY", // 买卖方向
	"positionSide": "SHORT", // 持仓方向
 	"status": "CANCELED", // 订单状态
 	"stopPrice": "9300", // 触发价，对`TRAILING_STOP_MARKET`无效
 	"closePosition": false,   // 是否条件全平仓
 	"symbol": "BTCUSDT", // 交易对
 	"timeInForce": "GTC", // 有效方法
 	"origType": "TRAILING_STOP_MARKET",	// 触发前订单类型
 	"type": "TRAILING_STOP_MARKET", // 订单类型
 	"activatePrice": "9020", // 跟踪止损激活价格, 仅`TRAILING_STOP_MARKET` 订单返回此字段
  	"priceRate": "0.3",	// 跟踪止损回调比例, 仅`TRAILING_STOP_MARKET` 订单返回此字段
 	"updateTime": 1571110484038, // 更新时间
 	"workingType": "CONTRACT_PRICE", // 条件价格触发类型
 	"priceProtect": false,           // 是否开启条件单触发保护
 	"pegPriceType": "",              // BBO peg 模式，仅 peg 订单返回
 	"stpMode": ""                    // 自成交防止（STP）模式，仅设置了该字段的订单返回
}
```

``
DELETE /fapi/v3/order ``

**权重:**
1

**Parameters:**

名称               |  类型   | 是否必需  |        描述
----------------- | ------ | -------- | ------------------
symbol            | STRING | YES      | 交易对
orderId           | LONG   | NO       | 系统订单号
origClientOrderId | STRING | NO       | 用户自定义的订单号

`orderId` 与 `origClientOrderId` 必须至少发送一个


## 撤销订单(带保护) (TRADE)

> **响应:**

```javascript
{
 	"clientOrderId": "myOrder1", // 用户自定义的订单号
 	"cumQty": "0",
 	"cumQuote": "0", // 成交金额
 	"executedQty": "0", // 成交量
 	"orderId": 283194212, // 系统订单号
 	"origQty": "11", // 原始委托数量
 	"price": "0", // 委托价格
	"reduceOnly": false, // 仅减仓
	"side": "BUY", // 买卖方向
	"positionSide": "SHORT", // 持仓方向
 	"status": "CANCELED", // 订单状态
 	"stopPrice": "9300", // 触发价，对`TRAILING_STOP_MARKET`无效
 	"closePosition": false,   // 是否条件全平仓
 	"symbol": "BTCUSDT", // 交易对
 	"timeInForce": "GTC", // 有效方法
 	"origType": "TRAILING_STOP_MARKET",	// 触发前订单类型
 	"type": "TRAILING_STOP_MARKET", // 订单类型
 	"activatePrice": "9020", // 跟踪止损激活价格, 仅`TRAILING_STOP_MARKET` 订单返回此字段
  	"priceRate": "0.3",	// 跟踪止损回调比例, 仅`TRAILING_STOP_MARKET` 订单返回此字段
 	"updateTime": 1571110484038, // 更新时间
 	"workingType": "CONTRACT_PRICE", // 条件价格触发类型
 	"priceProtect": false,           // 是否开启条件单触发保护
 	"pegPriceType": "",              // BBO peg 模式，仅 peg 订单返回
 	"stpMode": ""                    // 自成交防止（STP）模式，仅设置了该字段的订单返回
}
```

``
DELETE /fapi/v3/guardedCancelOrder ``

撤销一个有效订单。是 `DELETE /fapi/v3/order` 的带保护版本，适用于链上下单/授权的订单：使用订单关联的链上 nonce 防止重复或乱序撤单。`signer`、`nonce`、`signature` 为必填参数，其余请求参数与响应内容与 `DELETE /fapi/v3/order` 完全一致。

**权重:**
1

**Parameters:**

名称               |  类型   | 是否必需  |        描述
----------------- | ------ | -------- | ------------------
symbol            | STRING | YES      | 交易对
orderId           | LONG   | NO       | 系统订单号
origClientOrderId | STRING | NO       | 用户自定义的订单号
signer            | STRING | YES      | API钱包地址
nonce             | LONG   | YES      | 下单该订单时使用的 `nonce`（即 `POST /fapi/v3/order` 请求中提交的 `nonce`），而非新的/当前时间戳
signature         | STRING | YES      | 使用 `signer` 钱包私钥签名的 EIP-712 签名

`orderId` 与 `origClientOrderId` 必须至少发送一个


## 撤销全部订单 (TRADE)

> **响应:**

```javascript
{
	"code": "200", 
	"msg": "The operation of cancel all open order is done."
}
```

``
DELETE /fapi/v3/allOpenOrders ``

**权重:**
1

**Parameters:**

   名称    |  类型  | 是否必需 |  描述
---------- | ------ | -------- | ------
symbol     | STRING | YES      | 交易对


## 批量撤销订单 (TRADE)

> **响应:**

```javascript
[
	{
	 	"clientOrderId": "myOrder1", // 用户自定义的订单号
	 	"cumQty": "0",
	 	"cumQuote": "0", // 成交金额
	 	"executedQty": "0", // 成交量
	 	"orderId": 283194212, // 系统订单号
	 	"origQty": "11", // 原始委托数量
	 	"price": "0", // 委托价格
		"reduceOnly": false, // 仅减仓
		"side": "BUY", // 买卖方向
		"positionSide": "SHORT", // 持仓方向
	 	"status": "CANCELED", // 订单状态
	 	"stopPrice": "9300", // 触发价，对`TRAILING_STOP_MARKET`无效
	 	"closePosition": false,   // 是否条件全平仓
	 	"symbol": "BTCUSDT", // 交易对
	 	"timeInForce": "GTC", // 有效方法
	 	"origType": "TRAILING_STOP_MARKET", // 触发前订单类型
 		"type": "TRAILING_STOP_MARKET", // 订单类型
	 	"activatePrice": "9020", // 跟踪止损激活价格, 仅`TRAILING_STOP_MARKET` 订单返回此字段
  		"priceRate": "0.3",	// 跟踪止损回调比例, 仅`TRAILING_STOP_MARKET` 订单返回此字段
	 	"updateTime": 1571110484038, // 更新时间
	 	"workingType": "CONTRACT_PRICE", // 条件价格触发类型
	 	"priceProtect": false,           // 是否开启条件单触发保护
	 	"pegPriceType": "",              // BBO peg 模式，仅 peg 订单返回
	 	"stpMode": ""                    // 自成交防止（STP）模式，仅设置了该字段的订单返回
	},
	{
		"code": -2011,
		"msg": "Unknown order sent."
	}
]
```

``
DELETE /fapi/v3/batchOrders ``

**权重:**
1

**Parameters:**

  名称          |      类型      | 是否必需 |       描述
--------------------- | -------------- | -------- | ----------------
symbol                | STRING         | YES      | 交易对
orderIdList           | LIST\<LONG\>   | NO       | 系统订单号, 最多支持10个订单 <br/> 比如`[1234567,2345678]`
origClientOrderIdList | LIST\<STRING\> | NO       | 用户自定义的订单号, 最多支持10个订单 <br/> 比如`["my_id_1","my_id_2"]` 需要encode双引号。逗号后面没有空格。

`orderIdList` 与 `origClientOrderIdList` 必须至少发送一个，不可同时发送


## 批量撤销订单(带保护) (TRADE)

> **响应:**

```javascript
[
	{
	 	"clientOrderId": "myOrder1", // 用户自定义的订单号
	 	"cumQty": "0",
	 	"cumQuote": "0", // 成交金额
	 	"executedQty": "0", // 成交量
	 	"orderId": 283194212, // 系统订单号
	 	"origQty": "11", // 原始委托数量
	 	"price": "0", // 委托价格
		"reduceOnly": false, // 仅减仓
		"side": "BUY", // 买卖方向
		"positionSide": "SHORT", // 持仓方向
	 	"status": "CANCELED", // 订单状态
	 	"stopPrice": "9300", // 触发价，对`TRAILING_STOP_MARKET`无效
	 	"closePosition": false,   // 是否条件全平仓
	 	"symbol": "BTCUSDT", // 交易对
	 	"timeInForce": "GTC", // 有效方法
	 	"origType": "TRAILING_STOP_MARKET", // 触发前订单类型
 		"type": "TRAILING_STOP_MARKET", // 订单类型
	 	"activatePrice": "9020", // 跟踪止损激活价格, 仅`TRAILING_STOP_MARKET` 订单返回此字段
  		"priceRate": "0.3",	// 跟踪止损回调比例, 仅`TRAILING_STOP_MARKET` 订单返回此字段
	 	"updateTime": 1571110484038, // 更新时间
	 	"workingType": "CONTRACT_PRICE", // 条件价格触发类型
	 	"priceProtect": false            // 是否开启条件单触发保护
	},
	{
		"code": -2011,
		"msg": "Unknown order sent."
	}
]
```

``
DELETE /fapi/v3/guardedBatchOrders ``

批量撤销有效订单。是 `DELETE /fapi/v3/batchOrders` 的带保护版本，适用于链上下单/授权的订单：使用每个订单关联的链上 nonce 防止重复或乱序撤单。`signer`、`nonce`、`signature` 为必填参数，其余请求参数与响应内容与 `DELETE /fapi/v3/batchOrders` 完全一致。

**权重:**
1

**Parameters:**

  名称          |      类型      | 是否必需 |       描述
--------------------- | -------------- | -------- | ----------------
symbol                | STRING         | YES      | 交易对
orderIdList           | LIST\<LONG\>   | NO       | 系统订单号, 最多支持10个订单 <br/> 比如`[1234567,2345678]`
origClientOrderIdList | LIST\<STRING\> | NO       | 用户自定义的订单号, 最多支持10个订单 <br/> 比如`["my_id_1","my_id_2"]` 需要encode双引号。逗号后面没有空格。
signer                | STRING         | YES      | API钱包地址
nonce                 | LONG           | YES      | 下单这些订单时使用的 `nonce`（即 `POST /fapi/v3/batchOrders` 请求中提交的 `nonce`），而非新的/当前时间戳
signature             | STRING         | YES      | 使用 `signer` 钱包私钥签名的 EIP-712 签名

`orderIdList` 与 `origClientOrderIdList` 必须至少发送一个，不可同时发送


## 倒计时撤销所有订单 (TRADE)

> **响应:**

```javascript
{
	"symbol": "BTCUSDT", 
	"countdownTime": "100000"
}
```


``
POST /fapi/v3/countdownCancelAll ``

**权重:**
10

**Parameters:**

  名称          |      类型      | 是否必需 |       描述
--------------------- | -------------- | -------- | ----------------
symbol | STRING | YES |
countdownTime | LONG | YES | 倒计时。 1000 表示 1 秒； 0 表示取消倒计时撤单功能。

* 该接口可以被用于确保在倒计时结束时撤销指定symbol上的所有挂单。 在使用这个功能时，接口应像心跳一样在倒计时内被反复调用，以便可以取消既有的倒计时并开始新的倒数计时设置。

* 用法示例：
	以30s的间隔重复此接口，每次倒计时countdownTime设置为120000(120s)。   
	如果在120秒内未再次调用此接口，则您指定symbol上的所有挂单都会被自动撤销。   
	如果在120秒内以将countdownTime设置为0，则倒数计时器将终止，自动撤单功能取消。
	
* 系统会**大约每10毫秒**检查一次所有倒计时情况，因此请注意，使用此功能时应考虑足够的冗余。    
我们不建议将倒记时设置得太精确或太小。





## 查询当前挂单 (USER_DATA)

> **响应:**

```javascript

{
  	"avgPrice": "0.00000",				// 平均成交价
  	"clientOrderId": "abc",				// 用户自定义的订单号
  	"cumQuote": "0",						// 成交金额
  	"executedQty": "0",					// 成交量
  	"orderId": 1917641,					// 系统订单号
  	"origQty": "0.40",					// 原始委托数量
  	"origType": "TRAILING_STOP_MARKET",	// 触发前订单类型
  	"price": "0",					// 委托价格
  	"reduceOnly": false,				// 是否仅减仓
  	"side": "BUY",						// 买卖方向
  	"status": "NEW",					// 订单状态
  	"positionSide": "SHORT", // 持仓方向
  	"stopPrice": "9300",					// 触发价，对`TRAILING_STOP_MARKET`无效
  	"closePosition": false,   // 是否条件全平仓
  	"symbol": "BTCUSDT",				// 交易对
  	"time": 1579276756075,				// 订单时间
  	"timeInForce": "GTC",				// 有效方法
  	"type": "TRAILING_STOP_MARKET",		// 订单类型
  	"activatePrice": "9020", // 跟踪止损激活价格, 仅`TRAILING_STOP_MARKET` 订单返回此字段
  	"priceRate": "0.3",	// 跟踪止损回调比例, 仅`TRAILING_STOP_MARKET` 订单返回此字段
  	"updateTime": 1579276756075,		// 更新时间
  	"workingType": "CONTRACT_PRICE", // 条件价格触发类型
 	"priceProtect": false            // 是否开启条件单触发保护
}
```

``
GET /fapi/v3/openOrder ``

请小心使用不带symbol参数的调用

**权重: 1**


**参数:**

   名称    |  类型  | 是否必需 |  描述
---------- | ------ | -------- | ------
symbol | STRING | YES | 交易对
orderId | LONG | NO | 系统订单号
origClientOrderId | STRING | NO | 用户自定义的订单号

* `orderId` 与 `origClientOrderId` 中的一个为必填参数
* 查询的订单如果已经成交或取消，将返回报错 "Order does not exist."


## 查看当前全部挂单 (USER_DATA)

> **响应:**

```javascript
[
  {
  	"avgPrice": "0.00000",				// 平均成交价
  	"clientOrderId": "abc",				// 用户自定义的订单号
  	"cumQuote": "0",						// 成交金额
  	"executedQty": "0",					// 成交量
  	"orderId": 1917641,					// 系统订单号
  	"origQty": "0.40",					// 原始委托数量
  	"origType": "TRAILING_STOP_MARKET",	// 触发前订单类型
  	"price": "0",					// 委托价格
  	"reduceOnly": false,				// 是否仅减仓
  	"side": "BUY",						// 买卖方向
  	"positionSide": "SHORT", // 持仓方向
  	"status": "NEW",					// 订单状态
  	"stopPrice": "9300",					// 触发价，对`TRAILING_STOP_MARKET`无效
  	"closePosition": false,   // 是否条件全平仓
  	"symbol": "BTCUSDT",				// 交易对
  	"time": 1579276756075,				// 订单时间
  	"timeInForce": "GTC",				// 有效方法
  	"type": "TRAILING_STOP_MARKET",		// 订单类型
  	"activatePrice": "9020", // 跟踪止损激活价格, 仅`TRAILING_STOP_MARKET` 订单返回此字段
  	"priceRate": "0.3",	// 跟踪止损回调比例, 仅`TRAILING_STOP_MARKET` 订单返回此字段
  	"updateTime": 1579276756075,		// 更新时间
  	"workingType": "CONTRACT_PRICE", // 条件价格触发类型
 	"priceProtect": false            // 是否开启条件单触发保护
  }
]
```

``
GET /fapi/v3/openOrders ``

请小心使用不带symbol参数的调用

**权重:**
- 带symbol ***1***
- 不带 ***40***

**参数:**

   名称    |  类型  | 是否必需 |  描述
---------- | ------ | -------- | ------
symbol     | STRING | NO      | 交易对

* 不带symbol参数，会返回所有交易对的挂单



## 查询所有订单(包括历史订单) (USER_DATA)


> **响应:**

```javascript
[
  {
   	"avgPrice": "0.00000",				// 平均成交价
  	"clientOrderId": "abc",				// 用户自定义的订单号
  	"cumQuote": "0",						// 成交金额
  	"executedQty": "0",					// 成交量
  	"orderId": 1917641,					// 系统订单号
  	"origQty": "0.40",					// 原始委托数量
  	"origType": "TRAILING_STOP_MARKET",	// 触发前订单类型
  	"price": "0",					// 委托价格
  	"reduceOnly": false,				// 是否仅减仓
  	"side": "BUY",						// 买卖方向
  	"positionSide": "SHORT", // 持仓方向
  	"status": "NEW",					// 订单状态
  	"stopPrice": "9300",					// 触发价，对`TRAILING_STOP_MARKET`无效
  	"closePosition": false,  			// 是否条件全平仓
  	"symbol": "BTCUSDT",				// 交易对
  	"time": 1579276756075,				// 订单时间
  	"timeInForce": "GTC",				// 有效方法
  	"type": "TRAILING_STOP_MARKET",		// 订单类型
  	"activatePrice": "9020", // 跟踪止损激活价格, 仅`TRAILING_STOP_MARKET` 订单返回此字段
  	"priceRate": "0.3",	// 跟踪止损回调比例, 仅`TRAILING_STOP_MARKET` 订单返回此字段
  	"updateTime": 1579276756075,		// 更新时间
  	"workingType": "CONTRACT_PRICE", // 条件价格触发类型
 	"priceProtect": false            // 是否开启条件单触发保护
  }
]
```

``
GET /fapi/v3/allOrders``

* 请注意，如果订单满足如下条件，不会被查询到：
	* 订单的最终状态为 `CANCELED` 或者 `EXPIRED`, **并且** 
	* 订单没有任何的成交记录, **并且**
	* 订单生成时间 + 7天 < 当前时间

**权重:**
5 

**Parameters:**

   名称    |  类型  | 是否必需 |                      描述
---------- | ------ | -------- | -----------------------------------------------
symbol     | STRING | NO       | 若省略，则返回所有交易对的订单
orderId    | LONG   | NO       | 只返回此orderID及之后的订单，缺省返回最近的订单
startTime  | LONG   | NO       | 起始时间
endTime    | LONG   | NO       | 结束时间
limit      | INT    | NO       | 返回的结果集数量 默认值:500 最大值:1000

* 查询时间范围最大不得超过7天
* 默认查询最近7天内的数据



## 账户余额v3 (USER_DATA)

> **响应:**

```javascript
[
 	{
 		"accountAlias": "SgsR",    // 账户唯一识别码
 		"asset": "USDT",		// 资产
 		"balance": "122607.35137903",	// 总余额
 		"crossWalletBalance": "23.72469206", // 全仓余额
  		"crossUnPnl": "0.00000000"  // 全仓持仓未实现盈亏
  		"availableBalance": "23.72469206",       // 下单可用余额
  		"maxWithdrawAmount": "23.72469206",     // 最大可转出余额
  		"marginAvailable": true,    // 是否可用作联合保证金
  		"updateTime": 1617939110373
	}
]
```

``
GET /fapi/v3/balance``

**Weight:**
5

**Parameters:**

名称 | 类型 | 是否必需 | 描述
------------ | ------------ | ------------ | ------------




## 账户信息v3 (USER_DATA)

> **响应:**

```javascript

{
	"feeTier": 0,  // 手续费等级
 	"canTrade": true,  // 是否可以交易
 	"canDeposit": true,  // 是否可以入金
 	"canWithdraw": true, // 是否可以出金
 	"updateTime": 0,
 	"totalInitialMargin": "0.00000000",  // 但前所需起始保证金总额(存在逐仓请忽略), 仅计算usdt资产
 	"totalMaintMargin": "0.00000000",  // 维持保证金总额, 仅计算usdt资产
 	"totalWalletBalance": "23.72469206",   // 账户总余额, 仅计算usdt资产
 	"totalUnrealizedProfit": "0.00000000",  // 持仓未实现盈亏总额, 仅计算usdt资产
 	"totalMarginBalance": "23.72469206",  // 保证金总余额, 仅计算usdt资产
 	"totalPositionInitialMargin": "0.00000000",  // 持仓所需起始保证金(基于最新标记价格), 仅计算usdt资产
 	"totalOpenOrderInitialMargin": "0.00000000",  // 当前挂单所需起始保证金(基于最新标记价格), 仅计算usdt资产
 	"totalCrossWalletBalance": "23.72469206",  // 全仓账户余额, 仅计算usdt资产
 	"totalCrossUnPnl": "0.00000000",	// 全仓持仓未实现盈亏总额, 仅计算usdt资产
 	"availableBalance": "23.72469206",       // 可用余额, 仅计算usdt资产
 	"maxWithdrawAmount": "23.72469206"     // 最大可转出余额, 仅计算usdt资产
 	"assets": [
 		{
 			"asset": "USDT",	 	//资产
 			"walletBalance": "23.72469206",  //余额
		   	"unrealizedProfit": "0.00000000",  // 未实现盈亏
		   	"marginBalance": "23.72469206",  // 保证金余额
		   	"maintMargin": "0.00000000",	// 维持保证金
		   	"initialMargin": "0.00000000",  // 当前所需起始保证金
		   	"positionInitialMargin": "0.00000000",  // 持仓所需起始保证金(基于最新标记价格)
		   	"openOrderInitialMargin": "0.00000000", // 当前挂单所需起始保证金(基于最新标记价格)
		   	"crossWalletBalance": "23.72469206",  //全仓账户余额
		   	"crossUnPnl": "0.00000000" // 全仓持仓未实现盈亏
		   	"availableBalance": "23.72469206",       // 可用余额
		   	"maxWithdrawAmount": "23.72469206",     // 最大可转出余额
		   	"marginAvailable": true,   // 是否可用作联合保证金
		   	"updateTime": 1625474304765  //更新时间
		},
		{
 			"asset": "BUSD",	 	//资产
 			"walletBalance": "103.12345678",  //余额
		   	"unrealizedProfit": "0.00000000",  // 未实现盈亏
		   	"marginBalance": "103.12345678",  // 保证金余额
		   	"maintMargin": "0.00000000",	// 维持保证金
		   	"initialMargin": "0.00000000",  // 当前所需起始保证金
		   	"positionInitialMargin": "0.00000000",  // 持仓所需起始保证金(基于最新标记价格)
		   	"openOrderInitialMargin": "0.00000000", // 当前挂单所需起始保证金(基于最新标记价格)
		   	"crossWalletBalance": "103.12345678",  //全仓账户余额
		   	"crossUnPnl": "0.00000000" // 全仓持仓未实现盈亏
		   	"availableBalance": "103.12345678",       // 可用余额
		   	"maxWithdrawAmount": "103.12345678",     // 最大可转出余额
		   	"marginAvailable": true,   // 否可用作联合保证金
		   	"updateTime": 0  // 更新时间
	       }
	],
 	"positions": [  // 头寸，将返回所有市场symbol。
 		//根据用户持仓模式展示持仓方向，即单向模式下只返回BOTH持仓情况，双向模式下只返回 LONG 和 SHORT 持仓情况
 		{
		 	"symbol": "BTCUSDT",  // 交易对
		   	"initialMargin": "0",	// 当前所需起始保证金(基于最新标记价格)
		   	"maintMargin": "0",	//维持保证金
		   	"unrealizedProfit": "0.00000000",  // 持仓未实现盈亏
		   	"positionInitialMargin": "0",  // 持仓所需起始保证金(基于最新标记价格)
		   	"openOrderInitialMargin": "0",  // 当前挂单所需起始保证金(基于最新标记价格)
		   	"leverage": "100",	// 杠杆倍率
		   	"isolated": true,  // 是否是逐仓模式
		   	"entryPrice": "0.00000",  // 持仓成本价
		   	"maxNotional": "250000",  // 当前杠杆下用户可用的最大名义价值
		   	"positionSide": "BOTH",  // 持仓方向
		   	"positionAmt": "0",		 // 持仓数量
		   	"notional": "0",			// 持仓名义价值
		   	"isolatedWallet": "0",		// 逐仓账户余额
		   	"updateTime": 0         // 更新时间 
		}
  	]
}
```


``
GET /fapi/v3/accountWithJoinMargin``

* 另有一个不含联合保证金的独立接口 `GET /fapi/v3/account`（响应结构和权重相同，joinMargin=false）；如需本节描述的联合保证金视图，请使用 `accountWithJoinMargin`。

**权重:**
5

**参数:**

名称 | 类型 | 是否必需 | 描述
------------ | ------------ | ------------ | ------------




## 调整开仓杠杆 (TRADE)

> **响应:**

```javascript
{
 	"leverage": 21,	// 杠杆倍数
 	"maxNotionalValue": "1000000", // 当前杠杆倍数下允许的最大名义价值
 	"symbol": "BTCUSDT"	// 交易对
}
```

``
POST /fapi/v3/leverage``

调整用户在指定symbol合约的开仓杠杆。

**权重:**
1

**参数:**

   名称    |  类型  | 是否必需 |            描述
---------- | ------ | -------- | ---------------------------
symbol     | STRING | YES      | 交易对
leverage   | INT    | YES      | 目标杠杆倍数：1 到 125 整数


## 变换逐全仓模式 (TRADE)

> **响应:**

```javascript
{
	"code": 200,
	"msg": "success"
}
```

``
POST /fapi/v3/marginType``

变换用户在指定symbol合约上的保证金模式：逐仓或全仓。

**权重:**
1

**参数:**

   名称    |  类型  | 是否必需 |       描述
---------- | ------ | -------- | -----------------
symbol     | STRING | YES      | 交易对
marginType | ENUM   | YES      | 保证金模式 ISOLATED(逐仓), CROSSED(全仓)


## 调整逐仓保证金 (TRADE)

> **响应:**

```javascript
{
	"amount": 100.0,
  	"code": 200,
  	"msg": "Successfully modify position margin.",
  	"type": 1
}
```

``
POST /fapi/v3/positionMargin``

针对逐仓模式下的仓位，调整其逐仓保证金资金。

**权重:**
1

**参数:**

   名称    |  类型   | 是否必需 |                 描述
---------- | ------- | -------- | ------------------------------------
symbol     | STRING  | YES      | 交易对
positionSide| ENUM   | NO		  | 持仓方向，单向持仓模式下非必填，默认且仅可填`BOTH`;在双向持仓模式下必填,且仅可选择 `LONG` 或 `SHORT` 
amount     | DECIMAL | YES      | 保证金资金
type       | INT     | YES      | 调整方向 1: 增加逐仓保证金，2: 减少逐仓保证金
clientTranId | STRING | NO      | 幂等键，最长64字符；同一账户/交易对在7天内使用相同 clientTranId 的请求会被视为重复请求并拒绝

* 只针对逐仓symbol 与 positionSide(如有)


## 逐仓保证金变动历史 (TRADE)

> **响应:**

```javascript
[
	{
		"amount": "23.36332311", // 数量
	  	"asset": "USDT", // 资产
	  	"symbol": "BTCUSDT", // 交易对
	  	"time": 1578047897183, // 时间
	  	"type": 1，	// 调整方向
	  	"positionSide": "BOTH",  // 持仓方向
	  	"deltaType": "TRADE",
	  	"clientTranId": ""
	},
	{
		"amount": "100",
	  	"asset": "USDT",
	  	"symbol": "BTCUSDT",
	  	"time": 1578047900425,
	  	"type": 1，
	  	"positionSide": "LONG",
	  	"deltaType": "USER_ADJUST",
	  	"clientTranId": ""
	}
]
```

``
GET /fapi/v3/positionMargin/history``



**权重:**
1

**参数:**

   名称    |  类型  | 是否必需 |                 描述
---------- | ------ | -------- | ------------------------------------
symbol     | STRING | YES      | 交易对
type       | INT    | NO       | 调整方向 1: 增加逐仓保证金，2: 减少逐仓保证金
startTime  | LONG   | NO       | 起始时间
endTime    | LONG   | NO       | 结束时间
limit      | INT    | NO       | 返回的结果集数量 默认值: 500




## 用户持仓风险v3 (USER_DATA)

> **响应:**

> 单向持仓模式下：

```javascript
[
  	{
  		"entryPrice": "0.00000", // 开仓均价
  		"marginType": "isolated", // 逐仓模式或全仓模式
  		"isAutoAddMargin": "false",
  		"isolatedMargin": "0.00000000",	// 逐仓保证金
  		"leverage": "10", // 当前杠杆倍数
  		"liquidationPrice": "0", // 参考强平价格
  		"markPrice": "6679.50671178",	// 当前标记价格
  		"maxNotionalValue": "20000000", // 当前杠杆倍数允许的名义价值上限
  		"positionAmt": "0.000", // 头寸数量，符号代表多空方向, 正数为多，负数为空
  		"symbol": "BTCUSDT", // 交易对
  		"unRealizedProfit": "0.00000000", // 持仓未实现盈亏
  		"positionSide": "BOTH", // 持仓方向
  		"notional": "0.00000000", // 持仓名义价值
  		"isolatedWallet": "0.00000000", // 逐仓账户余额
  		"updateTime": 1625474304765   // 更新时间
  	}
]
```

> 双向持仓模式下：

```javascript
[
  	{
  		"entryPrice": "6563.66500", // 开仓均价
  		"marginType": "isolated", // 逐仓模式或全仓模式
  		"isAutoAddMargin": "false",
  		"isolatedMargin": "15517.54150468", // 逐仓保证金
  		"leverage": "10", // 当前杠杆倍数
  		"liquidationPrice": "5930.78", // 参考强平价格
  		"markPrice": "6679.50671178",	// 当前标记价格
  		"maxNotionalValue": "20000000", // 当前杠杆倍数允许的名义价值上限
  		"positionAmt": "20.000", // 头寸数量，符号代表多空方向, 正数为多，负数为空
  		"symbol": "BTCUSDT", // 交易对
  		"unRealizedProfit": "2316.83423560" // 持仓未实现盈亏
  		"positionSide": "LONG", // 持仓方向
  		"notional": "133590.13423560",
  		"isolatedWallet": "15517.54150468",
  		"updateTime": 1625474304765  // 更新时间
  	},
  	{
  		"entryPrice": "0.00000", // 开仓均价
  		"marginType": "isolated", // 逐仓模式或全仓模式
  		"isAutoAddMargin": "false",
  		"isolatedMargin": "5413.95799991", // 逐仓保证金
  		"leverage": "10", // 当前杠杆倍数
  		"liquidationPrice": "7189.95", // 参考强平价格
  		"markPrice": "6679.50671178",	// 当前标记价格
  		"maxNotionalValue": "20000000", // 当前杠杆倍数允许的名义价值上限
  		"positionAmt": "-10.000", // 头寸数量，符号代表多空方向, 正数为多，负数为空
  		"symbol": "BTCUSDT", // 交易对
  		"unRealizedProfit": "-1156.46711780" // 持仓未实现盈亏
  		"positionSide": "SHORT", // 持仓方向
  		"notional": "-66795.0671178",
  		"isolatedWallet": "5413.95799991",
  		"updateTime": 1625474304765  //更新时间
  	}  	
]
```

``
GET /fapi/v3/positionRisk``

**权重:**
5

**参数:**

   名称    | 类型 | 是否必需 | 描述
---------- | ---- | -------- | ----
symbol     | STRING | NO     |


**注意**    
请与账户推送信息`ACCOUNT_UPDATE`配合使用，以满足您的及时性和准确性需求。




## 账户成交历史 (USER_DATA)


> **响应:**

```javascript
[
  {
  	"buyer": false,	// 是否是买方
  	"commission": "-0.07819010", // 手续费
  	"commissionAsset": "USDT", // 手续费计价单位
  	"id": 698759,	// 交易ID
  	"maker": false,	// 是否是挂单方
  	"orderId": 25851813, // 订单编号
  	"price": "7819.01",	// 成交价
  	"qty": "0.002",	// 成交量
  	"quoteQty": "15.63802",	// 成交额
  	"realizedPnl": "-0.91539999",	// 实现盈亏
  	"side": "SELL",	// 买卖方向
  	"positionSide": "SHORT",  // 持仓方向
  	"symbol": "BTCUSDT", // 交易对
  	"time": 1569514978020 // 时间
  }
]
```

``
GET /fapi/v3/userTrades ``

获取某交易对的成交历史

**权重:**
5

**参数:**

   名称    |  类型  | 是否必需 |                     描述
---------- | ------ | -------- | --------------------------------------------
symbol     | STRING | YES      | 交易对
orderId    | LONG   | NO       | 筛选属于该订单号的成交记录
startTime  | LONG   | NO       | 起始时间
endTime    | LONG   | NO       | 结束时间
fromId     | LONG   | NO       | 返回该fromId及之后的成交，缺省返回最近的成交
limit      | INT    | NO       | 返回的结果集数量 默认值:500 最大值:1000.

* 如果`startTime` 和 `endTime` 均未发送, 只会返回最近7天的数据。
* startTime 和 endTime 的最大间隔为7天
* `orderId` 是额外的可选筛选条件，发送时优先于其他查询方式


## 获取账户损益资金流水(USER_DATA)

> **响应:**

```javascript
[
	{
    	"symbol": "", // 交易对，仅针对涉及交易对的资金流
    	"incomeType": "TRANSFER",	// 资金流类型
    	"income": "-0.37500000", // 资金流数量，正数代表流入，负数代表流出
    	"asset": "USDT", // 资产内容
    	"info":"TRANSFER", // 备注信息，取决于流水类型
    	"time": 1570608000000, // 时间
    	"tranId":"9689322392",		// 划转ID
    	"tradeId":""					// 引起流水产生的原始交易ID
	},
	{
   		"symbol": "BTCUSDT",
    	"incomeType": "COMMISSION", 
    	"income": "-0.01000000",
    	"asset": "USDT",
    	"info":"COMMISSION",
    	"time": 1570636800000,
    	"tranId":"9689322392",		
    	"tradeId":"2059192"					
	}
]
```

``
GET /fapi/v3/income``

**权重:**
30

**参数:**

   名称    |  类型  | 是否必需 |                                              描述
---------- | ------ | -------- | -----------------------------------------------------------------------------------------------
symbol     | STRING | NO       | 交易对
incomeType | STRING | NO       | 收益类型 "TRANSFER"，"WITHDRAW","DEPOSIT","WELCOME_BONUS", "REALIZED_PNL"，"FUNDING_FEE", "COMMISSION", "INSURANCE_CLEAR", "MARKET_MERCHANT_RETURN_REWARD", "REFERRAL_KICKBACK", "COMMISSION_REBATE", "MARKET_MAKER_REBATE", "API_REBATE", "CONTEST_REWARD", "CROSS_COLLATERAL_TRANSFER", "INTERNAL_TRANSFER", and "AUTO_EXCHANGE"
startTime  | LONG   | NO       | 起始时间
endTime    | LONG   | NO       | 结束时间
limit      | INT    | NO       | 返回的结果集数量 默认值:100 最大值:1000

* 如果`startTime` 和 `endTime` 均未发送, 只会返回最近7天的数据。
* 如果`incomeType`没有发送，返回所有类型账户损益资金流水。
* "trandId" 在相同用户的同一种收益流水类型中是唯一的。


## 分页获取账户损益资金流水(USER_DATA)

> **响应:**

```javascript
{
	"total": 5823,		// 时间范围内符合筛选条件的总条数（所有页合计）
	"page": 2,			// 当前页码
	"limit": 1000,		// 每页条数
	"hasMore": true,	// page * limit < total 时为 true
	"rows": [
		{
			"symbol": "BTCUSDT",			// 交易对，仅针对涉及交易对的资金流
			"incomeType": "FUNDING_FEE",	// 资金流类型
			"income": "-0.01230000",		// 资金流数量，正数代表流入，负数代表流出
			"asset": "USDT",				// 资产内容
			"info": "",						// 备注信息，取决于流水类型
			"time": 1759996800000,			// 时间
			"tranId": 9689322392,			// 划转ID
			"tradeId": ""					// 引起流水产生的原始交易ID
		}
	]
}
```

``GET /fapi/v3/incomePage``

**权重:**
30

**参数:**

   名称    |  类型  | 是否必需 |                                              描述
---------- | ------ | -------- | -----------------------------------------------------------------------------------------------
symbol     | STRING | NO       | 交易对
incomeType | STRING | NO       | 收益类型 "TRANSFER"，"WITHDRAW","DEPOSIT","WELCOME_BONUS", "REALIZED_PNL"，"FUNDING_FEE", "COMMISSION", "INSURANCE_CLEAR", "MARKET_MERCHANT_RETURN_REWARD", "REFERRAL_KICKBACK", "COMMISSION_REBATE", "MARKET_MAKER_REBATE", "API_REBATE", "CONTEST_REWARD", "CROSS_COLLATERAL_TRANSFER", "INTERNAL_TRANSFER", and "AUTO_EXCHANGE"
startTime  | LONG   | NO       | 起始时间（毫秒，包含）
endTime    | LONG   | NO       | 结束时间（毫秒，包含），默认为当前时间
page       | INT    | NO       | 页码，从 1 开始，默认值:1
limit      | INT    | NO       | 每页条数 默认值:100 最大值:1000
nonce      | LONG   | YES      | 微秒级时间戳，用于防重放攻击
signer     | STRING | YES      | 与当前认证账户关联的 signer 地址
signature  | STRING | YES      | 对请求体的签名

* 结果按 `time` 升序排列。
* 如果`startTime` 和 `endTime` 均未发送, 只会返回最近7天的数据。如果只发送 `endTime`，返回从最早一条记录到 `endTime` 的数据。
* `startTime` 和 `endTime` 之间的时间跨度不受限制，数据量较大时请通过 `page` 和 `limit` 分页获取。
* `page` × `limit` 不能超过 100,000。需要获取更多数据时，请缩小时间范围后再分页。
* `page` × `limit` < `total` 时 `hasMore` 为 `true`，总页数为 `ceil(total / limit)`。请求超过最后一页时返回空的 `rows`，`total` 仍为实际总条数。
* 分页时请固定传入 `endTime`。不传 `endTime` 时默认取每次请求的当前时间，新产生的流水可能导致相邻页之间的数据错位。
* 如果`incomeType`没有发送，返回所有类型账户损益资金流水。不支持的 `incomeType` 返回 `-1130`；`TRANSFER` 和 `WELCOME_BONUS` 不能与 `symbol` 同时发送（`-1106`）。
* `startTime` / `endTime` 不是数字或为负数，或 `page` / `limit` 不合法时返回 `-1130`；`startTime` 晚于 `endTime` 时返回 `-1023`。
* `rows` 中每条记录的字段和格式与 [获取账户损益资金流水](#获取账户损益资金流水user_data) 相同。

## 杠杆分层标准 (USER_DATA)


> **响应:**

```javascript
[
    {
        "symbol": "ETHUSDT",
        "brackets": [
            {
                "bracket": 1,   // 层级
                "initialLeverage": 75,  // 该层允许的最高初始杠杆倍数
                "notionalCap": 10000,  // 该层对应的名义价值上限
                "notionalFloor": 0,  // 该层对应的名义价值下限 
                "maintMarginRatio": 0.0065, // 该层对应的维持保证金率
                "cum":0 // 速算数
            },
        ]
    }
]
```

> **或** (若发送symbol)

```javascript

{
    "symbol": "ETHUSDT",
    "brackets": [
        {
            "bracket": 1,
            "initialLeverage": 75,
            "notionalCap": 10000,
            "notionalFloor": 0,
            "maintMarginRatio": 0.0065,
            "cum":0
        },
    ]
}
```


``
GET /fapi/v3/leverageBrackets
``

*注意：`GET /fapi/v3/leverageBracket`（单数）已废弃，但仍可正常使用，功能相同；推荐使用当前维护的 `GET /fapi/v3/leverageBrackets`（复数）。*


**权重:** 1

**参数:**

 名称  |  类型  | 是否必需 |  描述
------ | ------ | -------- | ------
symbol	| STRING | NO



## 持仓ADL队列估算 (USER_DATA)


> **响应:**

```javascript
[
	{
		"symbol": "ETHUSDT", 
		"adlQuantile": 
			{
				// 对于全仓状态下的双向持仓模式的交易对，会返回 "LONG", "SHORT" 和 "HEDGE", 其中"HEDGE"的存在仅作为标记;如果多空均有持仓的情况下,"LONG"和"SHORT"应返回共同计算后相同的队列分数。
				"LONG": 3,  
				"SHORT": 3, 
				"HEDGE": 0   // HEDGE 仅作为指示出现，请忽略数值
			}
		},
 	{
 		"symbol": "BTCUSDT", 
 		"adlQuantile": 
 			{
 				// 对于单向持仓模式或者是逐仓状态下的双向持仓模式的交易对，会返回 "LONG", "SHORT" 和 "BOTH" 分别表示不同持仓方向上持仓的adl队列分数
 				"LONG": 1, 	// 双开模式下多头持仓的ADL队列估算分
 				"SHORT": 2, 	// 双开模式下空头持仓的ADL队列估算分
 				"BOTH": 0		// 单开模式下持仓的ADL队列估算分
 			}
 	}
 ]
```

``
GET /fapi/v3/adlQuantile
``


**权重:** 5

**参数:**

 名称  |  类型  | 是否必需 |  描述
------ | ------ | -------- | ------
symbol	| STRING | NO

* 每30秒更新数据

* 队列分数0，1，2，3，4，分数越高说明在ADL队列中的位置越靠前

* 对于单向持仓模式或者是逐仓状态下的双向持仓模式的交易对，会返回 "LONG", "SHORT" 和 "BOTH" 分别表示不同持仓方向上持仓的adl队列分数

* 对于全仓状态下的双向持仓模式的交易对，会返回 "LONG", "SHORT" 和 "HEDGE", 其中"HEDGE"的存在仅作为标记;其中如果多空均有持仓的情况下,"LONG"和"SHORT"返回共同计算后相同的队列分数。


## 用户强平单历史 (USER_DATA)


> **响应:**

```javascript
[
  {
  	"orderId": 6071832819, 
  	"symbol": "BTCUSDT", 
  	"status": "FILLED", 
  	"clientOrderId": "autoclose-1596107620040000020", 
  	"price": "10871.09", 
  	"avgPrice": "10913.21000", 
  	"origQty": "0.001", 
  	"executedQty": "0.001", 
  	"cumQuote": "10.91321", 
  	"timeInForce": "IOC", 
  	"type": "LIMIT", 
  	"reduceOnly": false, 
  	"closePosition": false, 
  	"side": "SELL", 
  	"positionSide": "BOTH", 
  	"stopPrice": "0", 
  	"workingType": "CONTRACT_PRICE", 
  	"origType": "LIMIT", 
  	"time": 1596107620044, 
  	"updateTime": 1596107620087
  }
  {
   	"orderId": 6072734303, 
   	"symbol": "BTCUSDT", 
   	"status": "FILLED", 
   	"clientOrderId": "adl_autoclose", 
   	"price": "11023.14", 
   	"avgPrice": "10979.82000", 
   	"origQty": "0.001", 
   	"executedQty": "0.001", 
   	"cumQuote": "10.97982", 
   	"timeInForce": "GTC", 
   	"type": "LIMIT", 
   	"reduceOnly": false, 
   	"closePosition": false, 
   	"side": "BUY", 
   	"positionSide": "SHORT", 
   	"stopPrice": "0", 
   	"workingType": "CONTRACT_PRICE", 
   	"origType": "LIMIT", 
   	"time": 1596110725059, 
   	"updateTime": 1596110725071
  }
]
```


``
GET /fapi/v3/forceOrders
``


**权重:** 带symbol 20, 不带symbol 50

**参数:**

  名称      |  类型  | 是否必需 |                   描述
------------- | ------ | -------- | ----------------------------------------
symbol        | STRING | NO       |
autoCloseType | ENUM   | NO       | "LIQUIDATION": 强平单, "ADL": ADL减仓单.
startTime     | LONG   | NO       |
endTime       | LONG   | NO       |
limit         | INT    | NO       | Default 50; max 100.

* 如果没有传 "autoCloseType", 强平单和ADL减仓单都会被返回
* 如果没有传"startTime", 只会返回"endTime"之前7天内的数据



## 用户手续费率 (USER_DATA)

> **响应:**

```javascript
{
	"symbol": "BTCUSDT",
  	"makerCommissionRate": "0.0002",  // 0.02%
  	"takerCommissionRate": "0.0004"   // 0.04%
}
```

``
GET /fapi/v3/commissionRate``

**权重:**
20


**参数:**

名称  |  类型  | 是否必需 |  描述
------------ | ------------ | ------------ | ------------
symbol | STRING | YES	


## 查询被邀请人信息 (USER_DATA)

> **响应（该地址是调用者邀请的用户）：**

```javascript
{
  "isInvitee": true,
  "walletAddress": "0x1234...abcd",
  "dateJoined": 1759499712000,   // 毫秒
  "feePaid": "4.82052705",
  "yourRewards": "0.48205229",
  "expiredStatus": false
}
```

> **响应（该地址不是调用者邀请的用户）：**

```javascript
{
  "isInvitee": false,
  "walletAddress": "0x1234...abcd"
}
```

``
GET /fapi/v3/referral/inviteeInfo``

查询某个钱包地址是否通过调用者的邀请加入；如果是，返回该用户累计支付的手续费，以及调用者从该用户处累计获得的返佣。邀请人身份取自签名鉴权的账户，没有单独的邀请人参数，因此只能查询自己邀请的用户。

**权重:**
1


**参数:**

名称  |  类型  | 是否必需 |  描述
------------ | ------------ | ------------ | ------------
address | STRING | YES | 要查询的钱包地址。支持 EVM 地址（`0x` 加 40 位十六进制）和 Solana 地址（base58，32~44 位）

**响应字段:**

名称  |  类型  |  描述
------------ | ------------ | ------------
isInvitee | BOOLEAN | 该地址是否通过调用者的邀请加入
walletAddress | STRING | 查询的地址，去掉前后空格，大小写按传入原样返回
dateJoined | LONG | 被邀请人加入时间，毫秒时间戳。仅 `isInvitee` 为 `true` 时返回
feePaid | STRING | 被邀请人累计支付的手续费。仅 `isInvitee` 为 `true` 时返回
yourRewards | STRING | 调用者从该被邀请人处累计获得的返佣。仅 `isInvitee` 为 `true` 时返回
expiredStatus | BOOLEAN | 邀请关系是否已过期。仅 `isInvitee` 为 `true` 时返回

* 地址比对不区分大小写：校验和格式（大小写混写）的地址和全小写地址，查询结果相同。
* `isInvitee` 为 `false` 时只返回 `isInvitee` 和 `walletAddress` 两个字段。地址被其他账户邀请、没有邀请人、从未注册，都属于这种情况。
* 邀请关系自建立起 365 天内有效。已过期的邀请关系仍返回 `isInvitee: true`，同时 `expiredStatus` 为 `true`。
* `feePaid`、`yourRewards` 是定时任务汇总的累计值，不是实时数据；以字符串返回，使用普通小数写法并去掉末尾的 0（如 `"4"`、`"123456789012.12345678"`）；被邀请人还没有交易时返回 `"0"`。

**错误:**

HTTP | 错误码 | 触发条件
------------ | ------------ | ------------
400 | -1102 | `address` 缺失、为空或全是空格：`Mandatory parameter 'address' was not sent, was empty/null, or malformed.`
400 | -1130 | `address` 不是合法的 EVM 或 Solana 地址：`Data sent for parameter 'address' is not valid.`


## 更新用户MMP (USER_DATA)

> **响应:**

```javascript
true
```

``
POST /fapi/v3/mmp``

**权重:**
1


**参数:**

名称  |  类型  | 是否必需 |  描述
------------ | ------------ | ------------ | ------------
symbol | STRING | YES	
windowTimeInMilliseconds | LONG | YES | 计算qtyLimit、valueLimit、deltaLimit的时间窗口(单位ms)	
frozenTimeInMilliseconds | LONG | YES | 在frozenTimeInMilliseconds的时间内，禁止下MMP的订单	
qtyLimit | LONG | FALSE	| 在windowTime内，累计成交的数量上限（不区分买卖），如在windowTime内到达了设置的qtyLimit，则触发frozenTimeInMilliseconds
valueLimit | LONG | FALSE | 在windowTime内，累计成交的名义价值上限，如在windowTime内到达了设置的valueLimit，则触发frozenTimeInMilliseconds	
deltaLimit | LONG | FALSE |在windowTime内，累计持仓变化上限（买卖对冲后），如在windowTime内到达了设置的deltaLimit，则触发frozenTimeInMilliseconds	



## 获取用户MMP (USER_DATA)

> **响应:**

```javascript
[
	{
		"symbol":"BTCUSDT",
		"windowTimeInMilliseconds":5000,
		"frozenTimeInMilliseconds":10000,
		"qtyLimit":10,
		"valueLimit":200000000,
		"deltaLimit":100000000
	}
]

```

``
GET /fapi/v3/mmp``

**权重:**
1


**参数:**

名称  |  类型  | 是否必需 |  描述
------------ | ------------ | ------------ | ------------
symbol | STRING | FALSE	



## 删除用户MMP (USER_DATA)

> **响应:**

```javascript
true
```

``
DELETE /fapi/v3/mmp``

**权重:**
1


**参数:**

名称  |  类型  | 是否必需 |  描述
------------ | ------------ | ------------ | ------------
symbol | STRING | YES	



## 重置用户MMP (USER_DATA)

> **响应:**

```javascript
true
```

``
POST /fapi/v3/mmpReset``

**权重:**
1


**参数:**

名称  |  类型  | 是否必需 |  描述
------------ | ------------ | ------------ | ------------
symbol | STRING | YES	

## 策略下单 (TRADE)

> **响应:**

```javascript
{
    "strategyId": 123456789,
    "clientStrategyId": "myStrategy1",
    "strategyType": "OTO",
    "strategyStatus": "WORKING",
    "updateTime": 1699900000000,
    "failureCode": 0,
    "failureReason": ""
}
```

`POST /fapi/v3/placeStrategyOrder`

> ⚠️ **BBO 腿的触发价校验通过响应体返回，而非 HTTP 状态码**：当入场腿使用 `pegPriceType` 时，止盈/止损腿的合理性校验（是否会立即触发）由策略服务执行，而非网关，因此被拒时返回 **HTTP 200** 且 `failureCode` 为 `-4142`，而不是 HTTP 400。客户端必须读取 `failureCode`，不能仅依据 HTTP 状态码判断。入场腿为 `MARKET` 的策略订单本就如此。

下策略订单。支持 OTO（一单触发另一单）、OCO（一单取消另一单）、OTOCO（一单触发并取消另外两单）三种策略类型。

**权重:** 50

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| clientStrategyId | STRING | NO | 客户端自定义策略 ID |
| strategyType | ENUM | YES | 策略类型：`OTO`、`OCO`、`OTOCO` |
| subOrderList | JSON Array | YES | 子订单列表。`OTO` 和 `OCO` 恰好需要 2 个子订单；`OTOCO` 恰好需要 3 个 |
| builder | STRING | NO | 构建者地址 |
| feeRate | DECIMAL | NO | 自定义费率 |

**`subOrderList` 中每个子订单的字段：**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| strategySubId | STRING | YES | 子订单序号，从 1 开始，必须与数组位置保持一致 |
| securityType | STRING | YES | 订单的资产类型：`USDT_FUTURES`、`COIN_FUTURES`、`OPTIONS` |
| symbol | STRING | YES | 交易对 |
| side | STRING | YES | `BUY` 或 `SELL` |
| positionSide | STRING | NO | `BOTH`、`LONG`、`SHORT`，单向持仓模式下默认 `BOTH` |
| type | STRING | YES | `LIMIT`、`MARKET`、`STOP`、`STOP_MARKET`、`TAKE_PROFIT`、`TAKE_PROFIT_MARKET`、`TRAILING_STOP_MARKET` |
| quantity | STRING | YES* | 委托数量。`closePosition=true` 时可不填 |
| price | STRING | YES* | `LIMIT`、`STOP`、`TAKE_PROFIT` 时必填。传入 `pegPriceType` 时须传 `"0"`——价格由撮合引擎解析，传其他值会被拒绝 |
| pegPriceType | ENUM | NO | 该腿的 BBO 定价策略：`COUNTERPARTY_1` / `_3` / `_5` / `_10` / `_20`，或 `QUEUE_1` / `_3` / `_5` / `_10` / `_20`。仅支持 `LIMIT`、`STOP`、`TAKE_PROFIT` 类型的腿，其他 `type` 传入将返回错误。需同时传 `price` 为 `"0"`——实际价格由撮合引擎依据订单簿计算：`LIMIT` 腿在下单时计算，`STOP` / `TAKE_PROFIT` 腿在触发时计算。不支持 `MID_PRICE`。默认不使用 peg |
| stopPrice | STRING | YES* | `STOP`、`STOP_MARKET`、`TAKE_PROFIT`、`TAKE_PROFIT_MARKET` 时必填 |
| timeInForce | STRING | YES* | `LIMIT` 时必填；止损类订单可选（默认 `GTC`）。不支持 `IOC` 和 `FOK`。详见[枚举定义：有效方式](#枚举定义) |
| workingType | STRING | NO | `CONTRACT_PRICE` 或 `MARK_PRICE`，默认 `CONTRACT_PRICE` |
| reduceOnly | STRING | NO | 是否仅减仓 |
| closePosition | STRING | NO | 是否全部平仓 |
| priceProtect | STRING | NO | 是否开启价格保护 |
| clientOrderId | STRING | NO | 客户端自定义订单 ID |
| activationPrice | STRING | NO | `TRAILING_STOP_MARKET` 专用激活价格 |
| callbackRate | STRING | NO | `TRAILING_STOP_MARKET` 回调比例 |
| firstDrivenId | STRING | NO | 第一触发条件的驱动子订单 `strategySubId` |
| firstDrivenOn | STRING | NO | 激活第一触发条件的事件类型：`NEW`、`PARTIALLY_FILLED_OR_FILLED`、`FILLED`、`CANCELED`、`REPLACED`、`STOPPED`、`REJECTED`、`EXPIRED` |
| firstTrigger | STRING | NO | 第一触发动作：`PLACE_ORDER`、`CANCEL_ORDER` |
| secondDrivenId | STRING | NO | 第二触发条件的驱动子订单 `strategySubId` |
| secondDrivenOn | STRING | NO | 激活第二触发条件的事件类型 |
| secondTrigger | STRING | NO | 第二触发动作 |

---

## 更新策略订单 (TRADE)

> **响应:**

```javascript
[
    {
        "strategyId": 123456789,
        "clientStrategyId": "myStrategy1",
        "strategyType": "OTO",
        "strategyStatus": "WORKING",
        "updatedSubOrder": 1,
        "updateStatus": "SUCCESS",
        "updateTime": 1699900000000,
        "failureCode": 0,
        "failureReason": ""
    }
]
```

`POST /fapi/v3/updateStrategyOrder`

修改已有策略订单中的一个或多个子订单。返回数组，每个子订单对应一条更新结果。

**权重:** 50

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| strategyId | LONG | YES | 要修改的策略订单 ID |
| strategyType | ENUM | YES | 策略类型：`OTO`、`OCO`、`OTOCO` |
| subOrderList | JSON Array | YES | 要修改的子订单列表。`OTO`/`OCO` 最多 2 个，`OTOCO` 最多 3 个 |

**`subOrderList` 中每个子订单的字段：**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| strategySubId | STRING | YES | 要修改的子订单序号 |
| securityType | STRING | YES | 资产类型 |
| symbol | STRING | YES | 交易对 |
| side | STRING | YES | `BUY` 或 `SELL` |
| positionSide | STRING | NO | `BOTH`、`LONG`、`SHORT` |
| type | STRING | YES | 订单类型 |
| quantity | STRING | NO | 新委托数量 |
| price | STRING | NO | 订单触发后用于下单的新价格（适用于 `LIMIT`、`STOP`、`TAKE_PROFIT`） |
| stopPrice | STRING | NO | 用于触发订单的新止损价格 |
| timeInForce | STRING | NO | 新的[有效方式](#枚举定义) |
| workingType | STRING | NO | 新的触发价格类型 |
| reduceOnly | STRING | NO | |
| closePosition | STRING | NO | |
| priceProtect | STRING | NO | |
| activationPrice | STRING | NO | 仅适用于 `TRAILING_STOP_MARKET` |
| callbackRate | STRING | NO | 仅适用于 `TRAILING_STOP_MARKET` |

---

## 查询策略当前挂单 (USER_DATA)

> **响应:**

```javascript
{
    "strategyId": 123456789,
    "clientStrategyId": "myStrategy1",
    "strategyType": "OTO",
    "strategyStatus": "WORKING",
    "bookTime": 1699900000000,
    "updateTime": 1699900001000,
    "subOrders": [
        {
            "strategyId": 123456789,
            "orderId": 987654321,
            "clientOrderId": "myOrder1",
            "status": "NEW",
            "strategySubId": 1,
            "firstDrivenId": 0,
            "firstDrivenOn": "",
            "firstTrigger": "",
            "secondDrivenId": 0,
            "secondDrivenOn": "",
            "secondTrigger": "",
            "securityType": "FUTURE",
            "symbol": "BTCUSDT",
            "side": "BUY",
            "positionSide": "LONG",
            "type": "LIMIT",
            "timeInForce": "GTC",
            "quantity": "0.001",
            "reduceOnly": false,
            "closePosition": false,
            "price": "50000",
            "avgPrice": "0",
            "priceProtect": false,
            "stopPrice": "0",
            "activatePrice": null,
            "callbackRate": null,
            "workingType": "CONTRACT_PRICE",
            "triggerTime": 0
        }
    ]
}
```

`GET /fapi/v3/strategyOpenOrder`

查询当前挂单中的策略订单。`strategyId` 与 `clientStrategyId` 必须且只能提供其中一个。

> **BBO 腿**：使用 `pegPriceType` 下单的腿返回 `"price": "0"`，并附带 `pegPriceType` 字段（如 `"QUEUE_1"`）；真实成交价由撮合引擎依据订单簿计算。展示时应显示 peg 标签而非该 0 值。非 peg 腿不会返回该字段。

**权重:** 5

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| strategyId | LONG | NO* | 策略订单 ID |
| clientStrategyId | STRING | NO* | 客户端自定义策略 ID |
| strategyType | STRING | YES | 策略类型：`OTO`、`OCO`、`OTOCO` |

*`strategyId` 与 `clientStrategyId` 二选一，不可同时传入。

---

## 查询策略历史订单 (USER_DATA)

> **响应:**

```javascript
{
    "strategyId": 123456789,
    "clientStrategyId": "myStrategy1",
    "strategyType": "OTO",
    "strategyStatus": "EXPIRED",
    "bookTime": 1699800000000,
    "updateTime": 1699800060000,
    "subOrders": [
        {
            "strategyId": 123456789,
            "orderId": 987654321,
            "clientOrderId": "myOrder1",
            "status": "FILLED",
            "strategySubId": 1,
            "firstDrivenId": 0,
            "firstDrivenOn": "",
            "firstTrigger": "",
            "secondDrivenId": 0,
            "secondDrivenOn": "",
            "secondTrigger": "",
            "securityType": "FUTURE",
            "symbol": "BTCUSDT",
            "side": "BUY",
            "positionSide": "LONG",
            "type": "LIMIT",
            "timeInForce": "GTC",
            "quantity": "0.001",
            "reduceOnly": false,
            "closePosition": false,
            "price": "50000",
            "avgPrice": "50000",
            "priceProtect": false,
            "stopPrice": "0",
            "activatePrice": null,
            "callbackRate": null,
            "workingType": "CONTRACT_PRICE",
            "triggerTime": 1699800030000
        }
    ]
}
```

`GET /fapi/v3/strategyHistoryOrder`

查询历史策略订单。`strategyId` 与 `clientStrategyId` 必须且只能提供其中一个。最大可查询范围为 90 天。

**权重:** 5

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| strategyId | LONG | NO* | 策略订单 ID |
| clientStrategyId | STRING | NO* | 客户端自定义策略 ID |
| strategyType | STRING | YES | 策略类型：`OTO`、`OCO`、`OTOCO` |
| startTime | LONG | NO | 起始时间（毫秒），最远可查 90 天前的数据 |
| endTime | LONG | NO | 结束时间（毫秒） |
| limit | INT | NO | 返回条数，默认 500，最大 1000 |

*`strategyId` 与 `clientStrategyId` 二选一，不可同时传入。

---

# 绑定子账户 (USER_DATA)

> **响应:**

```javascript
{
    "code": 200,
    "msg": "success"
}
```

`POST /fapi/v3/sub-accounts/bind`

**权重:** 5

**参数:**

名称               | 类型    | 是否必需 | 描述
------------------ | ------- | -------- | ---
childAddress       | STRING  | YES      | 子账户钱包地址
name               | STRING  | YES      | 子账户名称
nonce              | LONG    | YES      | 微秒级时间戳，用于防重放
user               | STRING  | YES      | 母账户钱包地址
childSignature     | STRING  | YES      | 子账户对消息体的签名（见下方签名说明）
signature          | STRING  | YES      | 母账户对消息体的签名，**必须使用母账户钱包私钥签名**（见下方签名说明）

---

### 签名说明

本接口需要**两次独立签名**，两次签名的消息体不同：

#### 第一步：子账户签名（childSignature）

子账户使用**自己的钱包私钥**对以下消息体签名：

```
childAddress={childAddress}&name={name}&nonce={nonce}&user={user}
```

#### 第二步：母账户签名（signature）

母账户使用**自己的钱包私钥**（非 API Key）对以下消息体签名，消息体在第一步基础上**追加了 `childSignature`**：

```
childAddress={childAddress}&name={name}&nonce={nonce}&user={user}&childSignature={childSignature}
```

> 两次签名消息体的关键区别：母账户的签名消息体**包含** `childSignature`，子账户的不包含。

#### 支持的签名算法

| 账户类型 | 签名算法 | 编码格式 |
|---------|---------|---------|
| EVM 地址 | EIP-712 Typed Data（chainId=1666，message.msg=消息体） | Hex |
| Solana 地址 | Ed25519 | Base58 |

> 母账户与子账户的地址类型必须一致（EVM 对 EVM，Solana 对 Solana）。

---

### 注意事项

* `signature` 必须使用**母账户钱包私钥**签名，不可使用signer私钥替代
* `childSignature` 与 `signature` 不可互换
* `user` 字段必须与已认证的母账户地址一致，不可伪造
* 只支持**白名单地址**创建，需要联系**项目方**配置


# 创建子账户 (TRADE)

> **响应:**

```javascript
{
    "code": 200,
    "msg": "success"
}
```

`POST /fapi/v3/createSubAccount`

**权重:** 5

**所需权限:** TRADE

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| subSourceAddr | STRING | YES | 子账户钱包地址 |
| subAccountName | STRING | YES | 子账户名称 |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| user | STRING | YES | 母账户钱包地址 |
| signer | STRING | YES | 与母账户关联的 signer 地址 |
| childSignature | STRING | YES | 子账户对消息体的签名（见下方签名说明） |
| signature | STRING | YES | 母账户对消息体的签名，**必须使用母账户钱包私钥签名**（见下方签名说明） |

---

### 签名说明

本接口需要**两次独立签名**，两次签名的消息体不同：

#### 第一步：子账户签名（childSignature）

子账户使用**自己的钱包私钥**对以下消息体签名：

```
subAccountName={subAccountName}&subSourceAddr={subSourceAddr}&nonce={nonce}&user={user}&signer={signer}
```

#### 第二步：母账户签名（signature）

母账户使用**自己的钱包私钥**（非 signer 私钥）对以下消息体签名，消息体在第一步基础上**追加了 `childSignature`**：

```
subAccountName={subAccountName}&subSourceAddr={subSourceAddr}&nonce={nonce}&user={user}&signer={signer}&childSignature={childSignature}
```

> 两次签名消息体的关键区别：母账户的签名消息体**包含** `childSignature`，子账户的不包含。

#### 支持的签名算法

| 账户类型 | 签名算法 | 编码格式 |
|---|---|---|
| EVM 地址 | EIP-712 Typed Data（chainId=1666，message.msg=消息体） | Hex |
| Solana 地址 | Ed25519 | Base58 |

> 母账户与子账户的地址类型必须一致（EVM 对 EVM，Solana 对 Solana）。

---

### 注意事项

* `signature` **必须使用母账户钱包私钥签名**，不可使用 signer 私钥替代。
* `childSignature` 与 `signature` 不可互换。
* `user` 字段必须与已认证的母账户地址一致，不可伪造。


# 查询子账户列表 (USER_DATA)

> **响应:**

```javascript
[
    {
        "accountId": 123456,
        "subAccountName": "trading-desk-1",
        "parentAccount": false
    },
    {
        "accountId": 100000,
        "subAccountName": "",
        "parentAccount": true
    }
]
```

`GET /fapi/v3/getSubAccountList`

**权重:** 5

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| user | STRING | YES | 母账户钱包地址 |
| signer | STRING | YES | 与母账户关联的 signer 地址 |
| signature | STRING | YES | 对消息体的签名（见下方签名说明） |

**响应字段:**

| 名称 | 类型 | 描述 |
|------|------|------|
| accountId | LONG | 账户 ID |
| subAccountName | STRING | 子账户名称 |
| parentAccount | BOOLEAN | 是否为母账户（`true` 表示母账户，`false` 表示子账户） |

---

### 签名说明

使用 **signer 私钥**（EIP-712）对以下消息体签名（无论母账户是 EVM 还是 Solana 地址，均使用 EIP-712）：

```
nonce={nonce}&user={user}&signer={signer}
```

#### 签名算法

| 算法 | 编码格式 |
|---|---|
| EIP-712 Typed Data（chainId=1666，message.msg=消息体） | Hex |

> 与其他子账户接口不同，`getSubAccountList` 始终使用 **signer 私钥**（EIP-712）签名，即使母账户为 Solana 地址也不例外。



# 更新子账户 (TRADE)

> **响应:**

```javascript
{
    "code": 200,
    "msg": "success"
}
```

`POST /fapi/v3/updateSubAccount`

**权重:** 5

**所需权限:** TRADE

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| subSourceAddr | STRING | YES | 待更新的子账户钱包地址 |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| user | STRING | YES | 母账户钱包地址 |
| signer | STRING | YES | 与母账户关联的 signer 地址 |
| subAccountName | STRING | NO | 新的子账户名称（`subAccountName` 与 `status` 至少需传其一） |
| status | STRING | NO | 子账户状态：`NORMAL`（正常）或 `FROZEN`（冻结） |
| signature | STRING | YES | 母账户对消息体的签名，**必须使用母账户钱包私钥签名**（见下方签名说明） |

---

### 签名说明

母账户使用**自己的钱包私钥**（非 signer 私钥）对以下消息体签名：

```
subSourceAddr={subSourceAddr}&nonce={nonce}&user={user}&signer={signer}[&subAccountName={subAccountName}][&status={status}]
```

> 可选字段（`subAccountName`、`status`）仅在请求中包含时才加入消息体。

#### 支持的签名算法

| 账户类型 | 签名算法 | 编码格式 |
|---|---|---|
| EVM 地址 | EIP-712 Typed Data（chainId=1666，message.msg=消息体） | Hex |
| Solana 地址 | Ed25519 | Base58 |

---

### 注意事项

* `signature` **必须使用母账户钱包私钥签名**，不可使用 signer 私钥替代。
* `subAccountName` 与 `status` 至少需传其一。
* `status` 取值：`NORMAL`（解冻 / 正常），`FROZEN`（冻结）。
* 已冻结的子账户无法发起划转。



# 子账户划转 (TRADE)

> **响应:**

```javascript
{
    "code": 200,
    "msg": "success"
}
```

`POST /fapi/v3/subAccountTransfer`

**权重:** 5

**所需权限:** TRADE

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| toAccountAddress | STRING | YES | 目标钱包地址 |
| asset | STRING | YES | 资产名称（如 `USDT`） |
| amount | STRING | YES | 划转金额 |
| kindType | ENUM | YES | 划转方向（见下表） |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| user | STRING | NO | 签名账户的钱包地址（通常为母账户地址；子账户向母账户划转时为子账户地址）。可选——`user` 与 `signer` 二选一传入即可 |
| signer | STRING | NO | `user` 对应的代理钱包地址，通过 `registerAndApproveAgent`/`approveAgent` 注册并授权。可选——`user` 与 `signer` 二选一传入即可 |
| fromAccountAddress | STRING | NO | 转出钱包地址。当转出账户与 `user` 不一致时必传（如子→子划转，或以第三方身份发起的母→子划转） |
| signature | STRING | YES | 对消息体的签名，使用实际传入账户的私钥签名：传 `user` 则使用 `user` 的私钥签名，传 `signer` 则使用该代理的私钥签名（见下方签名说明） |


**`参数取值` :**

| 转账  | user | signer | fromAccountAddress | toAccountAddress | signature |
|------|------|------|------|------|------
| 母账户转子账户 | *(可不传——母账户地址)* | *(可不传——母账户的代理)* | 母账户地址| 子账户地址 | 使用母账户（或其代理）私钥
| 子账户转母账户 | *(可不传——母账户地址)* | *(可不传——母账户的代理)* | 子账户地址| 母账户地址 | 使用母账户（或其代理）私钥
| 子账户转子账户 | *(可不传——母账户地址)* | *(可不传——母账户的代理)* | 子账户地址A| 子账户地址B | 使用母账户（或其代理）私钥
| 子账户转母账户 | *(可不传——子账户地址)* | *(可不传——子账户的代理)* | 子账户地址| 母账户地址 | 使用子账户（或其代理）私钥
| 子账户转子账户 | *(可不传——子账户A地址)* | *(可不传——子账户A的代理)* | 子账户地址A| 子账户地址B | 使用子账户（或其代理）私钥

> `user` 与 `signer` 均为可选参数，二选一传入即可（`signer` 必须是该 `user` 已授权的代理钱包地址）。签名必须使用实际传入账户的私钥：传 `user` 则用 `user` 的私钥签名，传 `signer` 则用该代理的私钥签名。

**`kindType` 取值:**

| 取值 | 说明 |
|------|------|
| `FUTURE_FUTURE` | 合约账户 → 合约账户 |
| `FUTURE_SPOT` | 合约账户 → 现货账户 |
| `SPOT_FUTURE` | 现货账户 → 合约账户 |
| `SPOT_SPOT` | 现货账户 → 现货账户 |

---

### 签名说明

使用实际传入账户的私钥对以下消息体签名：传 `user` 则使用 **`user` 账户的钱包私钥**签名；传 `signer` 则使用**该代理的钱包私钥**签名：

**不含 `fromAccountAddress`：**
```
toAccountAddress={toAccountAddress}&asset={asset}&amount={amount}&kindType={kindType}&nonce={nonce}&user={user}&signer={signer}
```

**含 `fromAccountAddress`：**
```
toAccountAddress={toAccountAddress}&asset={asset}&amount={amount}&kindType={kindType}&nonce={nonce}&user={user}&signer={signer}&fromAccountAddress={fromAccountAddress}
```

#### 支持的签名算法

| 账户类型 | 签名算法 | 编码格式 |
|---|---|---|
| EVM 地址 | EIP-712 Typed Data（chainId=1666，message.msg=消息体） | Hex |
| Solana 地址 | Ed25519 | Base58 |

---

### 划转场景说明

| 场景 | `user` | `fromAccountAddress` | 签名私钥 |
|------|--------|----------------------|---------|
| 母账户 → 子账户 | 母账户地址 | *(无需传入)* | 母账户钱包私钥 |
| 子账户 → 母账户 | 子账户地址 | *(无需传入)* | 子账户钱包私钥 |
| 子账户 A → 子账户 B | 母账户地址 | 子账户 A 地址 | 母账户钱包私钥 |
| 子账户 A → 子账户 B | 子账户地址 | *(无需传入)* | 子账户钱包私钥 |

---

### 注意事项

* `user` 与 `signer` 均为可选参数，二选一传入即可，只需其中一个字段即可识别签名账户。
* `signature` **必须使用实际传入账户的私钥签名**：传 `user` 则使用 `user` 的钱包私钥签名，传 `signer` 则使用该代理的钱包私钥签名。
* `signer` 必须是 `user` 已通过 `POST /fapi/v3/registerAndApproveAgent` 或 `approveAgent` 注册并获得 `canSpotTrade` 或 `canPerpTrade` 权限的代理钱包地址。
* 使用**子账户私钥**签名时，支持向**母账户**划转；也支持子→子划转,此时转账的来源地址为签名的**子账户**
* 向**已冻结的子账户**划转或从**已冻结的子账户**划出均会失败。
* 不支持向**非子账户关系内的外部地址**划转。



# 用户资产迁移 (WITHDRAW)

> **响应:**

```javascript
{
    "batchId": "a1B2c3D4e5F6g7H8i9J0k1"   // 批次 ID，用于查询迁移历史
}
```

`POST /fapi/v3/asset/migrateUser`

**权重:** 50

**所需权限:** WITHDRAW

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| user | STRING | YES | 来源账户钱包地址，即待迁移资产所在的账户 |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| signature | STRING | YES | 对请求体的签名，**必须使用 `user` 账户的钱包私钥签名**（EVM 地址使用 EIP-712，Solana 地址使用 Ed25519） |

**注意事项:**

* 来源账户必须**无持仓**，否则请求将被拒绝。
* 来源账户必须**无挂单**，否则请求将被拒绝。
* 所有可用余额大于 0 的资产将自动包含在迁移批次中；余额为 0 的资产将被跳过。
* 单次迁移批次最多处理 **300 种资产**。
* 资产将转移至**当前已认证用户的账户**（目标账户）。
* 若来源账户无可用资产，接口将返回空响应，不发起实际转账。
* 请记录返回的 `batchId`，以便通过 [用户资产迁移历史](#用户资产迁移历史-user_data) 接口查询迁移状态。

---

# 用户资产迁移历史 (USER_DATA)

> **响应:**

```javascript
{
    "batchId": "a1B2c3D4e5F6g7H8i9J0k1",
    "totalCount": 2,                    // 总条数
    "successCount": 1,                  // 成功条数（status=S）
    "processingCount": 0,               // 处理中条数（status=P）
    "failCount": 0,                     // 失败条数（status=F）
    "initCount": 1,                     // 待执行条数（status=I）
    "details": [
        {
            "id": 1001,
            "asset": "USDT",            // 币种
            "amount": "500.00000000",   // 金额
            "tranId": 9876543210,       // 划转ID（null 表示尚未处理）
            "status": "S",              // 执行状态：I=待处理, S=划转成功, F=划转失败
            "fromStatus": "S",          // 转出状态：S=成功, F=失败, P=处理中
            "fromErrorCode": null,      // 转出错误码
            "fromResponse": null,       // 转出响应信息
            "toStatus": "S",            // 转入状态：S=成功, F=失败, P=处理中
            "toErrorCode": null,        // 转入错误码
            "toResponse": null          // 转入响应信息
        },
        {
            "id": 1002,
            "asset": "BTC",
            "amount": "0.05000000",
            "tranId": null,             // null 表示尚未处理
            "status": "I",              // 执行状态：I=待处理, S=划转成功, F=划转失败
            "fromStatus": null,
            "fromErrorCode": null,
            "fromResponse": null,
            "toStatus": null,
            "toErrorCode": null,
            "toResponse": null
        }
    ]
}
```

`GET /fapi/v3/asset/migrateUser/history`

**权重:** 50

**所需权限:** USER_DATA

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| batchId | STRING | YES | 调用 [用户资产迁移](#用户资产迁移-withdraw) 接口时返回的批次 ID |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| user | STRING | YES | 当前认证用户的钱包地址 |
| signer | STRING | YES | 与 `user` 关联的 signer 地址 |
| signature | STRING | YES | 对请求体的签名 |

**注意事项:**

* `batchId` 为必传参数，每个 `batchId` 对应一次迁移批次。
* 查询结果仅限当前认证用户——只返回与该账户相关的迁移记录。




# 注册并授权 Agent (PUBLIC)

> **响应:**

```javascript
{
    "code": 200,
    "msg": "success"
}
```

`POST /fapi/v3/registerAndApproveAgent`

注册新的 API Agent 账户并一次性授予其交易/提现权限。Agent 授权后，可使用 API Key 在指定权限范围内代表用户进行操作。

**权重:** 50

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| user | STRING | YES | 用户钱包地址 |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| agentName | STRING | YES | Agent 的显示名称 |
| agentAddress | STRING | YES | Agent 的钱包地址 |
| expired | LONG | YES | Agent 到期时间戳（毫秒） |
| signatureChainId | LONG | YES | 生成签名时所使用的链 ID（EVM 地址填 `56`，Solana 地址填 `101`） |
| signature | STRING | YES | 对消息体的签名，必须使用用户钱包私钥签名（见下方签名说明） |
| canSpotTrade | BOOLEAN | YES | 是否允许 Agent 下现货订单 |
| canPerpTrade | BOOLEAN | YES | 是否允许 Agent 下永续合约订单 |
| canWithdraw | BOOLEAN | YES | 是否允许 Agent 发起提现 |
| ipWhitelist | STRING | NO | 允许访问的 IP 地址或 CIDR 段列表，以**空格**分隔（如 `192.168.1.1 10.0.0.0/24`）。**当 `canWithdraw` 为 `true` 时必填，不可为空。** |
| agentCode | STRING | NO | Agent 注册邀请码 |

---

### 签名说明

使用**用户钱包私钥**对以下消息体签名：

```
msg: user={user}&nonce={nonce}&agentName={agentName}&agentAddress={agentAddress}&expired={expired}&signatureChainId={signatureChainId}&canSpotTrade={canSpotTrade}&canPerpTrade={canPerpTrade}&canWithdraw={canWithdraw}&ipWhitelist={ipWhitelist}
```

> **EVM 地址专用：** 将上述 `msg` 字符串作为 EIP-712 结构化数据中 `message.msg` 的值进行签名，结构如下：

> **⚠️ 注意：** `domain.chainId` 必须使用请求参数 `signatureChainId` 的值（EVM 地址填 `56`，Solana 地址填 `101`），而非固定值 `1666`。

```
typed_data = {
  "types": {
    "EIP712Domain": [
      {"name": "name", "type": "string"},
      {"name": "version", "type": "string"},
      {"name": "chainId", "type": "uint256"},
      {"name": "verifyingContract", "type": "address"}
    ],
    "Message": [
      { "name": "msg", "type": "string" }
    ]
  },
  "primaryType": "Message",
  "domain": {
    "name": "AsterSignTransaction",
    "version": "1",
    "chainId": signatureChainId,
    "verifyingContract": "0x0000000000000000000000000000000000000000"
  },
  "message": {
    "msg": "$msg"
  }
}
```

#### 支持的签名算法

| 账户类型 | 签名算法 | 编码格式 |
|---|---|---|
| EVM 地址 | EIP-712 Typed Data（chainId=signatureChainId，message.msg=消息体） | Hex |
| Solana 地址 | Ed25519 | Base58 |

---

### 注意事项

* `nonce` 必须为微秒精度时间戳，与服务器时间差不得超过 **10 秒**，且同一 nonce 不可重复使用。
* `expired` 为 Agent 的有效期截止时间，单位为**毫秒**，超时后 Agent 将自动失效。
* `ipWhitelist` 以**空格**作为分隔符，支持 CIDR 格式（如 `192.168.1.1 10.0.0.0/24`）。**当 `canWithdraw` 为 `true` 时，`ipWhitelist` 必填且不可为空。**
* 本接口**无需鉴权**——无需传入 API Key 或 HMAC 请求头，所有授权均通过链上 `signature` 验证。
* 本接口将 Agent 注册与权限授予合并为单次调用，等同于独立注册接口与 `approveAgent` 接口的组合操作。


# 查询直发公告列表 (USER_DATA)

> **响应:**

```javascript
{
  "total": 2,
  "rows": [
    {
      "id": 1001,
      "contents": [
        {
          "language": "en",
          "title": "Platform Maintenance Notice",
          "subtitle": "Scheduled downtime",
          "content": "The platform will undergo scheduled maintenance on 2026-06-20 from 02:00 to 04:00 UTC."
        },
        {
          "language": "zh",
          "title": "平台维护公告",
          "subtitle": "定期停机",
          "content": "平台将于2026年6月20日UTC时间02:00至04:00进行定期维护。"
        }
      ],
      "category": "MAINTENANCE",
      "publishTime": 1750000000000,
      "jumpLink": "https://www.asterdex.com/zh-CN/announcement/1001"
    }
  ]
}
```

`GET /fapi/v3/announcement/direct`

查询当前已认证用户的直发公告列表，支持分页。

**权重:** 1

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| page | INT | NO | 页码，从 `1` 开始，默认值: `1` |
| size | INT | NO | 每页返回数量，默认值: `20` |

**响应字段:**

| 字段 | 类型 | 描述 |
|------|------|------|
| total | LONG | 公告总数 |
| rows | ARRAY | 公告对象列表 |
| rows[].id | LONG | 公告 ID |
| rows[].contents | ARRAY | 多语言内容列表 |
| rows[].contents[].language | STRING | 语言代码（如 `en`、`zh`） |
| rows[].contents[].title | STRING | 公告标题 |
| rows[].contents[].subtitle | STRING | 公告副标题 |
| rows[].contents[].content | STRING | 公告正文 |
| rows[].category | STRING | 公告分类 |
| rows[].publishTime | LONG | 发布时间戳（毫秒） |
| rows[].jumpLink | STRING | 公告详情页链接 |

---

# 按ID查询直发公告 (USER_DATA)

> **响应:**

```javascript
{
  "id": 1001,
  "contents": [
    {
      "language": "en",
      "title": "Platform Maintenance Notice",
      "subtitle": "Scheduled downtime",
      "content": "The platform will undergo scheduled maintenance on 2026-06-20 from 02:00 to 04:00 UTC."
    },
    {
      "language": "zh",
      "title": "平台维护公告",
      "subtitle": "定期停机",
      "content": "平台将于2026年6月20日UTC时间02:00至04:00进行定期维护。"
    }
  ],
  "category": "MAINTENANCE",
  "publishTime": 1750000000000,
  "jumpLink": "https://www.asterdex.com/zh-CN/announcement/1001"
}
```

`GET /fapi/v3/announcement/directById`

根据公告 ID 查询当前已认证用户的单条直发公告。

**权重:** 1

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| id | LONG | YES | 公告 ID |

**响应字段:**

| 字段 | 类型 | 描述 |
|------|------|------|
| id | LONG | 公告 ID |
| contents | ARRAY | 多语言内容列表 |
| contents[].language | STRING | 语言代码（如 `en`、`zh`） |
| contents[].title | STRING | 公告标题 |
| contents[].subtitle | STRING | 公告副标题 |
| contents[].content | STRING | 公告正文 |
| category | STRING | 公告分类 |
| publishTime | LONG | 发布时间戳（毫秒） |
| jumpLink | STRING | 公告详情页链接 |

---

# 查询Builder用户账户信息 (USER_DATA)

> **响应:**

```javascript
{
  "total": 2,
  "currentPage": 1,
  "totalPages": 1,
  "pageSize": 50,
  "hasMore": false,
  "rows": [
    {
      "address": "0x1234...abcd",
      "feeTier": 0,
      "canTrade": true,
      "canDeposit": true,
      "canWithdraw": true,
      "updateTime": 1751500000000,
      "accountType": 0,
      "dualSidePosition": false,
      "jointMargin": false,
      "feeBurn": false,
      "feeBurnAssetId": 0,
      "symbolConfig": [
        {
          "symbol": "BTCUSDT",
          "leverage": 20,
          "notionalLimitCoef": "10"
        }
      ]
    }
  ]
}
```

`GET /fapi/v3/builder/userAccounts`

分页查询在当前调用者的Builder代码下交易的用户账户信息。以已认证账户本身作为Builder身份，无需单独传入`builder`地址参数。

**权重:** 5

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| userAddresses | STRING | NO | 逗号分隔的用户钱包地址列表，最多50个 |
| symbol | STRING | NO | 传入时，`symbolConfig` 中仅返回该交易对的配置 |
| page | INT | NO | 页码，从 `1` 开始。默认: `1` |
| limit | INT | NO | 每页返回数量。默认 `50`；最大 `1000` |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| signer | STRING | YES | 与当前认证账户关联的 signer 地址 |
| signature | STRING | YES | 对请求体的签名 |

* 如果传入 `userAddresses`，仅返回这些地址的信息；每个地址必须已将调用者地址授权为其Builder，否则该地址不会出现在 `rows` 中，而是记录在 `errors` 里。
* 如果不传 `userAddresses`，则分页返回当前绑定到该Builder的全部用户，按绑定时间先后排序。
* `userAddresses` 每次请求最多支持50个地址，超出则请求被拒绝。
* 调用者自身账户必须已生成链上地址（即已完成过至少一次充值），否则请求会被拒绝。

**响应字段:**

| 字段 | 类型 | 描述 |
|------|------|------|
| total | LONG | 符合条件的用户总数 |
| currentPage | INT | 当前页码 |
| totalPages | INT | 总页数 |
| pageSize | INT | 每页数量 |
| hasMore | BOOLEAN | 是否还有下一页 |
| rows | ARRAY | 账户记录列表 |
| rows[].address | STRING | 用户钱包地址 |
| rows[].feeTier | INT | 账户手续费等级 |
| rows[].canTrade | BOOLEAN | 是否可交易 |
| rows[].canDeposit | BOOLEAN | 是否可充值 |
| rows[].canWithdraw | BOOLEAN | 是否可提现 |
| rows[].updateTime | LONG | 最后更新时间（毫秒） |
| rows[].accountType | INT | 账户类型 |
| rows[].dualSidePosition | BOOLEAN | 是否为双向持仓模式 |
| rows[].jointMargin | BOOLEAN | 是否开启联合保证金模式 |
| rows[].feeBurn | BOOLEAN | 是否开启手续费销毁 |
| rows[].feeBurnAssetId | INT | 手续费销毁资产ID |
| rows[].symbolConfig | ARRAY | 各交易对配置 |
| rows[].symbolConfig[].symbol | STRING | 交易对 |
| rows[].symbolConfig[].leverage | INT | 当前初始杠杆 |
| rows[].symbolConfig[].notionalLimitCoef | STRING | 名义价值限制系数 |
| errors | ARRAY | 仅当部分请求地址无法返回时才出现 |
| errors[].address | STRING | 未出现在 `rows` 中的地址 |
| errors[].errorMsg | STRING | 该地址被排除的原因：`This function can only be used after deposit`（该地址尚未生成账户/未充值）、`User privacy mode is enabled, this operation is not allowed.`（已开启隐私模式）、`Failed to check privacy switch status for this address.`（隐私状态校验失败）或 `This user address is not bound to this builder.`（仅在显式传入 `userAddresses` 时可能出现，表示该地址未绑定该Builder） |

---

# 查询Builder用户当前挂单 (USER_DATA)

> **响应:**

```javascript
{
  "total": 1,
  "currentPage": 1,
  "totalPages": 1,
  "pageSize": 50,
  "hasMore": false,
  "rows": [
    {
      "address": "0x1234...abcd",
      "symbol": "BTCUSDT",
      "orderId": 1917641,
      "clientOrderId": "abc",
      "price": "0",
      "origQty": "0.40",
      "executedQty": "0",
      "avgPrice": "0.00000",
      "stopPrice": "9300",
      "status": "NEW",
      "side": "BUY",
      "positionSide": "SHORT",
      "type": "TRAILING_STOP_MARKET",
      "timeInForce": "GTC",
      "time": 1579276756075,
      "workingType": "CONTRACT_PRICE"
    }
  ]
}
```

`GET /fapi/v3/builder/userOpenOrders`

分页查询在当前调用者的Builder代码下交易的用户当前挂单。以已认证账户本身作为Builder身份，无需单独传入`builder`地址参数。

**权重:** 5

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| userAddresses | STRING | NO | 逗号分隔的用户钱包地址列表，最多50个 |
| symbol | STRING | NO | 传入时，仅返回该交易对的挂单 |
| page | INT | NO | 页码，从 `1` 开始。默认: `1` |
| limit | INT | NO | 每页返回数量。默认 `50`；最大 `1000` |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| signer | STRING | YES | 与当前认证账户关联的 signer 地址 |
| signature | STRING | YES | 对请求体的签名 |

* 如果传入 `userAddresses`，仅返回这些地址的挂单；每个地址必须已将调用者地址授权为其Builder，否则该地址不会出现在 `rows` 中，而是记录在 `errors` 里。
* 如果不传 `userAddresses`，则分页返回当前绑定到该Builder的全部用户的挂单，用户按绑定时间先后排序。`page`/`limit` 是对绑定用户分页，而非对具体挂单分页——每个返回的用户可能贡献零条或多条记录。
* `userAddresses` 每次请求最多支持50个地址，超出则请求被拒绝。
* 调用者自身账户必须已生成链上地址（即已完成过至少一次充值），否则请求会被拒绝。

**响应字段:**

| 字段 | 类型 | 描述 |
|------|------|------|
| total | LONG | 本次查询涉及的用户总数 |
| currentPage | INT | 当前页码 |
| totalPages | INT | 总页数 |
| pageSize | INT | 每页数量 |
| hasMore | BOOLEAN | 是否还有下一页 |
| rows | ARRAY | 所有返回用户的挂单列表 |
| rows[].address | STRING | 挂单所属用户的钱包地址 |
| rows[].symbol | STRING | 交易对 |
| rows[].orderId | LONG | 订单ID |
| rows[].clientOrderId | STRING | 客户端订单ID |
| rows[].price | STRING | 委托价格 |
| rows[].origQty | STRING | 原始委托数量 |
| rows[].executedQty | STRING | 已成交数量 |
| rows[].avgPrice | STRING | 平均成交价格 |
| rows[].stopPrice | STRING | 触发价格 |
| rows[].status | STRING | 订单状态 |
| rows[].side | STRING | 买卖方向 |
| rows[].positionSide | STRING | 持仓方向：`BOTH`、`LONG`、`SHORT` |
| rows[].type | STRING | 订单类型 |
| rows[].timeInForce | STRING | [有效方式](#枚举定义) |
| rows[].time | LONG | 下单时间（毫秒） |
| rows[].workingType | STRING | 触发价格类型 |
| errors | ARRAY | 仅当部分请求地址无法返回时才出现 |
| errors[].address | STRING | 未出现在 `rows` 中的地址 |
| errors[].errorMsg | STRING | 该地址被排除的原因：`This function can only be used after deposit`（该地址尚未生成账户/未充值）、`User privacy mode is enabled, this operation is not allowed.`（已开启隐私模式）、`Failed to check privacy switch status for this address.`（隐私状态校验失败）或 `This user address is not bound to this builder.`（仅在显式传入 `userAddresses` 时可能出现，表示该地址未绑定该Builder） |

---

# 查询Builder用户余额 (USER_DATA)

> **响应:**

```javascript
{
  "total": 1,
  "currentPage": 1,
  "totalPages": 1,
  "pageSize": 50,
  "hasMore": false,
  "rows": [
    {
      "address": "0x1234...abcd",
      "asset": "USDT",
      "walletBalance": "23.72469206",
      "price": "1",
      "balanceInUsd": "23.72469206"
    }
  ]
}
```

`GET /fapi/v3/builder/userBalances`

分页查询在当前调用者的Builder代码下交易的用户钱包余额。以已认证账户本身作为Builder身份，无需单独传入`builder`地址参数。

**权重:** 5

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| userAddresses | STRING | NO | 逗号分隔的用户钱包地址列表，最多50个 |
| page | INT | NO | 页码，从 `1` 开始。默认: `1` |
| limit | INT | NO | 每页返回数量。默认 `50`；最大 `1000` |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| signer | STRING | YES | 与当前认证账户关联的 signer 地址 |
| signature | STRING | YES | 对请求体的签名 |

* 如果传入 `userAddresses`，仅返回这些地址的余额；每个地址必须已将调用者地址授权为其Builder，否则该地址不会出现在 `rows` 中，而是记录在 `errors` 里。
* 如果不传 `userAddresses`，则分页返回当前绑定到该Builder的全部用户，按绑定时间先后排序。
* `userAddresses` 每次请求最多支持50个地址，超出则请求被拒绝。
* 调用者自身账户必须已生成链上地址（即已完成过至少一次充值），否则请求会被拒绝。

**响应字段:**

| 字段 | 类型 | 描述 |
|------|------|------|
| total | LONG | 符合条件的用户总数 |
| currentPage | INT | 当前页码 |
| totalPages | INT | 总页数 |
| pageSize | INT | 每页数量 |
| hasMore | BOOLEAN | 是否还有下一页 |
| rows | ARRAY | 所有返回用户的余额记录列表 |
| rows[].address | STRING | 余额所属用户的钱包地址 |
| rows[].asset | STRING | 资产名称 |
| rows[].walletBalance | STRING | 钱包余额 |
| rows[].price | STRING | 用于计算 `balanceInUsd` 的资产价格 |
| rows[].balanceInUsd | STRING | 折合美元的钱包余额 |
| errors | ARRAY | 仅当部分请求地址无法返回时才出现 |
| errors[].address | STRING | 未出现在 `rows` 中的地址 |
| errors[].errorMsg | STRING | 该地址被排除的原因：`This function can only be used after deposit`（该地址尚未生成账户/未充值）、`User privacy mode is enabled, this operation is not allowed.`（已开启隐私模式）、`Failed to check privacy switch status for this address.`（隐私状态校验失败）或 `This user address is not bound to this builder.`（仅在显式传入 `userAddresses` 时可能出现，表示该地址未绑定该Builder） |

---

# 查询Builder用户持仓风险 (USER_DATA)

> **响应:**

```javascript
{
  "total": 1,
  "currentPage": 1,
  "totalPages": 1,
  "pageSize": 50,
  "hasMore": false,
  "rows": [
    {
      "address": "0x1234...abcd",
      "symbol": "BTCUSDT",
      "positionAmt": "20.000",
      "entryPrice": "6563.66500",
      "markPrice": "6679.50671178",
      "unRealizedProfit": "2316.83423560",
      "liquidationPrice": "5930.78",
      "leverage": "10",
      "maxNotionalValue": "20000000",
      "marginType": "isolated",
      "isolatedMargin": "15517.54150468",
      "isAutoAddMargin": "false",
      "positionSide": "LONG",
      "notional": "133593.13423560",
      "isolatedWallet": "13200.70726908",
      "updateTime": 1625474304765
    }
  ]
}
```

`GET /fapi/v3/builder/userPositionRisk`

分页查询在当前调用者的Builder代码下交易的用户持仓风险信息。以已认证账户本身作为Builder身份，无需单独传入`builder`地址参数。

**权重:** 5

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| userAddresses | STRING | NO | 逗号分隔的用户钱包地址列表，最多50个 |
| symbol | STRING | NO | 传入时，仅返回该交易对的持仓 |
| page | INT | NO | 页码，从 `1` 开始。默认: `1` |
| limit | INT | NO | 每页返回数量。默认 `50`；最大 `1000` |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| signer | STRING | YES | 与当前认证账户关联的 signer 地址 |
| signature | STRING | YES | 对请求体的签名 |

* 如果传入 `userAddresses`，仅返回这些地址的持仓；每个地址必须已将调用者地址授权为其Builder，否则该地址不会出现在 `rows` 中，而是记录在 `errors` 里。
* 如果不传 `userAddresses`，则分页返回当前绑定到该Builder的全部用户的持仓，用户按绑定时间先后排序。`page`/`limit` 是对绑定用户分页，而非对具体持仓分页——每个返回的用户可能贡献零条或多条记录。
* `userAddresses` 每次请求最多支持50个地址，超出则请求被拒绝。
* 调用者自身账户必须已生成链上地址（即已完成过至少一次充值），否则请求会被拒绝。
* 单向持仓模式的用户仅返回 `BOTH` 方向持仓；双向持仓模式的用户返回 `LONG`/`SHORT` 方向持仓。
* 当 `liquidationPrice` 计算结果为负数时，统一返回 `0`。
* 本批量接口仅返回 `positionAmt` 不为零的持仓；这与单账户接口 `GET /fapi/v3/positionRisk` 不同，后者会返回包括 `positionAmt = 0` 在内的所有交易对持仓。

**响应字段:**

| 字段 | 类型 | 描述 |
|------|------|------|
| total | LONG | 本次查询涉及的用户总数 |
| currentPage | INT | 当前页码 |
| totalPages | INT | 总页数 |
| pageSize | INT | 每页数量 |
| hasMore | BOOLEAN | 是否还有下一页 |
| rows | ARRAY | 所有返回用户的持仓记录列表 |
| rows[].address | STRING | 持仓所属用户的钱包地址 |
| rows[].symbol | STRING | 交易对 |
| rows[].positionAmt | STRING | 持仓数量 |
| rows[].entryPrice | STRING | 平均开仓价格 |
| rows[].markPrice | STRING | 标记价格 |
| rows[].unRealizedProfit | STRING | 未实现盈亏 |
| rows[].liquidationPrice | STRING | 强平价格 |
| rows[].leverage | STRING | 当前初始杠杆 |
| rows[].maxNotionalValue | STRING | 当前杠杆下最大可用名义价值 |
| rows[].marginType | STRING | 保证金模式：`isolated` 或 `cross` |
| rows[].isolatedMargin | STRING | 逐仓保证金 |
| rows[].isAutoAddMargin | STRING | 是否自动追加保证金 |
| rows[].positionSide | STRING | 持仓方向：`BOTH`、`LONG`、`SHORT` |
| rows[].notional | STRING | 持仓名义价值 |
| rows[].isolatedWallet | STRING | 逐仓钱包余额 |
| rows[].updateTime | LONG | 最后更新时间（毫秒） |
| errors | ARRAY | 仅当部分请求地址无法返回时才出现 |
| errors[].address | STRING | 未出现在 `rows` 中的地址 |
| errors[].errorMsg | STRING | 该地址被排除的原因：`This function can only be used after deposit`（该地址尚未生成账户/未充值）、`User privacy mode is enabled, this operation is not allowed.`（已开启隐私模式）、`Failed to check privacy switch status for this address.`（隐私状态校验失败）或 `This user address is not bound to this builder.`（仅在显式传入 `userAddresses` 时可能出现，表示该地址未绑定该Builder） |

---

# 查询Builder用户手续费率 (USER_DATA)

> **响应:**

```javascript
{
  "total": 1,
  "currentPage": 1,
  "totalPages": 1,
  "pageSize": 50,
  "hasMore": false,
  "rows": [
    {
      "address": "0x1234...abcd",
      "symbol": "BTCUSDT",
      "makerCommissionRate": "0.0002",
      "takerCommissionRate": "0.0004"
    }
  ]
}
```

`GET /fapi/v3/builder/userCommissionRates`

分页查询在当前调用者的Builder代码下交易的用户在指定交易对上的手续费率。以已认证账户本身作为Builder身份，无需单独传入`builder`地址参数。

**权重:** 5

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| userAddresses | STRING | NO | 逗号分隔的用户钱包地址列表，最多50个 |
| symbol | STRING | YES | 要查询手续费率的交易对 |
| page | INT | NO | 页码，从 `1` 开始。默认: `1` |
| limit | INT | NO | 每页返回数量。默认 `50`；最大 `1000` |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| signer | STRING | YES | 与当前认证账户关联的 signer 地址 |
| signature | STRING | YES | 对请求体的签名 |

* 如果传入 `userAddresses`，仅返回这些地址的手续费率；每个地址必须已将调用者地址授权为其Builder，否则该地址不会出现在 `rows` 中，而是记录在 `errors` 里。
* 如果不传 `userAddresses`，则分页返回当前绑定到该Builder的全部用户，按绑定时间先后排序。
* `userAddresses` 每次请求最多支持50个地址，超出则请求被拒绝。
* 调用者自身账户必须已生成链上地址（即已完成过至少一次充值），否则请求会被拒绝。
* 每个用户的 `makerCommissionRate`/`takerCommissionRate` 由其自身手续费等级及该账户在该交易对上的手续费调整值计算得出，与 `GET /fapi/v3/commissionRate` 的计算方式一致。

**响应字段:**

| 字段 | 类型 | 描述 |
|------|------|------|
| total | LONG | 符合条件的用户总数 |
| currentPage | INT | 当前页码 |
| totalPages | INT | 总页数 |
| pageSize | INT | 每页数量 |
| hasMore | BOOLEAN | 是否还有下一页 |
| rows | ARRAY | 手续费率记录列表 |
| rows[].address | STRING | 用户钱包地址 |
| rows[].symbol | STRING | 交易对 |
| rows[].makerCommissionRate | STRING | 挂单手续费率 |
| rows[].takerCommissionRate | STRING | 吃单手续费率 |
| errors | ARRAY | 仅当部分请求地址无法返回时才出现 |
| errors[].address | STRING | 未出现在 `rows` 中的地址 |
| errors[].errorMsg | STRING | 该地址被排除的原因：`This function can only be used after deposit`（该地址尚未生成账户/未充值）、`User privacy mode is enabled, this operation is not allowed.`（已开启隐私模式）、`Failed to check privacy switch status for this address.`（隐私状态校验失败）或 `This user address is not bound to this builder.`（仅在显式传入 `userAddresses` 时可能出现，表示该地址未绑定该Builder） |

---

# 查询Builder交易记录 (USER_DATA)

> **响应:**

```javascript
{
  "total": 42,
  "currentPage": 1,
  "totalPages": 1,
  "pageSize": 50,
  "hasMore": false,
  "rows": [
    {
      "tradeId": 698759,
      "insertTime": 1751500000000,
      "symbol": "BTCUSDT",
      "positionSide": "SHORT",
      "price": "7819.01",
      "qty": "0.002",
      "baseAsset": "BTC",
      "baseType": "CRYPTO",
      "quoteAsset": "USDT",
      "side": "SELL",
      "activeBuy": false,
      "feeAsset": "USDT",
      "totalQuota": "15.63802",
      "fee": "-0.07819010",
      "orderId": 25851813,
      "realizedProfit": "-0.91539999",
      "marginAsset": "USDT",
      "userAddress": "0x1234...abcd",
      "builderFee": "0.00050000"
    }
  ]
}
```

`GET /fapi/v3/builder/userTrades`

查询在当前调用者的Builder代码下交易的用户成交历史，支持分页。以已认证账户本身作为Builder身份，无需单独传入`builder`地址参数。

**权重:** 5

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| userAddresses | STRING | NO | 逗号分隔的用户钱包地址列表，最多50个 |
| startTime | LONG | NO | 起始时间戳（毫秒） |
| endTime | LONG | NO | 结束时间戳（毫秒） |
| page | INT | NO | 页码，从 `1` 开始。默认: `1` |
| limit | INT | NO | 每页返回数量。默认 `50`；最大 `1000` |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| signer | STRING | YES | 与当前认证账户关联的 signer 地址 |
| signature | STRING | YES | 对请求体的签名 |

* 如果 `startTime` 和 `endTime` 都未发送，则返回最近7天的数据。
* 最终生效的 `startTime` 不能早于当前时间之前90天，否则请求会被拒绝。
* `endTime` 不能超过当前服务器时间1天以上。
* 结果按成交时间倒序排列。
* 如果传入 `userAddresses`，仅返回这些地址的成交记录；每个地址必须已将调用者地址授权为其Builder，否则该地址不会出现在 `rows` 中，而是记录在 `errors` 里。
* 如果不传 `userAddresses`，则返回当前绑定到该Builder的全部用户的成交记录。
* `userAddresses` 每次请求最多支持50个地址，超出则请求被拒绝。

**响应字段:**

| 字段 | 类型 | 描述 |
|------|------|------|
| total | LONG | 符合条件的成交总数 |
| currentPage | INT | 当前页码 |
| totalPages | INT | 总页数 |
| pageSize | INT | 每页数量 |
| hasMore | BOOLEAN | 是否还有下一页 |
| rows | ARRAY | 成交记录列表 |
| rows[].tradeId | LONG | 成交ID |
| rows[].insertTime | LONG | 成交时间（毫秒） |
| rows[].symbol | STRING | 交易对 |
| rows[].positionSide | STRING | 持仓方向：`BOTH`、`LONG`、`SHORT` |
| rows[].price | STRING | 成交价格 |
| rows[].qty | STRING | 成交数量 |
| rows[].baseAsset | STRING | 基础资产 |
| rows[].baseType | STRING | 标的类型：`CRYPTO` 或 `STOCK` |
| rows[].quoteAsset | STRING | 计价资产 |
| rows[].side | STRING | 买卖方向 |
| rows[].activeBuy | BOOLEAN | 是否为主动买入 |
| rows[].feeAsset | STRING | 手续费资产 |
| rows[].totalQuota | STRING | 成交名义价值（价格 × 数量） |
| rows[].fee | STRING | 该笔成交的手续费，以交易用户视角为准：收取手续费时为负数，收到返佣时为正数。与本响应中大多数其他小数字段不同，`fee` 不会去除末尾的零 |
| rows[].orderId | LONG | 订单ID |
| rows[].realizedProfit | STRING | 已实现盈亏 |
| rows[].marginAsset | STRING | 保证金（结算）资产 |
| rows[].userAddress | STRING | 交易用户的钱包地址 |
| rows[].builderFee | STRING | 该笔成交收取的Builder手续费 |
| errors | ARRAY | 仅当部分请求地址无法返回时才出现 |
| errors[].address | STRING | 未出现在 `rows` 中的地址 |
| errors[].errorMsg | STRING | 该地址被排除的原因：`This function can only be used after deposit`（该地址尚未生成账户/未充值）、`User privacy mode is enabled, this operation is not allowed.`（已开启隐私模式）、`Failed to check privacy switch status for this address.`（隐私状态校验失败）或 `This user address is not bound to this builder.`（仅在显式传入 `userAddresses` 时可能出现，表示该地址未绑定该Builder） |

---

# 查询Builder用户佣金 (USER_DATA)

> **响应:**

```javascript
{
  "total": 42,
  "currentPage": 1,
  "totalPages": 1,
  "pageSize": 50,
  "hasMore": false,
  "rows": [
    {
      "tradeId": 698759,
      "insertTime": 1751500000000,
      "orderId": 25851813,
      "symbol": "BTCUSDT",
      "feeAsset": "USDT",
      "marginAsset": "USDT",
      "builderFee": "0.00050000",
      "userAddress": "0x1234...abcd"
    }
  ]
}
```

`GET /fapi/v3/builder/userCommissions`

分页查询在当前调用者的Builder代码下交易的用户成交所产生的Builder手续费。查询的成交范围与 [查询Builder交易记录 (USER_DATA)](#查询builder交易记录-user_data) 相同，但仅返回手续费相关字段，且包含已开启隐私模式的用户。以已认证账户本身作为Builder身份，无需单独传入`builder`地址参数。

**权重:** 5

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| userAddresses | STRING | NO | 逗号分隔的用户钱包地址列表，最多50个 |
| startTime | LONG | NO | 起始时间戳（毫秒） |
| endTime | LONG | NO | 结束时间戳（毫秒） |
| page | INT | NO | 页码，从 `1` 开始。默认: `1` |
| limit | INT | NO | 每页返回数量。默认 `50`；最大 `1000` |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| signer | STRING | YES | 与当前认证账户关联的 signer 地址 |
| signature | STRING | YES | 对请求体的签名 |

* 如果 `startTime` 和 `endTime` 都未发送，则返回最近7天的数据。
* 最终生效的 `startTime` 不能早于当前时间之前90天，否则请求会被拒绝。
* `endTime` 不能超过当前服务器时间1天以上。
* 结果按成交时间倒序排列。
* 不受用户隐私模式限制：已开启隐私模式的用户的成交也会返回。
* 如果传入 `userAddresses`，仅返回这些地址的成交记录；每个地址必须已将调用者地址授权为其Builder，否则该地址不会出现在 `rows` 中，而是记录在 `errors` 里。
* 如果不传 `userAddresses`，则返回当前绑定到该Builder的全部用户的成交记录。
* `userAddresses` 每次请求最多支持50个地址，超出则请求被拒绝。

**响应字段:**

| 字段 | 类型 | 描述 |
|------|------|------|
| total | LONG | 符合条件的成交总数 |
| currentPage | INT | 当前页码 |
| totalPages | INT | 总页数 |
| pageSize | INT | 每页数量 |
| hasMore | BOOLEAN | 是否还有下一页 |
| rows | ARRAY | 佣金记录列表，每笔成交一条 |
| rows[].tradeId | LONG | 成交ID |
| rows[].insertTime | LONG | 成交时间（毫秒） |
| rows[].orderId | LONG | 订单ID |
| rows[].symbol | STRING | 交易对 |
| rows[].feeAsset | STRING | 手续费资产 |
| rows[].marginAsset | STRING | 保证金（结算）资产 |
| rows[].builderFee | STRING | 该笔成交收取的Builder手续费；未收取时为 `"0"` |
| rows[].userAddress | STRING | 交易用户的钱包地址 |
| errors | ARRAY | 仅当部分请求地址无法返回时才出现 |
| errors[].address | STRING | 未出现在 `rows` 中的地址 |
| errors[].errorMsg | STRING | 该地址被排除的原因：`This function can only be used after deposit`（该地址尚未生成账户/未充值）或 `This user address is not bound to this builder.`（该地址未绑定该Builder） |

---

# 查询Builder全部订单 (USER_DATA)

> **响应:**

```javascript
{
  "total": 1,
  "currentPage": 1,
  "totalPages": 1,
  "pageSize": 50,
  "hasMore": false,
  "rows": [
    {
      "avgPrice": "0.00000",
      "clientOrderId": "abc",
      "cumQuote": "0",
      "executedQty": "0",
      "orderId": 1917641,
      "origQty": "0.40",
      "origType": "TRAILING_STOP_MARKET",
      "price": "0",
      "reduceOnly": false,
      "side": "BUY",
      "positionSide": "SHORT",
      "status": "NEW",
      "stopPrice": "9300",
      "closePosition": false,
      "symbol": "BTCUSDT",
      "time": 1579276756075,
      "timeInForce": "GTC",
      "type": "TRAILING_STOP_MARKET",
      "activatePrice": "9020",
      "priceRate": "0.3",
      "updateTime": 1579276756075,
      "workingType": "CONTRACT_PRICE",
      "priceProtect": false,
      "address": "0x1234...abcd"
    }
  ]
}
```

`GET /fapi/v3/builder/userAllOrders`

分页查询在当前调用者的Builder代码下交易的用户历史订单（活跃、已撤销或已成交）。以已认证账户本身作为Builder身份，无需单独传入`builder`地址参数。

**权重:** 5

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| userAddresses | STRING | NO | 逗号分隔的用户钱包地址列表，最多50个 |
| symbol | STRING | NO | 传入时，仅返回该交易对的订单 |
| startTime | LONG | NO | 起始时间戳（毫秒） |
| endTime | LONG | NO | 结束时间戳（毫秒） |
| page | INT | NO | 页码，从 `1` 开始。默认: `1` |
| limit | INT | NO | 每页返回数量。默认 `50`；最大 `1000` |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| signer | STRING | YES | 与当前认证账户关联的 signer 地址 |
| signature | STRING | YES | 对请求体的签名 |

* 如果 `startTime` 和 `endTime` 都未发送，则返回最近7天的数据。
* 最终生效的 `startTime` 不能早于当前时间之前90天，否则请求会被拒绝。
* `endTime` 不能超过当前服务器时间1天以上。
* 如果传入 `userAddresses`，仅返回这些地址的订单；每个地址必须已将调用者地址授权为其Builder，否则该地址不会出现在 `rows` 中，而是记录在 `errors` 里。
* 如果不传 `userAddresses`，则返回当前绑定到该Builder的全部用户的订单。
* `userAddresses` 每次请求最多支持50个地址，超出则请求会被拒绝。

**响应字段:**

| 字段 | 类型 | 描述 |
|------|------|------|
| total | LONG | 符合条件的订单总数 |
| currentPage | INT | 当前页码 |
| totalPages | INT | 总页数 |
| pageSize | INT | 每页数量 |
| hasMore | BOOLEAN | 是否还有下一页 |
| rows | ARRAY | 订单记录列表 |
| rows[].orderId | LONG | 订单ID |
| rows[].symbol | STRING | 交易对 |
| rows[].status | STRING | 订单状态 |
| rows[].clientOrderId | STRING | 客户端订单ID |
| rows[].price | STRING | 委托价格 |
| rows[].avgPrice | STRING | 平均成交价格 |
| rows[].origQty | STRING | 原始委托数量 |
| rows[].executedQty | STRING | 已成交数量 |
| rows[].cumQuote | STRING | 成交金额 |
| rows[].timeInForce | STRING | [有效方式](#枚举定义) |
| rows[].type | STRING | 订单类型 |
| rows[].reduceOnly | BOOLEAN | 是否只减仓 |
| rows[].side | STRING | 买卖方向 |
| rows[].stopPrice | STRING | 触发价格，仅在订单类型为 `TRAILING_STOP_MARKET` 时可忽略 |
| rows[].workingType | STRING | 触发价格类型 |
| rows[].origType | STRING | 原始订单类型 |
| rows[].time | LONG | 下单时间（毫秒） |
| rows[].updateTime | LONG | 更新时间（毫秒） |
| rows[].priceRate | STRING | 回调比例，仅 `TRAILING_STOP_MARKET` 订单返回 |
| rows[].activatePrice | STRING | 追踪止损激活价格，仅 `TRAILING_STOP_MARKET` 订单返回 |
| rows[].positionSide | STRING | 持仓方向：`BOTH`、`LONG`、`SHORT` |
| rows[].closePosition | BOOLEAN | 是否为全部平仓 |
| rows[].priceProtect | BOOLEAN | 是否开启条件单触发保护 |
| rows[].address | STRING | 订单所属用户的钱包地址 |
| errors | ARRAY | 仅当部分请求地址无法返回时才出现 |
| errors[].address | STRING | 未出现在 `rows` 中的地址 |
| errors[].errorMsg | STRING | 该地址被排除的原因：`This function can only be used after deposit`（该地址尚未生成账户/未充值）、`User privacy mode is enabled, this operation is not allowed.`（已开启隐私模式）、`Failed to check privacy switch status for this address.`（隐私状态校验失败）或 `This user address is not bound to this builder.`（仅在显式传入 `userAddresses` 时可能出现，表示该地址未绑定该Builder） |

---

# 查询Builder已授权用户列表 (USER_DATA)

> **响应:**

```javascript
{
  "rows": [
    {
      "userAddress": "0x1234...abcd",
      "builderAddress": "0x5678...efgh",
      "maxFeeRate": 0.0001,
      "builderName": "MyBuilder",
      "approveTime": 1768903037082
    }
  ],
  "total": 1,
  "currentPage": 1,
  "totalPages": 1,
  "pageSize": 100,
  "hasMore": false
}
```

`GET /fapi/v3/builder/approvedUserList`

查询已将当前调用者地址授权为Builder的用户列表。

**权重:** 5

**参数:**

| 名称 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| startTime | LONG | NO | 仅返回该时间戳（毫秒）之后授权的用户。若不传，默认为 `0`，即不做时间过滤，返回全部已授权用户 |
| endTime | LONG | NO | 仅返回该时间戳（毫秒）之前（含）授权的用户。若不传，默认为当前服务器时间 |
| page | INT | NO | 页码，从 `1` 开始，默认为 `1` |
| limit | INT | NO | 每页数量，默认为 `100`，最大为 `1000` |
| nonce | LONG | YES | 微秒级时间戳，用于防重放攻击 |
| signer | STRING | YES | 与当前认证账户关联的 signer 地址 |
| signature | STRING | YES | 对请求体的签名 |

* 以已认证账户本身作为Builder身份，无需单独传入`builder`地址参数。
* 返回结果采用分页，可通过 `page` 与 `limit` 翻页获取完整结果集。

**响应字段:**

| 字段 | 类型 | 描述 |
|------|------|------|
| rows | ARRAY | 当前页的已授权用户记录列表 |
| rows[].userAddress | STRING | 被授权用户的钱包地址 |
| rows[].builderAddress | STRING | Builder的钱包地址 |
| rows[].maxFeeRate | DECIMAL | 用户授权给该Builder的最大手续费率 |
| rows[].builderName | STRING | 用户授权时设置的Builder名称 |
| rows[].approveTime | LONG | 用户授权Builder的时间戳（毫秒） |
| total | LONG | 符合条件的记录总数（所有页汇总） |
| currentPage | INT | 当前页码 |
| totalPages | INT | 总页数 |
| pageSize | INT | 实际生效的每页数量 |
| hasMore | BOOLEAN | 是否还有下一页 |

---

# 查询全部资产Logo

> **响应:**

```javascript
[
  {
    "assetCode": "BTC",
    "logoUrl": "https://example.com/logo/btc.png"
  },
  {
    "assetCode": "ETH",
    "logoUrl": "https://example.com/logo/eth.png"
  }
]
```

`GET /fapi/v3/common/asset/all-asset-logo`

查询所有生效资产的Logo地址。这是公共接口，无需鉴权。

**权重:** 1

**参数:**

无

**响应字段:**

| 字段 | 类型 | 描述 |
|------|------|------|
| assetCode | STRING | 资产名称 |
| logoUrl | STRING | 该资产的Logo图片地址 |

---

# Websocket 账户信息推送


* 本篇所列出REST接口的baseurl **https://fapi.asterdex.com**
* 用于订阅账户数据的 `listenKey` 从创建时刻起有效期为60分钟
* 可以通过`PUT`一个`listenKey`延长60分钟有效期
* 可以通过`DELETE`一个 `listenKey` 立即关闭当前数据流，并使该`listenKey` 无效
* 在具有有效`listenKey`的帐户上执行`POST`将返回当前有效的`listenKey`并将其有效期延长60分钟
* 本篇所列出的websocket接口baseurl: **wss://fstream.asterdex.com**
* 订阅账户数据流的stream名称为 **/ws/\<listenKey\>**
* 账户数据流的消息**不保证**严格时间序; **请使用 E 字段进行排序**
* 考虑到剧烈行情下, RESTful接口可能存在查询延迟，我们强烈建议您优先从Websocket user data stream推送的消息来获取订单，仓位等信息。


## 生成listenKey (USER_STREAM)


> **响应:**

```javascript
{
  "listenKey": "pqia91ma19a5s61cv6a81va65sdf19v8a65a1a5s61cv6a81va65sdf19v8a65a1"
}
```

``
POST /fapi/v3/listenKey
``

创建一个新的user data stream，返回值为一个listenKey，即websocket订阅的stream名称。如果该帐户具有有效的`listenKey`，则将返回该`listenKey`并将其有效期延长60分钟。

**权重:**
1

**参数:**

None


## 延长listenKey有效期 (USER_STREAM)


> **响应:**

```javascript
{}
```

``
PUT /fapi/v3/listenKey
``

有效期延长至本次调用后60分钟

**权重:**
1

**参数:**

None



## 关闭listenKey (USER_STREAM)

> **响应:**

```javascript
{}
```

``
DELETE /fapi/v3/listenKey
``

关闭某账户数据流

**权重:**
1

**参数:**

None



## listenKey 过期推送

> **Payload:**

```javascript
{
	'e': 'listenKeyExpired',      // 事件类型
	'E': 1576653824250				// 事件时间
}
```

当前连接使用的有效listenKey过期时，user data stream 将会推送此事件。

**注意:**

* 此事件与websocket连接中断没有必然联系
* 只有正在连接中的有效`listenKey`过期时才会收到此消息
* 收到此消息后user data stream将不再更新，直到用户使用新的有效的`listenKey`




## 追加保证金通知

> **Payload:**

```javascript
{
    "e":"MARGIN_CALL",    	// 事件类型
    "E":1587727187525,		// 事件时间
    "cw":"3.16812045",		// 除去逐仓仓位保证金的钱包余额, 仅在全仓 margin call 情况下推送此字段
    "p":[					// 涉及持仓
      {
        "s":"ETHUSDT",		// symbol
        "ps":"LONG",		// 持仓方向
        "pa":"1.327",		// 仓位
        "mt":"CROSSED",		// 保证金模式
        "iw":"0",			// 若为逐仓，仓位保证金
        "mp":"187.17127",	// 标记价格
        "up":"-1.166074",	// 未实现盈亏
        "mm":"1.614445"		// 持仓需要的维持保证金
      }
    ]
}  
 
```


* 当用户持仓风险过高，会推送此消息。
* 此消息仅作为风险指导信息，不建议用于投资策略。
* 在大波动市场行情下,不排除此消息发出的同时用户仓位已被强平的可能。




## Balance和Position更新推送

> **Payload:**

```javascript
{
  "e": "ACCOUNT_UPDATE",				// 事件类型
  "E": 1564745798939,            		// 事件时间
  "T": 1564745798938 ,           		// 撮合时间
  "a":                          		// 账户更新事件
    {
      "m":"ORDER",						// 事件推出原因 
      "B":[                     		// 余额信息
        {
          "a":"USDT",           		// 资产名称
          "wb":"122624.12345678",    	// 钱包余额
          "cw":"100.12345678",			// 除去逐仓仓位保证金的钱包余额
          "bc":"50.12345678"			// 除去盈亏与交易手续费以外的钱包余额改变量
        },
        {
          "a":"BUSD",           
          "wb":"1.00000000",
          "cw":"0.00000000",         
          "bc":"-49.12345678"
        }
      ],
      "P":[
       {
          "s":"BTCUSDT",          	// 交易对
          "pa":"0",               	// 仓位
          "ep":"0.00000",            // 入仓价格
          "cr":"200",             	// (费前)累计实现损益
          "up":"0",						// 持仓未实现盈亏
          "mt":"isolated",				// 保证金模式
          "iw":"0.00000000",			// 若为逐仓，仓位保证金
          "ps":"BOTH"					// 持仓方向
       }，
       {
        	"s":"BTCUSDT",
        	"pa":"20",
        	"ep":"6563.66500",
        	"cr":"0",
        	"up":"2850.21200",
        	"mt":"isolated",
        	"iw":"13200.70726908",
        	"ps":"LONG"
      	 },
       {
        	"s":"BTCUSDT",
        	"pa":"-10",
        	"ep":"6563.86000",
        	"cr":"-45.04000000",
        	"up":"-1423.15600",
        	"mt":"isolated",
        	"iw":"6570.42511771",
        	"ps":"SHORT"
       }
      ]
    }
}
```

账户更新事件的 event type 固定为 `ACCOUNT_UPDATE`

* 当账户信息有变动时，会推送此事件：
	* 仅当账户信息有变动时(包括资金、仓位、保证金模式等发生变化)，才会推送此事件；
	* 订单状态变化没有引起账户和持仓变化的，不会推送此事件；
	* 每次因持仓变动推送的position 信息，仅包含当前持仓不为0或逐仓仓位保证金不为0的symbol position。

* "FUNDING FEE" 引起的资金余额变化，仅推送简略事件：
	* 当用户某**全仓**持仓发生"FUNDING FEE"时，事件`ACCOUNT_UPDATE`将只会推送相关的用户资产余额信息`B`(仅推送FUNDING FEE 发生相关的资产余额信息)，而不会推送任何持仓信息`P`。
	* 当用户某**逐仓**仓持仓发生"FUNDING FEE"时，事件`ACCOUNT_UPDATE`将只会推送相关的用户资产余额信息`B`(仅推送"FUNDING FEE"所使用的资产余额信息)，和相关的持仓信息`P`(仅推送这笔"FUNDING FEE"发生所在的持仓信息)，其余持仓信息不会被推送。

* 字段"m"代表了事件推出的原因，包含了以下可能类型:
	* DEPOSIT
	* WITHDRAW
	* ORDER
	* FUNDING_FEE
	* WITHDRAW_REJECT
	* ADJUSTMENT
	* INSURANCE_CLEAR
	* ADMIN_DEPOSIT
	* ADMIN_WITHDRAW
	* MARGIN_TRANSFER
	* MARGIN_TYPE_CHANGE
	* ASSET_TRANSFER
	* OPTIONS_PREMIUM_FEE
	* OPTIONS_SETTLE_PROFIT
	* AUTO_EXCHANGE

* 字段"bc"代表了钱包余额的改变量，即 balance change，但注意其不包含仓位盈亏及交易手续费。

## 订单/交易 更新推送

> **Payload:**

```javascript
{
  
  "e":"ORDER_TRADE_UPDATE",			// 事件类型
  "E":1568879465651,				// 事件时间
  "T":1568879465650,				// 撮合时间
  "o":{								
    "s":"BTCUSDT",					// 交易对
    "c":"TEST",						// 客户端自定订单ID
      // 特殊的自定义订单ID:
      // "autoclose-"开头的字符串: 系统强平订单
      // "adl_autoclose": ADL自动减仓订单
    "S":"SELL",						// 订单方向
    "o":"TRAILING_STOP_MARKET",	// 订单类型
    "f":"GTC",						// 有效方式
    "q":"0.001",					// 订单原始数量
    "p":"0",						// 订单原始价格
    "ap":"0",						// 订单平均价格
    "sp":"7103.04",					// 条件订单触发价格，对追踪止损单无效
    "x":"NEW",						// 本次事件的具体执行类型
    "X":"NEW",						// 订单的当前状态
    "i":8886774,					// 订单ID
    "l":"0",						// 订单末次成交量
    "z":"0",						// 订单累计已成交量
    "L":"0",						// 订单末次成交价格
    "N": "USDT",                 	// 手续费资产类型
    "n": "0",                    	// 手续费数量
    "T":1568879465651,				// 成交时间
    "t":0,							// 成交ID
    "b":"0",						// 买单净值
    "a":"9.91",						// 卖单净值
    "m": false,					    // 该成交是作为挂单成交吗？
    "R":false	,				    // 是否是只减仓单
    "wt": "CONTRACT_PRICE",	        // 触发价类型
    "ot": "TRAILING_STOP_MARKET",	// 原始订单类型
    "ps":"LONG"						// 持仓方向
    "cp":false,						// 是否为触发平仓单; 仅在条件订单情况下会推送此字段
    "AP":"7476.89",					// 追踪止损激活价格, 仅在追踪止损单时会推送此字段
    "cr":"5.0",						// 追踪止损回调比例, 仅在追踪止损单时会推送此字段
    "rp":"0"							// 该交易实现盈亏
    
  }
  
}
```


当有新订单创建、订单有新成交或者新的状态变化时会推送此类事件
事件类型统一为 `ORDER_TRADE_UPDATE`

**订单方向**

* BUY 买入
* SELL 卖出

**订单类型**

* MARKET  市价单
* LIMIT	限价单
* STOP		止损单
* TAKE_PROFIT 止盈单
* LIQUIDATION 强平单

**本次事件的具体执行类型**

* NEW
* CANCELED		已撤
* CALCULATED		
* EXPIRED			订单失效
* TRADE			交易
	

**订单状态**

* NEW
* PARTIALLY_FILLED    
* FILLED
* CANCELED
* EXPIRED
* NEW_INSURANCE		风险保障基金(强平)
* NEW_ADL				自动减仓序列(强平)

**有效方式:**

* GTC 
* IOC
* GTX


## 杠杆倍数等账户配置 更新推送

> **Payload:**

```javascript
{
    "e":"ACCOUNT_CONFIG_UPDATE",       // 事件类型
    "E":1611646737479,		           // 事件时间
    "T":1611646737476,		           // 撮合时间
    "ac":{								
    "s":"BTCUSDT",					   // 交易对
    "l":25						       // 杠杆倍数
     
    }
}  
 
```

> **Or**

```javascript
{
    "e":"ACCOUNT_CONFIG_UPDATE",       // 事件类型
    "E":1611646737479,		           // 事件时间
    "T":1611646737476,		           // 撮合时间
    "ai":{							   // 用户账户配置
    "j":true,						   // 联合保证金状态
    "f":true,                         // 指定币种抵扣手续费
    "d":true                          // 持仓模式 true 为双向持仓模式， false为单向持仓模式
    }
}  
```

当账户配置发生变化时会推送此类事件类型统一为`ACCOUNT_CONFIG_UPDATE `

当交易对杠杆倍数发生变化时推送消息体会包含对象`ac`表示交易对账户配置，其中`s`代表具体的交易对，`l`代表杠杆倍数

当用户联合保证金状态发生变化时推送消息体会包含对象`ai`表示用户账户配置，其中`j`代表用户联合保证金状态

## Event: TradePro

> **Topic Subscribe:**

```javascript
{
  "method": "SUBSCRIBE",
  "params": [
    "btcusdt@tradepro"
  ],
  "id": 3
}
```

> **Payload:**

```javascript
{
    "stream": "btcusdt@tradepro",
    "data": {
        "e": "tradepro",
        "E": 1773751963081,
        "T": 1773751963079,
        "s": "BTCUSDT",
        "t": 128884613,
        "p": "73685.5",
        "q": "0.297",
        "h": "0X0000000000000000000000000000000000000000000000000000000000000000",
        "m": [
            "hidden",
            "hidden"
        ]
    }
}
```

* h: 该笔交易的交易哈希（Transaction hash）

* m: 包含交易参与方地址的数组：

    * m[0]: Taker 地址（主动成交方）

    * m[1]: Maker 地址（挂单方）

## Event: Public Announcement

> **Payload:**

```javascript
{
    "e": "announcement",
    "en": {
        "i": 161,
        "t": "test announcement",
        "s": "sub title",
        "c": "NEW_LISTING",
        "d": 1781684565591,
        "S": false,
        "j": "https://asterdex.com",
        "C": "<p>test content</p>"
    },
    "zh": {
        "i": 161,
        "t": "测试公告",
        "s": "子标题",
        "c": "NEW_LISTING",
        "d": 1781684565591,
        "S": false,
        "j": "https://asterdex.com",
        "C": "<p>测试内容</p>"
    }
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| e | STRING | 事件类型: `announcement` |
| en | OBJECT | 英文公告内容 |
| zh | OBJECT | 中文公告内容 |
| en.i / zh.i | LONG | 公告 ID |
| en.t / zh.t | STRING | 公告标题 |
| en.s / zh.s | STRING | 公告副标题 |
| en.c / zh.c | STRING | 公告分类: `NEW_LISTING` 表示平台公告 |
| en.d / zh.d | LONG | 公告时间戳（毫秒） |
| en.S / zh.S | BOOLEAN | 是否已读（`false` 表示未读） |
| en.j / zh.j | STRING | 跳转链接 URL |
| en.C / zh.C | STRING | 公告正文（HTML 格式） |

## Event: Direct Announcement

> **Payload:**

```javascript
{
    "e": "announcement",
    "en": {
        "i": 162,
        "t": "direct message test",
        "s": "sub content",
        "c": "DIRECT",
        "d": 1781684634276,
        "S": false,
        "j": "https://asterdex.finance",
        "C": "<p>test content</p>"
    },
    "zh": {
        "i": 162,
        "t": "个人消息测试",
        "s": "子标题",
        "c": "DIRECT",
        "d": 1781684634276,
        "S": false,
        "j": "https://asterdex.finance",
        "C": "<p>测试内容</p>"
    }
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| e | STRING | 事件类型: `announcement` |
| en | OBJECT | 英文公告内容 |
| zh | OBJECT | 中文公告内容 |
| en.i / zh.i | LONG | 公告 ID |
| en.t / zh.t | STRING | 公告标题 |
| en.s / zh.s | STRING | 公告副标题 |
| en.c / zh.c | STRING | 公告分类: `DIRECT` 表示个人消息 |
| en.d / zh.d | LONG | 公告时间戳（毫秒） |
| en.S / zh.S | BOOLEAN | 是否已读（`false` 表示未读） |
| en.j / zh.j | STRING | 跳转链接 URL |
| en.C / zh.C | STRING | 公告正文（HTML 格式） |

# 错误代码

> error JSON payload:
 
```javascript
{
  "code":-1121,
  "msg":"Invalid symbol."
}
```

错误由两部分组成：错误代码和消息。 代码是通用的，但是消息可能会有所不同。


## 10xx - 常规服务器或网络问题
> -1000 UNKNOWN
 * An unknown error occured while processing the request.
 * 处理请求时发生未知错误。

> -1001 DISCONNECTED
 * Internal error; unable to process your request. Please try again.
 * 内部错误; 无法处理您的请求。 请再试一次.

> -1002 UNAUTHORIZED
 * You are not authorized to execute this request.
 * 您无权执行此请求。

> -1003 TOO_MANY_REQUESTS
 * Too many requests queued.
 * 排队的请求过多。
 * Too many requests; please use the websocket for live updates.
 * 请求权重过多； 请使用websocket获取最新更新。
 * Too many requests; current limit is %s requests per minute. Please use the websocket for live updates to avoid polling the API.
 * 请求权重过多； 当前限制为每分钟％s请求权重。 请使用websocket进行实时更新，以避免轮询API。
 * Way too many requests; IP banned until %s. Please use the websocket for live updates to avoid bans.
 * 请求权重过多； IP被禁止，直到％s。 请使用websocket进行实时更新，以免被禁。
 
> -1004 DUPLICATE_IP
 * This IP is already on the white list
 * IP地址已经在白名单

> -1005 NO_SUCH_IP
 * No such IP has been white listed
 * 白名单上没有此IP地址
 
> -1006 UNEXPECTED_RESP
 * An unexpected response was received from the message bus. Execution status unknown.
 * 从消息总线收到意外的响应。执行状态未知。

> -1007 TIMEOUT
 * Timeout waiting for response from backend server. Send status unknown; execution status unknown.
 * 等待后端服务器响应超时。 发送状态未知； 执行状态未知。

> -1014 UNKNOWN_ORDER_COMPOSITION
 * Unsupported order combination.
 * 不支持当前的下单参数组合

> -1015 TOO_MANY_ORDERS
 * Too many new orders.
 * 新订单太多。
 * Too many new orders; current limit is %s orders per %s.
 * 新订单太多； 当前限制为每％s ％s个订单。

> -1016 SERVICE_SHUTTING_DOWN
 * This service is no longer available.
 * 该服务不可用。

> -1020 UNSUPPORTED_OPERATION
 * This operation is not supported.
 * 不支持此操作。

> -1022 INVALID_SIGNATURE
 * Signature for this request is not valid.
 * 此请求的签名无效。

> -1023 START_TIME_GREATER_THAN_END_TIME
 * Start time is greater than end time.
 * 参数里面的开始时间在结束时间之后


## 11xx - Request issues
> -1100 ILLEGAL_CHARS
 * Illegal characters found in a parameter.
 * 在参数中发现非法字符。
 * Illegal characters found in parameter '%s'; legal range is '%s'.
 * 在参数`％s`中发现非法字符； 合法范围是`％s`。

> -1101 TOO_MANY_PARAMETERS
 * Too many parameters sent for this endpoint.
 * 为此端点发送的参数太多。
 * Too many parameters; expected '%s' and received '%s'.
 * 参数太多；预期为`％s`并收到了`％s`。
 * Duplicate values for a parameter detected.
 * 检测到的参数值重复。

> -1102 MANDATORY_PARAM_EMPTY_OR_MALFORMED
 * A mandatory parameter was not sent, was empty/null, or malformed.
 * 未发送强制性参数，该参数为空/空或格式错误。
 * Mandatory parameter '%s' was not sent, was empty/null, or malformed.
 * 强制参数`％s`未发送，为空/空或格式错误。
 * Param '%s' or '%s' must be sent, but both were empty/null!
 * 必须发送参数`％s`或`％s`，但两者均为空！

> -1103 UNKNOWN_PARAM
 * An unknown parameter was sent.
 * 发送了未知参数。

> -1104 UNREAD_PARAMETERS
 * Not all sent parameters were read.
 * 并非所有发送的参数都被读取。
 * Not all sent parameters were read; read '%s' parameter(s) but was sent '%s'.
 * 并非所有发送的参数都被读取； 读取了`％s`参数，但被发送了`％s`。

> -1105 PARAM_EMPTY
 * A parameter was empty.
 * 参数为空。
 * Parameter '%s' was empty.
 * 参数`％s`为空。

> -1106 PARAM_NOT_REQUIRED
 * A parameter was sent when not required.
 * 发送了不需要的参数。
 * Parameter '%s' sent when not required.
 * 发送了不需要参数`％s`。

> -1111 BAD_PRECISION
 * Precision is over the maximum defined for this asset.
 * 精度超过为此资产定义的最大值。

> -1112 NO_DEPTH
 * No orders on book for symbol.
 * 交易对没有挂单。
 
> -1114 TIF_NOT_REQUIRED
 * TimeInForce parameter sent when not required.
 * 发送的`TimeInForce`参数不需要。

> -1115 INVALID_TIF
 * Invalid timeInForce.
 * 无效的`timeInForce`

> -1116 INVALID_ORDER_TYPE
 * Invalid orderType.
 * 无效订单类型。

> -1117 INVALID_SIDE
 * Invalid side.
 * 无效买卖方向。

> -1118 EMPTY_NEW_CL_ORD_ID
 * New client order ID was empty.
 * 新的客户订单ID为空。

> -1119 EMPTY_ORG_CL_ORD_ID
 * Original client order ID was empty.
 * 客户自定义的订单ID为空。

> -1120 BAD_INTERVAL
 * Invalid interval.
 * 无效时间间隔。

> -1121 BAD_SYMBOL
 * Invalid symbol.
 * 无效的交易对。

> -1125 INVALID_LISTEN_KEY
 * This listenKey does not exist.
 * 此`listenKey`不存在。

> -1127 MORE_THAN_XX_HOURS
 * Lookup interval is too big.
 * 查询间隔太大。
 * More than %s hours between startTime and endTime.
 * 从开始时间到结束时间之间超过`％s`小时。

> -1128 OPTIONAL_PARAMS_BAD_COMBO
 * Combination of optional parameters invalid.
 * 可选参数组合无效。

> -1130 INVALID_PARAMETER
 * Invalid data sent for a parameter.
 * 发送的参数为无效数据。
 * Data sent for parameter '%s' is not valid.
 * 发送参数`％s`的数据无效。

> -1136 INVALID_NEW_ORDER_RESP_TYPE
 * Invalid newOrderRespType.
 * 无效的 newOrderRespType。


## 20xx - Processing Issues
> -2010 NEW_ORDER_REJECTED
 * NEW_ORDER_REJECTED
 * 新订单被拒绝

> -2011 CANCEL_REJECTED
 * Unknown order sent.
 * 未知的订单。

> -2013 NO_SUCH_ORDER
 * Order does not exist.
 * 订单不存在。

> -2014 BAD_API_KEY_FMT
 * API-key format invalid.
 * API-key 格式无效。

> -2015 REJECTED_MBX_KEY
 * Invalid API-key, IP, or permissions for action.
 * 无效的API密钥，IP或操作权限。

> -2016 NO_TRADING_WINDOW
 * No trading window could be found for the symbol. Try ticker/24hrs instead.
 * 找不到该交易对的交易窗口。 尝试改为24小时自动报价。

> -2018 BALANCE_NOT_SUFFICIENT
 * Balance is insufficient.
 * 余额不足

> -2019 MARGIN_NOT_SUFFICIEN
 * Margin is insufficient.
 * 杠杆账户余额不足

> -2020 UNABLE_TO_FILL
 * Unable to fill.
 * 无法成交

> -2021 ORDER_WOULD_IMMEDIATELY_TRIGGER
 * Order would immediately trigger.
 * 订单可能被立刻触发

> -2022 REDUCE_ONLY_REJECT
 * ReduceOnly Order is rejected.
 * `ReduceOnly`订单被拒绝

> -2023 USER_IN_LIQUIDATION
 * User in liquidation mode now.
 * 用户正处于被强平模式

> -2024 POSITION_NOT_SUFFICIENT
 * Position is not sufficient.
 * 持仓不足

> -2025 MAX_OPEN_ORDER_EXCEEDED
 * Reach max open order limit.
 * 挂单量达到上限

> -2026 REDUCE_ONLY_ORDER_TYPE_NOT_SUPPORTED
 * This OrderType is not supported when reduceOnly.
 * 当前订单类型不支持`reduceOnly`

> -2027 MAX_LEVERAGE_RATIO
 * Exceeded the maximum allowable position at current leverage.
 * 挂单或持仓超出当前初始杠杆下的最大值

> -2028 MIN_LEVERAGE_RATIO
 * Leverage is smaller than permitted: insufficient margin balance.
 * 调整初始杠杆过低，导致可用余额不足 

> -2031 INVALID_BUILDER_PARAMETER
 * Invalid builder parameter.
 * Builder参数不合法

## 40xx - Filters and other Issues
> -4000 INVALID_ORDER_STATUS
 * Invalid order status.
 * 订单状态不正确

> -4001 PRICE_LESS_THAN_ZERO
 * Price less than 0.
 * 价格小于0

> -4002 PRICE_GREATER_THAN_MAX_PRICE
 * Price greater than max price.
 * 价格超过最大值
 
> -4003 QTY_LESS_THAN_ZERO
 * Quantity less than zero.
 * 数量小于0

> -4004 QTY_LESS_THAN_MIN_QTY
 * Quantity less than min quantity.
 * 数量小于最小值
 
> -4005 QTY_GREATER_THAN_MAX_QTY
 * Quantity greater than max quantity.
 * 数量大于最大值

> -4006 STOP_PRICE_LESS_THAN_ZERO
 * Stop price less than zero. 
 * 触发价小于最小值
 
> -4007 STOP_PRICE_GREATER_THAN_MAX_PRICE
 * Stop price greater than max price.
 * 触发价大于最大值

> -4008 TICK_SIZE_LESS_THAN_ZERO
 * Tick size less than zero.
 * 价格精度小于0

> -4009 MAX_PRICE_LESS_THAN_MIN_PRICE
 * Max price less than min price.
 * 最大价格小于最小价格

> -4010 MAX_QTY_LESS_THAN_MIN_QTY
 * Max qty less than min qty.
 * 最大数量小于最小数量

> -4011 STEP_SIZE_LESS_THAN_ZERO
 * Step size less than zero.
 * 步进值小于0

> -4012 MAX_NUM_ORDERS_LESS_THAN_ZERO
 * Max num orders less than zero.
 * 最大订单量小于0

> -4013 PRICE_LESS_THAN_MIN_PRICE
 * Price less than min price.
 * 价格小于最小价格

> -4014 PRICE_NOT_INCREASED_BY_TICK_SIZE
 * Price not increased by tick size.
 * 价格增量不是价格精度的倍数。
 
> -4015 INVALID_CL_ORD_ID_LEN
 * Client order id is not valid.
 * 客户订单ID有误。
 * Client order id length should not be more than 36 chars
 * 客户订单ID长度应该不多于36字符

> -4016 PRICE_HIGHTER_THAN_MULTIPLIER_UP
 * Price is higher than mark price multiplier cap.

> -4017 MULTIPLIER_UP_LESS_THAN_ZERO
 * Multiplier up less than zero.
 * 价格上限小于0

> -4018 MULTIPLIER_DOWN_LESS_THAN_ZERO
 * Multiplier down less than zero.
 * 价格下限小于0

> -4019 COMPOSITE_SCALE_OVERFLOW
 * Composite scale too large.

> -4020 TARGET_STRATEGY_INVALID
 * Target strategy invalid for orderType '%s',reduceOnly '%b'.
 * 目标策略值不适合`%s`订单状态, 只减仓`%b`。

> -4021 INVALID_DEPTH_LIMIT
 * Invalid depth limit.
 * 深度信息的`limit`值不正确。
 * '%s' is not valid depth limit.
 * `%s`不是合理的深度信息的`limit`值。

> -4022 WRONG_MARKET_STATUS
 * market status sent is not valid.
 * 发送的市场状态不正确。
 
> -4023 QTY_NOT_INCREASED_BY_STEP_SIZE
 * Qty not increased by step size.
 * 数量的递增值不是步进值的倍数。

> -4024 PRICE_LOWER_THAN_MULTIPLIER_DOWN
 * Price is lower than mark price multiplier floor.

> -4025 MULTIPLIER_DECIMAL_LESS_THAN_ZERO
 * Multiplier decimal less than zero.

> -4026 COMMISSION_INVALID
 * Commission invalid.
 * 收益值不正确
 * `%s` less than zero.
 * `%s`少于0
 * `%s` absolute value greater than `%s`
 * `%s`绝对值大于`%s`

> -4027 INVALID_ACCOUNT_TYPE
 * Invalid account type.
 * 账户类型不正确。

> -4028 INVALID_LEVERAGE
 * Invalid leverage
 * 杠杆倍数不正确
 * Leverage `%s` is not valid
 * 杠杆`%s`不正确
 * Leverage `%s` already exist with `%s`
 * 杠杆`%s`已经存在于`%s`

> -4029 INVALID_TICK_SIZE_PRECISION
 * Tick size precision is invalid.
 * 价格精度小数点位数不正确。

> -4030 INVALID_STEP_SIZE_PRECISION
 * Step size precision is invalid.
 * 步进值小数点位数不正确。

> -4031 INVALID_WORKING_TYPE
 * Invalid parameter working type
 * 不正确的参数类型
 * Invalid parameter working type: `%s`
 * 不正确的参数类型: `%s`

> -4032 EXCEED_MAX_CANCEL_ORDER_SIZE
 * Exceed maximum cancel order size.
 * 超过可以取消的最大订单量。
 * Invalid parameter working type: `%s`
 * 不正确的参数类型: `%s`

> -4033 INSURANCE_ACCOUNT_NOT_FOUND
 * Insurance account not found.
 * 风险保障基金账号没找到。

> -4044 INVALID_BALANCE_TYPE
 * Balance Type is invalid.
 * 余额类型不正确。

> -4045 MAX_STOP_ORDER_EXCEEDED
 * Reach max stop order limit.
 * 达到止损单的上限。

> -4046 NO_NEED_TO_CHANGE_MARGIN_TYPE
 * No need to change margin type.
 * 不需要切换仓位模式。

> -4047 THERE_EXISTS_OPEN_ORDERS
 * Margin type cannot be changed if there exists open orders.
 * 如果有挂单，仓位模式不能切换。

> -4048 THERE_EXISTS_QUANTITY
 * Margin type cannot be changed if there exists position.
 * 如果有仓位，仓位模式不能切换。

> -4049 ADD_ISOLATED_MARGIN_REJECT
 * Add margin only support for isolated position.

> -4050 CROSS_BALANCE_INSUFFICIENT
 * Cross balance insufficient.
 * 全仓余额不足。

> -4051 ISOLATED_BALANCE_INSUFFICIENT
 * Isolated balance insufficient.
 * 逐仓余额不足。

> -4052 NO_NEED_TO_CHANGE_AUTO_ADD_MARGIN
 * No need to change auto add margin.

> -4053 AUTO_ADD_CROSSED_MARGIN_REJECT
 * Auto add margin only support for isolated position.
 * 自动增加保证金只适用于逐仓。

> -4054 ADD_ISOLATED_MARGIN_NO_POSITION_REJECT
 * Cannot add position margin: position is 0.
 * 不能增加逐仓保证金: 持仓为0

> -4055 AMOUNT_MUST_BE_POSITIVE
 * Amount must be positive.
 * 数量必须是正整数

> -4056 INVALID_API_KEY_TYPE
 * Invalid api key type.
 * API key的类型不正确

> -4057 INVALID_RSA_PUBLIC_KEY
 * Invalid api public key
 * API key不正确

> -4058 MAX_PRICE_TOO_LARGE
 * maxPrice and priceDecimal too large,please check.
 * maxPrice和priceDecimal太大，请检查。

> -4059 NO_NEED_TO_CHANGE_POSITION_SIDE
 * No need to change position side.
 * 无需变更仓位方向

> -4060 INVALID_POSITION_SIDE
 * Invalid position side.
 * 仓位方向不正确。

> -4061 POSITION_SIDE_NOT_MATCH
 * Order's position side does not match user's setting.
 * 订单的持仓方向和用户设置不一致。

> -4062 REDUCE_ONLY_CONFLICT
 * Invalid or improper reduceOnly value.
 * 仅减仓的设置不正确。

> -4063 INVALID_OPTIONS_REQUEST_TYPE
 * Invalid options request type
 * 无效的期权请求类型

> -4064 INVALID_OPTIONS_TIME_FRAME
 * Invalid options time frame
 * 无效的期权时间窗口

> -4065 INVALID_OPTIONS_AMOUNT
 * Invalid options amount
 * 无效的期权数量

> -4066 INVALID_OPTIONS_EVENT_TYPE
 * Invalid options event type
 * 无效的期权事件类型

> -4067 POSITION_SIDE_CHANGE_EXISTS_OPEN_ORDERS
 * Position side cannot be changed if there exists open orders.
 * 如果有挂单，无法修改仓位方向。

> -4068 POSITION_SIDE_CHANGE_EXISTS_QUANTITY
 * Position side cannot be changed if there exists position.
 * 如果有仓位, 无法修改仓位方向。

> -4069 INVALID_OPTIONS_PREMIUM_FEE
 * Invalid options premium fee
 * 无效的期权费

> -4070 INVALID_CL_OPTIONS_ID_LEN
 * Client options id is not valid.
 * 客户的期权ID不合法
 * Client options id length should be less than 32 chars
 * 客户的期权ID长度应该小于32个字符

> -4071 INVALID_OPTIONS_DIRECTION
 * Invalid options direction
 * 期权的方向无效

> -4072 OPTIONS_PREMIUM_NOT_UPDATE
 * premium fee is not updated, reject order
 * 期权费没有更新

> -4073 OPTIONS_PREMIUM_INPUT_LESS_THAN_ZERO
 * input premium fee is less than 0, reject order
 * 输入的期权费小于0

> -4074 OPTIONS_AMOUNT_BIGGER_THAN_UPPER
 * Order amount is bigger than upper boundary or less than 0, reject order

> -4075 OPTIONS_PREMIUM_OUTPUT_ZERO
 * output premium fee is less than 0, reject order

> -4076 OPTIONS_PREMIUM_TOO_DIFF
 * original fee is too much higher than last fee
 * 期权的费用比之前的费用高 

> -4077 OPTIONS_PREMIUM_REACH_LIMIT
 * place order amount has reached to limit, reject order
 * 下单的数量达到上限

> -4078 OPTIONS_COMMON_ERROR
 * options internal error
 * 期权内部系统错误

> -4079 INVALID_OPTIONS_ID
 * invalid options id
 * invalid options id: %s
 * duplicate options id %d for user %d
 * 期权ID无效

> -4080 OPTIONS_USER_NOT_FOUND
 * user not found
 * user not found with id: %s
 * 用户找不到

> -4081 OPTIONS_NOT_FOUND
 * options not found
 * options not found with id: %s
 * 期权找不到

> -4082 INVALID_BATCH_PLACE_ORDER_SIZE
 * Invalid number of batch place orders.
 * Invalid number of batch place orders: %s
 * 批量下单的数量不正确

> -4083 PLACE_BATCH_ORDERS_FAIL
 * Fail to place batch orders.
 * 无法批量下单

> -4084 UPCOMING_METHOD
 * Method is not allowed currently. Upcoming soon.
 * 方法不支持

> -4085 INVALID_NOTIONAL_LIMIT_COEF
 * Invalid notional limit coefficient
 * 期权的有限系数不正确

> -4086 INVALID_PRICE_SPREAD_THRESHOLD
 * Invalid price spread threshold
 * 无效的价差阀值
 
> -4087 REDUCE_ONLY_ORDER_PERMISSION
 * User can only place reduce only order
 * 用户只能下仅减仓订单

> -4088 NO_PLACE_ORDER_PERMISSION
 * User can not place order currently
 * 用户当前不能下单

> -4104 INVALID_CONTRACT_TYPE
 * Invalid contract type
 * 无效的合约类型

> -4114 INVALID_CLIENT_TRAN_ID_LEN
 * clientTranId  is not valid
 * clientTranId不正确
 * Client tran id length should be less than 64 chars
 * 客户的tranId长度应该小于64个字符

> -4115 DUPLICATED_CLIENT_TRAN_ID
 * clientTranId  is duplicated
 *  clientTranId重复
 * Client tran id should be unique within 7 days
 * 客户的tranId应在7天内唯一

> -4118 REDUCE_ONLY_MARGIN_CHECK_FAILED
 * ReduceOnly Order Failed. Please check your existing position and open orders
 * 仅减仓订单失败。请检查现有的持仓和挂单
 
> -4131 MARKET_ORDER_REJECT
 * The counterparty's best price does not meet the PERCENT_PRICE filter limit
 * 交易对手的最高价格未达到PERCENT_PRICE过滤器限制

> -4135 INVALID_ACTIVATION_PRICE
 * Invalid activation price
 * 无效的激活价格

> -4137 QUANTITY_EXISTS_WITH_CLOSE_POSITION
 * Quantity must be zero with closePosition equals true
 * 数量必须为0，当closePosition为true时

> -4138 REDUCE_ONLY_MUST_BE_TRUE
 * Reduce only must be true with closePosition equals true
 * Reduce only 必须为true，当closePosition为true时

> -4139 ORDER_TYPE_CANNOT_BE_MKT
 * Order type can not be market if it's unable to cancel
 * 订单类型不能为市价单如果不能取消

> -4140 INVALID_OPENING_POSITION_STATUS
 * Invalid symbol status for opening position
 * 无效的交易对状态

> -4141 SYMBOL_ALREADY_CLOSED
 * Symbol is closed
 * 交易对已下架

> -4142 STRATEGY_INVALID_TRIGGER_PRICE
 * REJECT: take profit or stop order will be triggered immediately
 * 拒绝：止盈止损单将立即被触发

> -4144 INVALID_PAIR
 * Invalid pair
 * 无效的pair

> -4161 ISOLATED_LEVERAGE_REJECT_WITH_POSITION
 * Leverage reduction is not supported in Isolated Margin Mode with open positions
 * 逐仓仓位模式下无法降低杠杆

> -4164 MIN_NOTIONAL
 * Order's notional must be no smaller than 5.0 (unless you choose reduce only)
 *  订单的名义价值不可以小于5，除了使用reduce only
 * Order's notional must be no smaller than %s (unless you choose reduce only)
 *  订单的名义价值不可以小于`%s`，除了使用reduce only

> -4165 INVALID_TIME_INTERVAL
 * Invalid time interval
 * 无效的间隔
 * Maximum time interval is %s days
 * 最大的时间间隔为 `%s` 天

> -4183 PRICE_HIGHTER_THAN_STOP_MULTIPLIER_UP
 * Price is higher than stop price multiplier cap.
 * 止盈止损订单价格不应高于触发价与报价乘数上限的乘积
 * Limit price can't be higher than %s.
 * 止盈止损订单价格不应高于 `%s`

> -4184 PRICE_LOWER_THAN_STOP_MULTIPLIER_DOWN
 * Price is lower than stop price multiplier floor.
 * 止盈止损订单价格不应低于触发价与报价乘数下限的乘积
 * Limit price can't be lower than %s.
 * 止盈止损订单价格不应低于 `%s`

## 50xx - Deposit and Withdrawal Issues

> -5035 INVALID_PEG_PRICE
 * BBO peg price order requires price to be 0.
 * BBO peg 订单的 price 必须传 0

> -5036 PEG_PRICE_NOT_SUPPORTED
 * BBO peg price order is not supported for this order type.
 * 该订单类型不支持 BBO peg 订单

> -5047 INVALID_START_TIME
 * StartTime must be within the last %s days.
 * 起始时间必须在最近 %s 天以内

> -5048 VAULT_SYMBOL_NOT_ALLOWED
 * This symbol is not allowed for this vault's asset restriction.
 * 该交易对不符合此金库的资产限制，不被允许

> -5049 BUILDER_QUERY_NOT_ENABLED
 * Builder query API is not enabled for this account.
 * 该账户未启用 Builder 查询接口

> -5050 DEPOSIT_REQUIRED
 * This function can only be used after deposit.
 * 该功能需要先完成充值后才能使用

> -5051 PRIVACY_CHECK_FAILED
 * Failed to check privacy switch status for this address.
 * 检查该地址的隐私开关状态失败

> -5052 USER_PRIVACY_MODE_ENABLED
 * User privacy mode is enabled, this operation is not allowed.
 * 用户已开启隐私模式，不允许该操作

> -5053 USER_NOT_BOUND_TO_BUILDER
 * This user address is not bound to this builder.
 * 该用户地址未绑定到此Builder

---

## 更新日志

### 2026-06-30
- `POST /fapi/v3/placeStrategyOrder`：顶层参数新增 `builder`（STRING，可选）和 `feeRate`（DECIMAL，可选）字段。

