# websocket API

소개

```
Websocket API는 거래센터가 외부 개발자를 상대하여 제공하는 개발 인터페이스이다.
```

------

업그레이드 기록

| 버전        | 시간       | 설명                 | 작가     |
| --------- | -------- | ------------------ | ------ |
| v1.0.0(β) | 20180726 | 새로 만든 파일           | liyong |
| v1.0.1(β) | 20180809 | 조정host、port        | liyong |
| v1.0.2(β) | 20181107 | 신규 사용자 개인 정보 구독 기능 | liyong |

------

## 1.전면 규칙

#### 인터페이스 규칙

- 모든 인터페이스는 먼저 구독해야 한다.
- websocket방식을 채용하여 추송하다.
- 인터페이스의 통일 추송 데이터는 json격식으로 구독한다.
- 모 필드가 데이터가 없을 경우 이 필드는 데이터를 귀환하지 않는다.(만약 귀환유형이 수자조합일때 빈 수자조합을 귀환한다).
- 구독 클라이언트의 연결이 끊기면 알아서 다시 연결 책략을 제정하여 다시 연결 및 구독을 하여야 한다.
- 클라이언트는 특정된 방식으로 지정된 파라미터를 보내여 구독을 진행한다

#### 구독 파라미터 약정

##### 1.공개 시세 구독 파라미터

```
1. 서버 도메인 네임과 포트：
   host:apimqtt.coinsuper.com
   port:1883
   (주의:javascript중 host:apiwss.coinsuper.com,port:443,isSSL:true를 사용하십시오)
2. 클라이언트 ID：
   매 사용자는 자신의 클라이언트 id를 소유하고 이하의 규칙을 준수하지 않을 시 서버에서 추송한 데이터를 받을수 없을수 있다.클라이언트 ID 생성방식:md5(access_key) + md5(email) + md5(topic)
   즉:자신의 api access key와 email 아이디,구독한 완정한 topic으로 각각 32자리의 md5를 한후 배열을 진행한다
3. 구독자 아이디(userName):
   api_subscriber
4. 구독자 식별 코드(userCode):
   da65be18f44b33b69603c39fd03ddf49
5. 구독topic:
   topic=$env$subTopic
   그중$env=exchange_ha_prod_hk，$subTopic 은 아래 상세 인터페이스 정의를 참고하세요
```

##### 2.사용자 개인 데이터 구독 파라미터

```
1. 서버 도메인 네임과 포트：
   host:apimqtt.coinsuper.com
   port:1883
    (주의:javascript중 host:apiwss.coinsuper.com,port:443,isSSL:true를 사용하십시오)
2. 클라이언트 ID：
   clientId = $access_key
   (주의：1.$access_key는 사용자가 API 권한을 개통한 후에 얻은 access_key 이다；2. 동일한 clientId하나의 링크에서만 사용할 수 있으며 여러 개의 topic을 구독할 수 있다.)
3. 구독자 아이디(userName):
   userName = api_private
   (주의："api_private"는 고정 값이다)
4. 구독자 식별 번호(userCode):
   userCode=$email+","+$timeStamp+","+$sign
    (주의：$sign=md5($access_key+","+$secret_key+","+$email+","+$timeStamp)， $email은 사용자 이메일，$timeStamp는 밀리초 단위의 타임 스탬프，$secret_key는 사용자가 API 권한을 개통한 후에 얻은 secret_key를 말한다)
5. 구독topic:
   topic=$env$subTopic
   중 $env=exchange_ha_prod_hk，$subTopic아래 상세 정의 참고
```



------



## 2.상세 인터페이스 정의

### 인터페이스 목록

```
1. 시세

1.1 깊이 시세(최신 깊이도 데이터)

1.2 가격 시세(최신 주문서 데티어)

1.3 시간대 시세(최신 k라인 데이터)

1.4 실시간 거래 시세(최신 거래 성사 시세 데이터)
```

### API 인터페이스 정의

