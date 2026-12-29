#### 1계층(물리)
비트(0과 1)를 **전기, 빛, 전파 신호로 바꿔** 케이블이나 공기를 통해 실제로 보내는 계층

- **역할**: 신호 변환, 케이블과 커넥터 규격 정하기, 전송 속도와 타이밍 맞추기(동기화)
- **데이터 단위**: 비트
- **특징**: 주소나 데이터의 내용은 보지 않고, 신호만 그대로 전달한다

##### 신호가 약해지고 깨지는 이유

| 원인 | 설명 | 해결 방법 |
|:----:|:-----|:----------|
| **감쇠**(Attenuation) | 멀리 갈수록 신호가 약해진다 | 최대 길이를 지키고, 더 멀면 리피터나 스위치를 둔다 |
| **잡음**(Noise) | 모터나 형광등 같은 주변 전자기기의 간섭이 섞인다 | 감싼 케이블(STP)이나 광케이블을 쓴다 |
| **혼선**(Crosstalk) | 옆 전선의 신호가 넘어온다 | 전선을 두 가닥씩 꼬아서 만든다 |

##### 주요 장비
- **리피터**: 멀리 오면서 약해진 신호를 **원래 모양으로 되살려** 다시 보낸다. 그만큼 더 먼 곳까지 보낼 수 있다

<img src="images/physical/repeater.svg" alt="리피터 동작" width="520">

- **허브**: 한 포트로 받은 신호를 나머지 **모든 포트에 그대로** 내보낸다 (포트가 여러 개인 리피터, 반이중 방식). 요즘은 스위치가 대신한다

<img src="images/physical/hub.jpg" alt="이더넷 허브" width="360">

<img src="images/physical/hub-flow.svg" alt="허브가 신호를 모든 포트로 내보내는 과정" width="860">

- **NIC**(랜카드): 장치를 케이블이나 무선에 연결하는 부품 (케이블을 꽂는 포트는 1계층, MAC 주소와 프레임 처리는 2계층)

<img src="images/physical/nic.jpg" alt="랜카드(NIC)" width="360">

