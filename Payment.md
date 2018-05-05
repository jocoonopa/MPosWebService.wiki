## link

**url**
`/payment/wirecard/link`

**input**

```js

{
    "orderID":163200000001,
    "saveBy":"WebSite",
    "redirectUrl":"http://localhost:8080/payment/payServlet2",
    "amt":"5.01"
}

```

**output**

```js

{
    "message":"处理成功",
    "data":"<script language=\"javascript\">window.onload=function(){document.pay_form.submit();}</script>\n<form id=\"pay_form\" name=\"pay_form\" action=\"https://test.wirecard.com.sg/engine/hpp/\" method=\"post\">\n<input type=\"hidden\" name=\"redirect_url\" id=\"redirect_url\" value=\"http://localhost:8080/payment/payServlet2\">\n<input type=\"hidden\" name=\"merchant_account_id\" id=\"merchant_account_id\" value=\"92ae4548-354f-4d73-b46a-59458dd1ef6c\">\n<input type=\"hidden\" name=\"ip_address\" id=\"ip_address\" value=\"\">\n<input type=\"hidden\" name=\"request_id\" id=\"request_id\" value=\"PWC15234171829615689\">\n<input type=\"hidden\" name=\"requested_amount_currency\" id=\"requested_amount_currency\" value=\"HKD\">\n<input type=\"hidden\" name=\"requested_amount\" id=\"requested_amount\" value=\"5.01\">\n<input type=\"hidden\" name=\"request_signature\" id=\"request_signature\" value=\"f6939b666e7181ee32b1ec16e37404993e6431f7d34ee1f2f2ec54c457e2640a\">\n<input type=\"hidden\" name=\"transaction_type\" id=\"transaction_type\" value=\"purchase\">\n<input type=\"hidden\" name=\"request_time_stamp\" id=\"request_time_stamp\" value=\"20180411032622\">\n<input type=\"hidden\" name=\"locale\" id=\"locale\" value=\"en\">\n<input type=\"hidden\" name=\"transaction_id\" id=\"transaction_id\" value=\"72f36024-38e1-4631-9a34-4ba4e2e575ae\">\n</form>\n",
    "error_code":"2000",
    "is_success":true
}

```


## Payment feedback

**url**
`/payment/wirecard/feedback`

**input**

```js

transaction_type=purchase
&status_code_1=201.0000
&status_severity_1=information
&completion_time_stamp=20180404022950
&status_code_2=500.1999
&status_severity_2=error
&status_code_3=999.9999
&status_severity_3=error
&transaction_state=failed
&token_id=4119841438560001
&merchant_account_id=92ae4548-354f-4d73-b46a-59458dd1ef6c
&first_name=test
&requested_amount_currency=HKD
&status_description_1=3d-acquirer:The resource was successfully created.
&masked_account_number=400555******0001
&status_description_2=3d-acquirer:The acquirer returned an unknown response.  Contact Technical Support.  
&status_description_3=System error
&browser_hostname=192.168.10.20
&provider_status_code_2=
&provider_status_code_1=
&browser_os=Windows 7
&response_signature=49ea944e8912f9127983703e77ac71bfacf76ee57dc0014ac0f49fc719898c16
&group_transaction_id=9a7faae1-e5f0-41df-a131-9b7769cba18d
&browser_ip_address=192.168.10.20
&provider_account_id=20150902005
&response_signature_v2=SFMyNTYKdHJhbnNhY3Rpb25faWQ9MDI4ODY0NjgtZTkyNC00ODAwLTkwOTYtNWY0NmIwNWE4ZTFkCmNvbXBsZXRpb25fdGltZXN0YW1wPTIwMTgwNDA0MDIyOTUwCm1hc2tlZF9hY2NvdW50X251bWJlcj00MDA1NTUqKioqKiowMDAxCnRva2VuX2lkPTQxMTk4NDE0Mzg1NjAwMDEKYXV0aG9yaXphdGlvbl9jb2RlPQptZXJjaGFudF9hY2NvdW50X2lkPTkyYWU0NTQ4LTM1NGYtNGQ3My1iNDZhLTU5NDU4ZGQxZWY2Ywp0cmFuc2FjdGlvbl9zdGF0ZT1mYWlsZWQKaXBfYWRkcmVzcz0KdHJhbnNhY3Rpb25fdHlwZT1wdXJjaGFzZQpyZXF1ZXN0X2lkPVBXQzE1MjI4MDg4Nzc5NDMyNTEK.s5r1U/nblIBM5CP2jOPVEB0SW6XfJRGIL+kM/iO33iQ=
&provider_status_description_1=
&transaction_id=02886468-e924-4800-9096-5f46b05a8e1d
&provider_status_code_3=
&provider_status_description_2=
&browser_version=65.0.3325.181
&provider_status_description_3=
&ip_address=&request_id=PWC1522808877943251
&provider_transaction_reference_id=
&requested_amount=5.01
&provider_transaction_id_3=
&provider_transaction_id_1=
&provider_transaction_id_2=
&last_name=test
&merchant_account_resolver_category=
&authorization_code=
&save_by=web

```

**output**

```js

{
    "message":"处理成功",
    "data":"201.0000",
    "error_code":"2000",
    "is_success":true
}

```