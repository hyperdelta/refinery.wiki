# 결과 json
```json
{
 "ShippingAddress" : "서울 강동구",
 "DeliveryZipCode" : "134-770",
 "IsSmilebox" : "false",
 "SmileboxBranchNo" : "",
 "MediumMethodCode" : "200000036",
 "SmallMethodCode" : "300000240",
 "AuthPayPrice" : 19600
}
```


# 데이터 탐구 내용

payload -> body 여기에 데이터가 있음


// 결제금액

paymentData -> PaymentBase -> AuthPayPrice // 19600




// 결제수단

paymentData -> PaymentBase -> MediumMethodCode // 200000036

paymentData -> PaymentBase -> SmallMethodCode // 300000240




// 2개 이상이면 복수 배송지라 모으면 안됨


// 배송 주소 2는 상세주소라 안써도 될듯

shippingAddressList[] -> DeliveryAddr1 // 2글자 까지만 끊어서 쓰장

shippingAddressList[] -> DeliveryAddr2 // 상세 주소 버려도 됨




// 우편번호 2개로 나뉘어서 옴

shippingAddressList[] -> DeliveryZipCode1 // 123

shippingAddressList[] -> DeliveryZipCode2 // 456




// 스마일박스 정보

shippingAddressList[] -> IsSmilebox // false

shippingAddressList[] -> SmileboxBranchNo // 0.0 ?!?!?!?!! float??

