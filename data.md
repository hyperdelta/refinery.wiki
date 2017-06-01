```javascript
{
  "bodyData": {
    //사용자 id 또는 Key
    "_userId": "사용자 ID ",
    //집계 시간 간격 - 초단위로 하자 / int(second)
    "interval": 10,
    //사용자가 보고싶은 값 , 집계하고 싶은 통계 (default: sum)
    // sum , avg , max , min , median, count, groupBy

    "select": [

      {
        "column": "PaymentAmount",
        "operation": "sum",
        "as": "PaymentAmountSum"
      },
      {
        "column": "ItemNo",
        "operation": "count",
        "as": "ItemNoCount"
      }

    ],
    //filter 조건
    //( & ,|| and/or + 계산 not/equal/gte/gt/lte/lt/match)
    //where에는 and 또는 or만 있을 예정
    //and 와 or 두개가 동싱에 있는건 좀 말이 안 됨
    //Where -> And | Or | T 
    //  And -> [ Where... ]   // Where List 
    //   Or -> [ Where... ]   // Where List 
    //    T -> { "column": "", "operation": "", "value" : "" } 
    "where": {
      "and": [
        {
          "column": "ItemNo",
          "operation": "equal",
          "value": "1234567"
        },
        {
          "column": "PaymentAmount",
          "operation": "gte", // gte,gt,lte,lt,equal,not
          "value": "10000"
        },
        {
          "column": "ShippingAddress",
          "operation": "match", // gte,gt,lte,lt,equal,not
          "value": "서울시"
        }

      ],
      "or": null
    },
    //group By
    "groupBy": [
      {
        "column": "ShippingAddress",
        "depth": 2  // "서울 강남구" <- space로 split 했을때 앞에 2개 
      }
    ]

  },

  // 디비 쌓기 및 조회용
  "rethinkdata":{
    //Primary key
    "_id": "row key",
    //사용자 id
    "_userId": "사용자 ID ",
    //사용자가 입력한 interval
    "interval": "5",
    //interval의 시작시간-종료시간
    "starttime": "2017-04-06 12:56:00",
    "endtime": "2017-04-06 12:56:05",
    "groupBy": ["ShippingAddress"], //groupby 없을 경우 빈 array 

    //interval 내 집계 값
    //bodydata의 사용자 입력값에 value를 추가하여 던져줌
    "Data": [
      {
        "group": ["서울시 강남구"],
        "stat": [
          {
            "column": "PaymentAmount",
            "operation": "sum",
            "value" : 12348579400
          },
          {
            "column": "ItemNo",
            "operation": "count",
            "value" : 4038
          }
        ]
      },
      {
        "group": ["서울시 서초구"],
        "stat": [
          {
            "column": "PaymentAmount",
            "operation": "sum",
            "value" : 12348579400
          },
          {
            "column": "ItemNo",
            "operation": "count",
            "value" : 4038
          }
        ]
      }
    ],

    //또는
    "Data_": [
      {
        "group": null,
        "stat": [
          {
            "column": "PaymentAmount",
            "operation": "sum",
            "value" : 12348579400
          },
          {
            "column": "ItemNo",
            "operation": "count",
            "value" : 4038
          }
        ]
      }
    ]

  }


}
```