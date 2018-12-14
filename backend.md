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
    "2015-12-31": {
        "income": "1583011.0",
        "profit": "295407.0",
        "liability": "1508803.0",
        "income_yoy": "28.3",
        "profit_yoy": "24.17",
        "liability_yoy": "32.05"
    },
    "2016-12-31": {
        "income": "1699959.0",
        "profit": "312313.0",
        "liability": "1426776.0",
        "income_yoy": "7.39",
        "profit_yoy": "5.72",
        "liability_yoy": "-5.44"
    },
    "2017-12-31": {
        "income": "1820009.0",
        "profit": "332933.0",
        "liability": "1392096.0",
        "income_yoy": "7.06",
        "profit_yoy": "6.6",
        "liability_yoy": "-2.43"
    }
}
```
