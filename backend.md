# RESTful API

## stock-list

### URL

http://127.0.0.1:8000/data/stock_list

### HTTP请求格式

JSON

### 请求参数

### 返回结果
```json
{
    "stocks": [
        "000001 平安银行",
        "000002 万 科Ａ",
        "000004 国农科技",
        ...
        "603997 继峰股份",
        "603998 方盛制药",
        "603999 读者传媒"
    ]
}
```

## basic-info

### URL

http://127.0.0.1:8000/data/{code}/basic_info

### HTTP请求格式

JSON

### 请求参数

**code**: 股票代码

### 返回结果
```json
{
    "code": "601398",
    "name": "工商银行",
    "industry": "银行",
    "close": 5.4,
    "nmc": 14559.048,
    "pe": 5.97,
    "pb": 0.87,
    "eps": 0.672
}
```

## level-0

### URL

http://127.0.0.1:8000/data/{code}/level_0

### HTTP请求格式

JSON

### 请求参数

**code**: 股票代码

### 返回结果
```json
{
    "Inv": "正常",
    "AccRec": "正常",
    "AccPay": "正常",
    "CurLia": "正常",
    "ProNon": "nan",
    "ProAll": "83.3"
}
```

## level-1

### URL

http://127.0.0.1:8000/data/{code}/level_1

### HTTP请求格式

JSON

### 请求参数

**code**: 股票代码

### 返回结果
```json
{
    "盈利能力": [
        {
            "item": "净资产收益率(%)",
            "value": "21.24"
        },
        {
            "item": "净利率(%)",
            "value": "20.15"
        },
        {
            "item": "每股主营业务收入(元)",
            "value": "2.9029"
        }
    ],
    "营运能力": [
        {
            "item": "应收账款周转率(次)",
            "value": "16.9358"
        },
        {
            "item": "存货周转率(次)",
            "value": "0.8097"
        },
        {
            "item": "流动资产周转率(次)",
            "value": "0.6809"
        }
    ],
    "成长能力": [
        {
            "item": "主营业务收入增长率(%)",
            "value": "4.5218"
        },
        {
            "item": "净利润增长率(%)",
            "value": "4.582"
        },
        {
            "item": "每股收益增长率",
            "value": "3.5714"
        }
    ],
    "偿债能力": [
        {
            "item": "流动比率",
            "value": "1.6131"
        },
        {
            "item": "速动比率",
            "value": "0.8535"
        },
        {
            "item": "现金比率",
            "value": "67.4962"
        },
        {
            "item": "利息支付倍数",
            "value": "-35505.818"
        }
    ],
    "现金流量": [
        {
            "item": "资产的经营现金流量回报率",
            "value": "0.0048"
        },
        {
            "item": "经营现金净流量与净利润的比率",
            "value": "0.0519"
        },
        {
            "item": "经营现金净流量对负债比率",
            "value": "0.0084"
        },
        {
            "item": "现金流量比率",
            "value": "1.064"
        }
    ]
}
```

## annual-report

### URL

http://127.0.0.1:8000/data/{code}/annual_report?recent={count}

### HTTP请求格式

JSON

### 请求参数

**code**: 股票代码

**count**: 年报数量

### 返回结果
```json
{
    "annual_report": [
        {
            "year": "2015-12-31",
            "income": "-",
            "profit": "27772000.0",
            "liability": "2040926100.0",
            "income_yoy": "-",
            "profit_yoy": "0.52",
            "liability_yoy": "7.01"
        },
        {
            "year": "2016-12-31",
            "income": "-",
            "profit": "27910600.0",
            "liability": "2215610200.0",
            "income_yoy": "-",
            "profit_yoy": "0.5",
            "liability_yoy": "8.56"
        },
        {
            "year": "2017-12-31",
            "income": "-",
            "profit": "28745100.0",
            "liability": "2394598700.0",
            "income_yoy": "-",
            "profit_yoy": "2.99",
            "liability_yoy": "8.08"
        }
    ]
}
```

## tick-data

### URL

http://127.0.0.1:8000/data/{code}/tick_data?start={start}&end={end}

### HTTP请求格式

JSON

### 请求参数

**code**: 股票代码

**start**: 开始日期
**end**: 结束日期

### 返回结果
```json
{
    "tick_data": [
        {
            "date": "2018-12-12",
            "sec1_buy": 116700442.59999946,
            "sec1_sell": 419820054.3600004,
            "sec2_buy": 385616516.880003,
            "sec2_sell": 1098871098.5199935,
            "sec3_buy": 756809227.6800102,
            "sec3_sell": 2785750739.599976,
            "sec4_buy": 1893022124.9400473,
            "sec4_sell": 4300666577.389985
        },
        {
            "date": "2018-12-13",
            "sec1_buy": 559736851.4999963,
            "sec1_sell": 370203304.82999754,
            "sec2_buy": 1738988691.7500036,
            "sec2_sell": 1884116095.5000074,
            "sec3_buy": 2468756261.5800157,
            "sec3_sell": 4804794543.799816,
            "sec4_buy": 3454527256.100048,
            "sec4_sell": 7839898293.699618
        }
    ]
}
```