#### 1.시세

##### 1.1 깊이 시세(최신 깊이도 데이터)

 공능묘사: 

목전 깊이도 시세 데이터를 구독하다(매출과 매입을 각각 최대 50개의 수치) 

 구독topic: 

```
$env/api/ws/v1/market/depth/$topicSymbol
```

 추천 빈도: 

```
1초 1번
```

 topic 파라미터 설명: 

| 필드명         | 기입유형 | 묘사    |
| ----------- | ---- | ----- |
| topicSymbol | 필수항목 | 구독거래쌍 |

 추송 필드 설명: 

| 필드명          | 묘사                        |
| ------------ | ------------------------- |
| symbol       | 거래쌍                       |
| depthPercent | 깊이 백분비                    |
| asksMinPrice | 매출가                       |
| bidsMaxPrice | 매입가                       |
| asks         | 매출 깊이 데이터                 |
| bids         | 매입 깊이 데이터                 |
| price        | 의뢰 가격                     |
| quantity     | 수량                        |
| stepValue    | 이 입력란은 삭제됩니다. 그것을 무시하십시오. |

 topic 실례： 

```
exchange_ha_prod_hk/api/ws/v1/market/depth/BTC_USD
```

 추송 실례: 

```
{"symbol":"BTC/USD","asks":[{"price":"6681.39","quantity":"25.1470","stepValue":null},{"price":"6688.06","quantity":"50.7548","stepValue":null},{"price":"6694.74","quantity":"73.7040","stepValue":null},{"price":"6701.41","quantity":"99.5820","stepValue":null},{"price":"6708.09","quantity":"121.3416","stepValue":null},{"price":"6714.76","quantity":"146.3899","stepValue":null},{"price":"6721.44","quantity":"167.2699","stepValue":null},{"price":"6728.11","quantity":"191.5654","stepValue":null},{"price":"6734.79","quantity":"216.1048","stepValue":null},{"price":"6741.46","quantity":"241.8331","stepValue":null},{"price":"6748.14","quantity":"263.7908","stepValue":null},{"price":"6754.81","quantity":"289.2063","stepValue":null},{"price":"6761.49","quantity":"307.2237","stepValue":null},{"price":"6768.16","quantity":"327.0794","stepValue":null},{"price":"6774.84","quantity":"348.9058","stepValue":null},{"price":"6781.51","quantity":"362.0316","stepValue":null},{"price":"6788.19","quantity":"377.8478","stepValue":null},{"price":"6794.86","quantity":"390.7546","stepValue":null},{"price":"6801.53","quantity":"404.5182","stepValue":null},{"price":"6808.21","quantity":"418.8692","stepValue":null},{"price":"6814.88","quantity":"430.9434","stepValue":null},{"price":"6821.56","quantity":"444.9484","stepValue":null},{"price":"6828.23","quantity":"453.2668","stepValue":null},{"price":"6834.91","quantity":"464.4291","stepValue":null},{"price":"6841.58","quantity":"474.2563","stepValue":null},{"price":"6848.26","quantity":"483.8511","stepValue":null},{"price":"6854.93","quantity":"491.3878","stepValue":null},{"price":"6861.61","quantity":"497.8821","stepValue":null},{"price":"6868.28","quantity":"505.1597","stepValue":null},{"price":"6874.96","quantity":"509.4884","stepValue":null},{"price":"6881.63","quantity":"513.9862","stepValue":null},{"price":"6888.31","quantity":"517.1398","stepValue":null},{"price":"6894.98","quantity":"518.6871","stepValue":null},{"price":"6901.66","quantity":"520.9932","stepValue":null},{"price":"6908.33","quantity":"521.4774","stepValue":null},{"price":"6915.00","quantity":"522.2706","stepValue":null},{"price":"6921.68","quantity":"522.8107","stepValue":null},{"price":"6928.35","quantity":"522.8107","stepValue":null},{"price":"6935.03","quantity":"523.0449","stepValue":null},{"price":"6941.70","quantity":"523.5768","stepValue":null},{"price":"6948.38","quantity":"523.8180","stepValue":null},{"price":"6955.05","quantity":"524.0642","stepValue":null},{"price":"6961.73","quantity":"525.0642","stepValue":null},{"price":"6968.40","quantity":"525.0642","stepValue":null},{"price":"6975.08","quantity":"525.2080","stepValue":null},{"price":"6981.75","quantity":"525.2080","stepValue":null},{"price":"6988.43","quantity":"525.2080","stepValue":null},{"price":"6995.10","quantity":"525.2080","stepValue":null},{"price":"7001.78","quantity":"525.2080","stepValue":null},{"price":"7008.45","quantity":"525.2080","stepValue":null}],"bids":[{"price":"6674.72","quantity":"0.0000","stepValue":null},{"price":"6668.04","quantity":"0.8490","stepValue":null},{"price":"6661.37","quantity":"0.8490","stepValue":null},{"price":"6654.69","quantity":"0.8490","stepValue":null},{"price":"6648.02","quantity":"0.8490","stepValue":null},{"price":"6641.34","quantity":"0.8490","stepValue":null},{"price":"6634.67","quantity":"0.8490","stepValue":null},{"price":"6627.99","quantity":"0.8490","stepValue":null},{"price":"6621.32","quantity":"0.8490","stepValue":null},{"price":"6614.64","quantity":"2.1055","stepValue":null},{"price":"6607.97","quantity":"4.7561","stepValue":null},{"price":"6601.29","quantity":"8.1367","stepValue":null},{"price":"6594.62","quantity":"11.8820","stepValue":null},{"price":"6587.94","quantity":"14.1855","stepValue":null},{"price":"6581.27","quantity":"16.6696","stepValue":null},{"price":"6574.59","quantity":"17.3605","stepValue":null},{"price":"6567.92","quantity":"19.0313","stepValue":null},{"price":"6561.24","quantity":"19.9267","stepValue":null},{"price":"6554.57","quantity":"20.2487","stepValue":null},{"price":"6547.90","quantity":"21.0806","stepValue":null},{"price":"6541.22","quantity":"21.6186","stepValue":null},{"price":"6534.55","quantity":"21.6903","stepValue":null},{"price":"6527.87","quantity":"21.6903","stepValue":null},{"price":"6521.20","quantity":"21.7744","stepValue":null},{"price":"6514.52","quantity":"21.7744","stepValue":null},{"price":"6507.85","quantity":"21.8855","stepValue":null},{"price":"6501.17","quantity":"22.0919","stepValue":null},{"price":"6494.50","quantity":"27.4866","stepValue":null},{"price":"6487.82","quantity":"33.9069","stepValue":null},{"price":"6481.15","quantity":"41.4284","stepValue":null},{"price":"6474.47","quantity":"47.8954","stepValue":null},{"price":"6467.80","quantity":"53.0933","stepValue":null},{"price":"6461.12","quantity":"64.5647","stepValue":null},{"price":"6454.45","quantity":"74.4489","stepValue":null},{"price":"6447.77","quantity":"87.5970","stepValue":null},{"price":"6441.10","quantity":"98.2651","stepValue":null},{"price":"6434.43","quantity":"107.6162","stepValue":null},{"price":"6427.75","quantity":"116.6642","stepValue":null},{"price":"6421.08","quantity":"125.1862","stepValue":null},{"price":"6414.40","quantity":"135.8994","stepValue":null},{"price":"6407.73","quantity":"140.7876","stepValue":null},{"price":"6401.05","quantity":"148.7841","stepValue":null},{"price":"6394.38","quantity":"155.9597","stepValue":null},{"price":"6387.70","quantity":"161.8693","stepValue":null},{"price":"6381.03","quantity":"165.4503","stepValue":null},{"price":"6374.35","quantity":"169.8934","stepValue":null},{"price":"6367.68","quantity":"173.5712","stepValue":null},{"price":"6361.00","quantity":"176.1769","stepValue":null},{"price":"6354.33","quantity":"179.1493","stepValue":null},{"price":"6347.65","quantity":"181.3822","stepValue":null}],"depthPercent":"0.01","asksMinPrice":"6674.89","bidsMaxPrice":"6674.56"}
```

