# 등록 API 

## POST /_register

### Request 

```json
{
	"interval": 10,
        "_userId": "사용자 ID ",
	"select": [
	{
		"column": "member_id",
		"operation": "count",
		"as": "member_id_count"
	}
	],
	"where": {
		"and": [
		{
			"column": "payload.body.paymentData.NewSmilePay.TotalMoney",
			"operation": "gte",
			"value": "10000"
		},
		{
			"column": "payload.body.paymentData.NewSmilePay.TotalMoney",
			"operation": "lte",
			"value": "100000"
		}
		],
		"or": null
	},
	"groupBy": [
	{
		"column": "payload.body.shippingAddressList.[0].DeliveryAddr1",
		"depth": 2
	}
	]
}
```

### Response

```json
{
 "result" : "success", 
 "message" : "message, if fail", 
 "endpoint" : "rethinkdb endpoint",  /// 이건 형식이 약간 바뀔수 있음 
 "id" : "_id" /// close 할때 이걸 넘겨야 함 
}

```

# 종료 API
## POST /_close/{id}

### Response 
```json
{
 "result" : "success", 
 "message" : "message, if fail"
}

```