<sub>사진 출처: Wikimedia Commons — 허브 [Netgear DS108 Hub](https://commons.wikimedia.org/wiki/File:Netgear_DS108_Hub.jpg) (www.heimnetzwerke.net, CC BY 4.0), 랜카드 [Intel PRO-1000 GT PCI NIC](https://commons.wikimedia.org/wiki/File:Intel_PRO-1000_GT_PCI_NIC.jpg) (ktims, 퍼블릭 도메인)</sub>


##### 전송 매체
신호가 지나가는 길. 케이블(유선)과 전파(무선)가 있다

| UTP | 동축 케이블 | 광케이블 |
|:---:|:-----------:|:--------:|
| <img src="images/physical/utp.jpg" alt="두 가닥씩 꼬인 UTP 케이블" width="250"> | <img src="images/physical/coaxial.jpg" alt="속이 보이는 동축 케이블" width="250"> | <img src="images/physical/fiber-lc.jpg" alt="LC 커넥터가 달린 광케이블" width="250"> |
| 구리선을 두 가닥씩 꼬았다 | 가운데 구리선을 그물 모양 금속이 감싼다 | 머리카락처럼 가는 유리 심으로 빛이 지나간다 |

| 구분 | 종류 | 특징 |
|:----:|:-----|:-----|
| 유선 | **UTP**, STP | 두 가닥씩 꼰 구리선(트위스트 페어), 사무실 LAN에서 가장 많이 사용 |
| 유선 | **동축 케이블** | 초기 이더넷(Bus), 케이블 TV |
| 유선 | **광케이블** | 빛으로 전송, 고속·장거리, 전자기 간섭 없음 |
| 무선 | **Wi-Fi**, 블루투스, 이동통신 | 전파 사용, 케이블이 필요 없음 |

- **UTP**(Unshielded Twisted Pair): 감싸는 금속 막이 **없는** 케이블. 싸고 다루기 쉽다
- **STP**(Shielded Twisted Pair): 금속 막으로 **감싸서**(차폐) 전자기 간섭에 강하다. 2계층의 스패닝 트리 프로토콜(STP)과는 이름만 같다

###### UTP 카테고리
숫자가 클수록 빠르다. 최대 길이는 **100m**이고, 더 멀리 보내려면 중간에 리피터나 스위치를 둔다

| 규격 | 최대 속도 | 비고 |
|:----:|:---------:|:-----|
| Cat5 | 100Mbps | 구형 |
| Cat5e | 1Gbps | 가장 흔함 |
| Cat6 | 1Gbps | 10Gbps는 약 55m까지 |
| Cat6a | 10Gbps | 100m까지 |
| Cat8 | 40Gbps | 30m까지, 데이터센터용 |

###### 광케이블 종류
**코어**(빛이 지나가는 가운데 유리 심)의 굵기에 따라 나뉜다

| 구분 | 단일 모드(SMF) | 다중 모드(MMF) |
|:----:|:---------------|:---------------|
| 코어 | 가늘다 (약 9µm) | 굵다 (50/62.5µm) |
| 빛의 길 | 한 길로만 곧게 간다 → 신호가 잘 퍼지지 않는다 | 여러 길로 반사되며 간다 → 멀리 가면 신호가 퍼진다 |
| 광원 | 레이저 | LED, VCSEL(값싼 소형 레이저) |
| 거리 | 수십 km | 수백 m |
| 용도 | 장거리, 건물 간, WAN | 건물 내부 |

###### 이더넷 규격 이름 읽는 법
`1000BASE-T`는 **1000**(1000Mbps) + **BASE**(디지털 신호를 그대로 보냄) + **T**(트위스트 페어)라는 뜻이다

| 이름 | 속도 | 매체 |
|:----:|:----:|:-----|
| `100BASE-TX` | 100Mbps | UTP |
| `1000BASE-T` | 1Gbps | UTP (Cat5e 이상) |
| `1000BASE-SX` | 1Gbps | 다중 모드 광케이블 |
| `1000BASE-LX` | 1Gbps | 단일 모드 광케이블 (장거리) |
| `10GBASE-T` | 10Gbps | UTP (Cat6a) |

##### 커넥터

| RJ-45 (UTP) | ST와 SC (광케이블) |
|:-----------:|:------------------:|
| <img src="images/physical/rj45.jpg" alt="RJ-45 커넥터" width="250"> | <img src="images/physical/fiber-st-sc.jpg" alt="왼쪽은 ST, 오른쪽은 SC 커넥터" width="440"> |
| 금색 접점 8개가 구리선 8가닥과 닿는다 | 왼쪽의 둥근 것이 ST, 오른쪽의 네모난 것이 SC |

| 커넥터 | 용도 |
|:------:|:-----|
| **RJ-45** | UTP(이더넷) |
| RJ-11 | 전화선 |
| BNC | 동축 케이블 |
| SC, LC, ST | 광케이블 (요즘은 작은 LC가 많음, 위의 광케이블 사진) |

<sub>사진 출처: Wikimedia Commons — UTP [CAT6 twisted pair](https://commons.wikimedia.org/wiki/File:CAT6_twisted_pair.JPG) (Agott, CC BY-SA 3.0), 동축 케이블 [Coaxial cable braided wire](https://commons.wikimedia.org/wiki/File:Coaxial_cable_braided_wire.jpg) (Wtshymanski, CC BY-SA 4.0), 광케이블 [LC Duplex - 1](https://commons.wikimedia.org/wiki/File:LC_Duplex_-_1.JPG) (Christophe.Finot, CC BY-SA 3.0), RJ-45 [CAT5e-RJ45](https://commons.wikimedia.org/wiki/File:CAT5e-RJ45.jpg) (Justin, CC BY 2.0), ST와 SC [St-sc-fiber-connectors](https://commons.wikimedia.org/wiki/File:St-sc-fiber-connectors.jpg) (Poil, CC BY-SA 3.0). 모두 크기만 줄였다</sub>

##### UTP 케이블 결선
RJ-45 커넥터에 8가닥을 꽂는 순서는 **T568A**와 **T568B** 두 가지이다

<img src="images/physical/t568.svg" alt="T568A와 T568B의 색 순서" width="860">

- 10/100Mbps 이더넷은 1·2번(송신)과 3·6번(수신) 4가닥만 쓰고, 1Gbps부터는 **8가닥을 모두** 쓴다

| 종류 | 결선 | 연결 대상 | 예시 |
|:----:|:-----|:----------|:-----|
| **다이렉트**<br>(스트레이트 스루) | 양쪽을 같은 규격으로 만듦 (B-B) | **서로 다른 종류**의 장치 | PC-스위치, 스위치-라우터 |
| **크로스오버** | 한쪽은 A, 다른 쪽은 B로 만듦 (송신·수신이 엇갈림) | **같은 종류**의 장치 | PC-PC, 스위치-스위치 |
| **롤오버** | 한쪽의 핀 순서를 완전히 뒤집음 (1번이 8번으로) | 장비 콘솔 설정용 (PC 시리얼 → 장비) | 라우터·스위치 초기 설정 |

###### Auto-MDIX
- PC와 라우터의 포트(**MDI**)는 1·2번으로 보내고, 허브와 스위치의 포트(**MDI-X**)는 1·2번으로 받는다
- 그래서 같은 종류끼리 다이렉트로 연결하면 보내는 선끼리 만나 통신이 안 되고, 선을 엇갈리게 만든 크로스오버 케이블이 필요했다
- **Auto-MDIX**는 포트가 상대를 감지해 보내는 선과 받는 선을 자동으로 맞추는 기능이다. 기가비트 이더넷부터는 사실상 기본이어서, 요즘은 케이블 종류를 신경 쓰지 않아도 된다

##### PoE(Power over Ethernet)
랜 케이블 하나로 **데이터와 전기를 함께** 보내는 기술 (IEEE 802.3af/at/bt)

- 콘센트가 없는 천장이나 벽에 무선 AP, CCTV, 인터넷 전화기를 설치할 때 쓴다
- 전기를 보내 주는 PoE 스위치가 필요하다