------

##### 1.2 가격시세(최신 주문서 데이터)

공능묘사: 

 목전 주문서 시세 데이터를 구독하다(매출과 매입은 매번 최대로 15개이다)

 구독topic: 

```
$env/api/ws/v1/market/orderBook/$topicSymbol/$step
```

  추송빈도：

```
매 1-2초에 한번(클라이언트 인터넷 상태에 따라 클라이언트에서 받는 시간이 다를수 있다)
```

 topic 파라미터 설명: 

| 필드명         | 기입유형 | 묘사                                       |
| ----------- | ---- | ---------------------------------------- |
| topicSymbol | 필수항목 | 구독거래쌍                                    |
| step        | 필수항목 | 취합깊이(거래쌍 가격책정이 법정 지폐일경우 step의 선택가능 수치는 1.0,0.1,0.01;거래쌍 가격책정이 법정 화폐가 아닐경우 step의 선택가능 수치는 0.0001,이다) |

 추송 필드 설명: 

| 필드명        | 묘사                                       |
| ---------- | ---------------------------------------- |
| symbol     | 거래쌍                                      |
| step       | 깊이                                       |
| timestamp  | 타임스탬프(밀리 초수)                             |
| limitSize  | 주문서 최대 추송수                               |
| asks       | 매출 깊이 데이터                                |
| bids       | 매입 깊이 데이터                                |
| limitPrice | 의뢰가격,주의:화폐-화폐 거래는 정확도가 소수점 뒤 8자리이고 법정지폐의 정확도는 소주점뒤 2자리이다 |
| quantity   | 수량, 주의: 정확도는 소수점 뒤 4자리이다                 |
| amount     | 이 입력란은 삭제됩니다. 그것을 무시하십시오.                |

 topic사례： 

