
**url**
`/promo/query`

**input**

```js

{
    "items":[
        {
            "barcode":"5000185005895",
            "qty":2,
            "seqNo":1
        },
        {
            "barcode":"4892368653389",
            "qty":2,
            "seqNo":2
        }
    ],
    "storeID":"10",
    "memberNo":"2599030179292",
    "posNo":"99",
    "transNo":"1234",
    "languageID":7
}

```

**output**

```js

{
    "message":"处理成功",
    "data": {
        "responseCode":"BPG99",
        "storeID":"10",
        "items":[
            {
                "barcode":"5000185005895",
                "qty":2,
                "seqNo":1,
                "promotions":[]
            },

            {
                "barcode":"4892368653389",
                "qty":2,
                "seqNo":2,
                "promotions":[]
            }
        ],

        "promotions":[],
        "missedPromotions":[],
        "totalAmount":null,
        "totalDiscountAmt":null
    },
    "error_code":"2000",
    "is_success":true
}

// 成功例子
{  
   "storeID":"999",
   "responseCode":"00",
   "totalAmount":810,
   "totalDiscountAmt":190,
   "items":[
      {
         "seqNo":1,
         "barcode":"6942074242372",
         "qty":1, 
         "errorCode":"00",
         "itemCode":"100208101",
         "description":"屈臣氏多效?理牙?棒",
         "additionalInfo":"",
         "rtlPrice":1000,
         "deptDesc":"Oral",
         "subDeptDesc":"lOral Strips & S",
         "itemDiscount":190,
         "promotions":[
            {
               "promoNo":"700123481",
               "promoDesc":"SAVE 10%",
               "amountDisplayRule":"Money",
               "apportValue":100,
               "rewardType":"15",
               "rewardAmount":0
            },
            {
               "promoNo":"700123423",
               "promoDesc":"會員即享9折優惠",
               "amountDisplayRule":"Money",
               "apportValue":90,
               "rewardType":"15",
               "rewardAmount":0
            }
         ]
      },
      {
         "seqNo":2,
         "barcode":"1234567724678",
         "qty":2,
         "errorCode":"01"
      }
   ],
   "promotions":[
      {
         "promoType":"2",
         "promoNo":"700123481",
         "promoDesc":"SAVE 10%",
         "rewardType":"13",
         "apportionmentType":"1",
         "amountDisplayRule":"Money",
         "rewardAmount":100
      },
      {
         "promoType":"2",
         "promoNo":"700123423",
         "promoDesc":"會員即享9折優惠",
         "rewardType":"13",
         "apportionmentType":"1",
         "amountDisplayRule":"Money",
         "rewardAmount":90
      },
      {
         "promoType":"2",
         "promoNo":"300395",
         "promoDesc":"Double Point on Seleted Date",
         "rewardType":"19",
         "apportionmentType":"4",
         "amountDisplayRule":"Money",
         "rewardAmount":0
      }
   ],
   "missedPromotions":[
      {
         "description":"3 FOR 33% OFF MIX AND MATCH",
         "ticketLevel":"0",
         "missedPromotionItems":[
            {
               "plu":"100014207",
               "pluDesc":"佳洁士防蛀牙膏140克",
               "pluRtlPrice":550
            }
         ]
      }
   ] 
}

```

# Promotion List

**url**
`/promo/list`

**output**

```js

{
    "message":"处理成功",
    "data":{
        "promotions":[
            {
                "promoId":"163547001",
                "promoDescription": [
                    {
                        "description":"Buy 3 Save $.8",
                        "languageId":"0"
                    },

                    {
                        "description":"買3慳$.8",
                        "languageId":"7"
                    },

                    {
                        "description":"买3悭$.8",
                        "languageId":"8"
                    }
                ]
            },

            {
                "promoId":"163678001",
                "promoDescription": [
                    {
                        "description":"Buy 2 Save $5.9",
                        "languageId":"0"
                    },

                    {
                        "description":"買2慳$5.9",
                        "languageId":"7"
                    },

                    {
                        "description":"买2悭$5.9",
                        "languageId":"8"
                    }
                ]
            },

            {
                "promoId":"163696001",
                "promoDescription":[
                    {
                        "description":"Buy 2 Save $3.1",
                        "languageId":"0"
                    },

                    {
                        "description":"買2慳$3.1",
                        "languageId":"7"
                    },

                    {
                        "description":"买2悭$3.1",
                        "languageId":"8"
                    }
                ]
            },

            {
                "promoId":"21637712163",
                "promoDescription":[
                    {
                        "description":"Buy 2 Save $21",
                        "languageId":"0"
                    },

                    {
                        "description":"買2慳$21",
                        "languageId":"7"
                    },

                    {
                        "description":"买2悭$21",
                        "languageId":"8"
                    }
                ]
            }
        ]
    },
    "error_code":"2000",
    "is_success":true
}


```
