# 接口列表

## 查询订单
> GET /api/v1/orders

|  参数名   | 类型 | 必填 | 描述 | 取值范围 |
|  ----  | ----  | ----  | ----  | ----  |
| phoneNumbers | 字符串 | true | 所要查询的手机号码列表，多个以逗号分隔 | -- |
| accountTypes | 字符串 | false | 所要过滤的账号类型，多个以逗号分隔 | [账号类型](https://github.com/jiayeeee/netflixtown-openapi/wiki/%E5%9F%BA%E7%A1%80%E6%95%B0%E6%8D%AE#%E8%B4%A6%E5%8F%B7%E7%B1%BB%E5%9E%8B) |

```
{
  "data": [
    {
      "phoneNumber": "13922118976",
      "orderList": [
        {
          "mobile": "13922118976",
          "orderCode": "164136616432",
          "startTime": 1641366170000,
          "endTime": 1644044570000,
          "account": "wsoh2616@21cn.com",
          "password": "baccbc",
          "seatNumber": 1,
          "accountType": "Netflix"
        },
        {
          "mobile": "13922118976",
          "orderCode": "164138497015",
          "startTime": 1641384976000,
          "endTime": 1649160976000,
          "account": "cpkh7421@21cn.com",
          "password": "bacdaa",
          "seatNumber": 6,
          "accountType": "Disney+"
        }
      ]
    },
    {
      "phoneNumber": "17633221876",
      "orderList": [
        {
          "mobile": "17633221876",
          "orderCode": "164145900081",
          "startTime": 1641459006000,
          "endTime": 1646556606000,
          "account": "liyanggui4407z@163.com",
          "password": "3p3s9f",
          "seatNumber": 4,
          "accountType": "Netflix"
        }
      ]
    }
  ],
  "msg": "成功",
  "success": true
}
```