```
exchange_ha_prod_hk/api/ws/v1/market/orderBook/BTC_USD/0.01
```

 추송 사례: 

```
{"asks":[{"amount":"349.76","limitPrice":"6674.89","quantity":"0.0524"},{"amount":"1601.32","limitPrice":"6674.96","quantity":"0.2399"},{"amount":"1744.18","limitPrice":"6675.02","quantity":"0.2613"},{"amount":"3495.73","limitPrice":"6675.08","quantity":"0.5237"},{"amount":"1987.85","limitPrice":"6675.13","quantity":"0.2978"},{"amount":"1614.04","limitPrice":"6675.14","quantity":"0.2418"},{"amount":"556.03","limitPrice":"6675.15","quantity":"0.0833"},{"amount":"3542.57","limitPrice":"6675.29","quantity":"0.5307"},{"amount":"1948.53","limitPrice":"6675.34","quantity":"0.2919"},{"amount":"1073.40","limitPrice":"6675.39","quantity":"0.1608"},{"amount":"1230.94","limitPrice":"6675.40","quantity":"0.1844"},{"amount":"1293.70","limitPrice":"6675.47","quantity":"0.1938"},{"amount":"1696.24","limitPrice":"6675.50","quantity":"0.2541"},{"amount":"1169.55","limitPrice":"6675.52","quantity":"0.1752"},{"amount":"658.87","limitPrice":"6675.55","quantity":"0.0987"}],"bids":[{"amount":"5666.70","limitPrice":"6674.56","quantity":"0.8490"},{"amount":"817.97","limitPrice":"6617.89","quantity":"0.1236"},{"amount":"336.18","limitPrice":"6617.84","quantity":"0.0508"},{"amount":"1715.64","limitPrice":"6616.43","quantity":"0.2593"},{"amount":"1926.69","limitPrice":"6616.40","quantity":"0.2912"},{"amount":"1663.90","limitPrice":"6615.92","quantity":"0.2515"},{"amount":"1404.30","limitPrice":"6614.73","quantity":"0.2123"},{"amount":"448.47","limitPrice":"6614.69","quantity":"0.0678"},{"amount":"1738.04","limitPrice":"6613.57","quantity":"0.2628"},{"amount":"945.71","limitPrice":"6613.39","quantity":"0.1430"},{"amount":"1605.04","limitPrice":"6613.28","quantity":"0.2427"},{"amount":"942.30","limitPrice":"6612.69","quantity":"0.1425"},{"amount":"1768.89","limitPrice":"6612.68","quantity":"0.2675"},{"amount":"840.35","limitPrice":"6611.76","quantity":"0.1271"},{"amount":"1350.11","limitPrice":"6611.72","quantity":"0.2042"}],"limitSize":15,"step":"0.01","symbol":"BTC/USD","timestamp":1532686075803}
```

