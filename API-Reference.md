# 接口列表

## 查询订单
> POST /api/v1/orders

|  参数名   | 类型 | 必填 | 描述 | 取值范围 |
|  ----  | ----  | ----  | ----  | ----  |
| phoneNumbers | 字符串 | true | 所要查询的手机号码列表，多个以逗号分隔 | -- |
| accountTypes | 字符串 | false | 所要过滤的账号类型，多个以逗号分隔 | [账号类型](https://github.com/jiayeeee/netflixtown-openapi/wiki/%E5%9F%BA%E7%A1%80%E6%95%B0%E6%8D%AE#%E8%B4%A6%E5%8F%B7%E7%B1%BB%E5%9E%8B) |

```
{
    "msg": "成功",
    "code": "60000",
    "data": [
        {
            "openOrderVOList": [
                {
                    "accountType": "Netflix",
                    "mobile": "111111111",
                    "seatNumber": 3,
                    "password": "xiao99",
                    "orderCode": "1641455650",
                    "startTime": 1641455650000,
                    "endTime": 1641455650000,
                    "account": "a@b.com"
                }
            ],
            "phoneNumber": "111111111"
        },
        {
            "openOrderVOList": [
                {
                    "accountType": "Disney+",
                    "mobile": "222222222",
                    "seatNumber": 4,
                    "password": "tian99",
                    "orderCode": "1641455650",
                    "startTime": 1641455688000,
                    "endTime": 1641455688000,
                    "account": "x@y.com"
                },
                {
                    "accountType": "PrimeVideo",
                    "mobile": "3333333333",
                    "seatNumber": 1,
                    "password": "pppp88",
                    "orderCode": "1641455784",
                    "startTime": 1641455784000,
                    "endTime": 1641455784000,
                    "account": "t@s.com"
                }
            ],
            "phoneNumber": "222222222"
        }
    ]
}
```