------

##### 1.3 시간대 시세(최신 k 라인 데이터)

공능묘사: 

K선 주기에 따라K선 시세데이터를 획득하다(매번 주 데이터 한개 푸시하다)

 구독topic: 

```
$env/api/ws/v1/market/kline/$topicSymbol/$range
```

 추송빈도: 

```
매 1-2초에 한번(클라이언트 인터넷 상태에 따라 클라이언트에서 받는 시간이 다를수 있다)
```

 요구 파라미터: 

| 필드명         | 기입유형 | 묘사                                       |
| ----------- | ---- | ---------------------------------------- |
| topicSymbol | 필수항목 | 구독거래쌍                                    |
| range       | 필수항목 | K 라인 주기( 1분:60000，5분:300000，15분:900000，30분:1800000，1 시간:3600000，2 시간:7200000，4 시간:14400000，6 시간:21600000，12 시간:43200000，1 하루:86400000，1 주일:604800000) |

 응답 파라미터: 

| 필드명       | 묘사           |
| --------- | ------------ |
| symbol    | 거래쌍          |
| range     | K 라인 주기      |
| timestamp | 타임스탬프(밀리 초수) |
| quantity  | 거래량          |
| max       | 최고가          |
| min       | 최저가          |
| first     | 개장 가격        |
| last      | 파장 가격        |

 topic사례： 

```
exchange_ha_prod_hk/api/ws/v1/market/kline/BTC_USD/60000
```

 추송 사례: 

```
{"symbol":"BTC/USD","first":"6616.40","last":"6616.45","max":"6616.48","min":"6616.40","quantity":"31.76239814","timestamp":1532686140000}
```

------

##### 1.4 실시간 거래성사 시세(최신 거래 성사 시세 데이터) 

 공능묘사: 

 최신 거래 성사 시세 데이터(매번 최대로 50개를 추송할수있다)

 구독topic: 

```
$env/api/ws/v1/market/tickers/$topicSymbol
```

 추송빈도: 

```
매 1-2초에 한번(클라이언트 인터넷 상태에 따라 클라이언트에서 받는 시간이 다를수 있다)
```

 요구 파라미터: 

| 필드명         | 기입유형 | 묘사    |
| ----------- | ---- | ----- |
| topicSymbol | 필수항목 | 구독거래쌍 |

 응답 파라미터: 

| 필드명       | 묘사                  |
| --------- | ------------------- |
| symbol    | 거래쌍                 |
| timestamp | 거래시간(타임스탬프)         |
| quantity  | 거래 수량               |
| price     | 거래 가격               |
| action    | 거래유형 BUY-사다,SELL-팔다 |

 요구사례： 

```
exchange_ha_prod_hk/api/ws/v1/market/tickers/BTC_USD
```

 추송 사례: 

```
[{"symbol":"BTC/USD","price":"6089.34","quantity":"0.4337","action":"BUY","timestamp":1532623321348},{"symbol":"BTC/USD","price":"6088.84","quantity":"0.0010","action":"BUY","timestamp":1532607467417},{"symbol":"BTC/USD","price":"6088.84","quantity":"0.2197","action":"SELL","timestamp":1532606712073},{"symbol":"BTC/USD","price":"6311.06","quantity":"0.1760","action":"BUY","timestamp":1532590562930},{"symbol":"BTC/USD","price":"6311.06","quantity":"0.0010","action":"SELL","timestamp":1532590547420},{"symbol":"BTC/USD","price":"6311.50","quantity":"0.8951","action":"SELL","timestamp":1532587958810},{"symbol":"BTC/USD","price":"6314.70","quantity":"0.0158","action":"SELL","timestamp":1532398791628},{"symbol":"BTC/USD","price":"6674.89","quantity":"0.0008","action":"SELL","timestamp":1532090050033},{"symbol":"BTC/USD","price":"6674.89","quantity":"0.0801","action":"SELL","timestamp":1531987659236},{"symbol":"BTC/USD","price":"6674.87","quantity":"0.2954","action":"SELL","timestamp":1531987655248},{"symbol":"BTC/USD","price":"6674.85","quantity":"0.1632","action":"SELL","timestamp":1531987653252},{"symbol":"BTC/USD","price":"6674.83","quantity":"0.1153","action":"SELL","timestamp":1531987651953},{"symbol":"BTC/USD","price":"6674.80","quantity":"0.2112","action":"SELL","timestamp":1531987651001},{"symbol":"BTC/USD","price":"6674.74","quantity":"0.2580","action":"SELL","timestamp":1531987646413},{"symbol":"BTC/USD","price":"6674.72","quantity":"0.1417","action":"SELL","timestamp":1531987643644},{"symbol":"BTC/USD","price":"6674.67","quantity":"0.2332","action":"SELL","timestamp":1531987642840},{"symbol":"BTC/USD","price":"6674.61","quantity":"0.1909","action":"BUY","timestamp":1531987599048},{"symbol":"BTC/USD","price":"6674.56","quantity":"0.1510","action":"BUY","timestamp":1531987571826},{"symbol":"BTC/USD","price":"6674.56","quantity":"0.0946","action":"BUY","timestamp":1531118165770},{"symbol":"BTC/USD","price":"6674.49","quantity":"0.1612","action":"BUY","timestamp":1531118165685}]
```

#### 2.사용자 개인 데이터

##### 2.1 사용자 계정 자산 변경

 기능 설명: 

계좌 변경 후의 자산 데이터 구독하기. 자산 관련 정보의 안전을 위해 자산 변동 푸시 인터페이스는 공식 API기술팀에 신청하고  통과되어야 정상 이용 가능합니다.( 주의: 해당 topic의 푸시 데이터는 누락되거나 중복 푸시 될 수 있습니다. )

 구독topic: 

```
$env/api/ws/personal/v1/asset/change/$email
```

 요청 파라미터: 

| 필드 네임 | 기입 유형 | 설명      |
| ----- | ----- | ------- |
| email | 필수 기입 | 사용자 이메일 |

 응답 파라미터: 

| 필드 네임     | 설명      |
| --------- | ------- |
| userNo    | 사용자 번호  |
| email     | 이메일     |
| total     | 잔액      |
| available | 가용 잔액   |
| currency  | 자산 이름   |
| utcUpdate | 업데이트 시간 |
| timestamp | 조회 시간   |

 예시 요청： 

```
exchange_ha_prod_hk/api/ws/personal/v1/asset/change/demouser@demo.domain
```

 알림 예시: 

```
{"asset":[{"available":0.738763122563248000000000000000,"currency":"BTC","total":1.306763122563248000000000000000,"utcUpdate":1542786801575},{"available":3226.058257880000000000000000000000,"currency":"USD","total":3226.058257880000000000000000000000,"utcUpdate":1542786801518}],"email":"demouser@demo.domain","timestamp":1542786802283,"userNo":"1600000000000000000"}
```

##### 2.2 주문 상태 변경

 기능 설명: 

사용자의 주문 상태 변경 데이터 구독 (현재 새 주문 및 취소 두 가지 상태 알림만 지원. 주의: 해당 topic의 푸시 데이터는 누락되거나 중복 푸시 될 수 있습니다. ）

 구독topic: 

```
$env/ws/personal/v1/order/change/$email
```

 요청 파라미터: 

| 필드 네임 | 기입 유형 | 설명     |
| ----- | ----- | ------ |
| email | 필수 기입 | 사용자 이메 |

 응답 파라미터: 

| 필드 네임             | 설명                           |
| ----------------- | ---------------------------- |
| symbol            | 거래 페어                        |
| orderNo           | 주문 번호                        |
| quantity          | 주문 수량                        |
| quantityRemaining | 남은 수량                        |
| priceLimit        | 주문 가격                        |
| action            | 거래 유형 BUY-매수, SELL-매도        |
| priceAverage      | 평균 거래 가격                     |
| amount            | 주문 금액                        |
| amountRemaining   | 남은 금액                        |
| fee               | 수수료                          |
| state             | 주문 상태  NEW:새 주문，CANCEL: 취소 됨 |
| utcCreate         | 시간을 창조하다                     |
| utcUpdate         | 업데이트 시간                      |

 예시 요청： 

```
exchange_ha_prod_hk/ws/personal/v1/order/change/demouser@demo.domain
```

 알림 예시: 

```
{"action":"SELL","amount":"0.00000000","amountRemaining":"0.00000000","fee":"0.00004200","orderNo":"1616391691960328193","orderType":"MKT","priceAverage":"1234.56000000","priceLimit":"1234.56000000","quantity":"100.00000000","quantityRemaining":"99.97894000","state":"CANCEL","symbol":"ETC/BTC","utcCreate":"1541511242411","utcUpdate":"1541511806925"}
```

##### 2.3 성사된 거래 내역

 기능 설명: 

사용자의 성사된 거래 내역 구독( 주의: 해당 topic의 푸시 데이터는 누락되거나 중복 푸시 될 수 있습니다. )

 구독topic: 

```
$env/ws/personal/v1/trade/change/$email
```

 요청 파라미터: 

| 필드 네임 | 기입 유형 | 설명      |
| ----- | ----- | ------- |
| email | 필수 기입 | 사용자 이메일 |

 응답 파라미터: 

| 필드 네임     | 설명                            |
| --------- | ----------------------------- |
| dealNo    | 거래 번호                         |
| orderNo   | 주문 번호                         |
| orderType | 거래 유형 MKT-시장가，LMT-제한 가격       |
| symbol    | 거래 페어                         |
| matchType | 매치 유형：MAKER-피동 매치，TAKER-능동 매치 |
| utcDeal   | 거래 타임 스탬프 (밀리 초)              |
| quantity  | 거래 수량                         |
| price     | 거래 가격                         |
| action    | 거래 유형 BUY-매수, SELL-매도         |

 예시 요청： 

```
exchange_ha_prod_hk/ws/personal/v1/trade/change/demouser@demo.domain
```

 알림 예시: 

```
{"action":"BUY","dealNo":"1616392748072460289","matchType":"TAKER","orderNo":"1616392747273428993","orderType":"MKT","price":"1234.56000000","quantity":"0.00081000","symbol":"ETC/BTC","utcDeal":"1541512249094"}
```



------

## 저희를 연락하십시오

```
도움이 필요하시면 아래의 api문제교류 동아리를 가입하세요(가입시 비고란에 api+coinsuper아이디를 입력하세요)：
1.QQ동아리：472488338 
2.Telegram 전문 동아리：https://t.me/joinchat/HEgiSxBKVx6nwQ33otJ3Zg
```

