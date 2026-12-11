# 밝밤) 12월 5일 ~ 12월 12일 패치

## 12월 5일

### [락픽을 못 쓰는 타일에 쓰면 튕기던 문제 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11169)

잠긴 게 없는 타일을 락픽 대상으로 고르면 게임이 튕기던 문제 고침. 바이오닉 락픽, 소지품 메뉴에서 쓰는 락픽 둘 다 정상 작동함

## 12월 6일

### [인간 시체 하나에서 위가 100개 넘게 나오던 문제 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11172)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/0e2a4358c5ca34a14cb8a849c0d0f8d19dda7119755300e9fb25f0f76de91907.webp)

인간 시체를 해체하면 인간 위가 수십~수백 개씩 나오던 문제 고침

시체 무게 대비 위 비율을 실제 성인 수준으로 낮춤 (0.1 -> 0.002). 생존술 10, 민첩성 20, 사냥용 칼 기준 106개/156개 나오던 게 3개/4개로 줄어듦

- 인간 해체 결과 12종 모두에 적용
- 이성을 잃은 인간 시체를 끝까지 해체하면 인간 위 1~3개 나옴

### [호수에 하우스보트, 약탈자 섬 장소 추가](https://github.com/cataclysmbn/Cataclysm-BN/pull/11178)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/5506baa3d3ee70d49591fb34c2e23dc6f7a85c950cb48b548d99493d5317b2bf.webp)

호숫가 부두에 붙은 하우스보트와, 약탈자가 요새로 만든 섬이 새 장소로 추가됨

하우스보트는 개조한 바지선, 계류된 보트 2종류. 약탈자 섬은 가면 총 맞는 곳임

- 섬 구성: 보트가 스폰되는 부두, 보트 창고, 식인 용도로 쓰는 오두막, 임시 활주로, 작은 훈제실, 약탈자 요새
- 섬 부두에는 경찰 보트가 잘 나오고, 활주로에는 민간 헬기와 낮은 확률로 소형 군용 헬기 2종이 스폰
- 저수지의 개들(Pond Scum) 시나리오에 부두, 하우스보트 시작 지점 추가

| 섬 모습 1 | 섬 모습 2 |
| --- | --- |
| ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/2041edf2782d243fa5a8c7d1abdba727929719d66b9f138ffcec00c52e3d587c.webp) | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/cfef57a76241825f693e09ab0034afe7b453ace5c4a6cb0186a11b40c3f6f6e9.webp) |

### [펫, 메크 등 자잘한 버그 9개 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11179)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/14d1aa5c3eea2337edea4ab7c98bc0643cfc7aed237256fdb3bd27dcb22857ac.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/6181da5d6ca74841a920116d80cf2024a118bd035f2f94ba58986340db4a7c20.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/29365c633eb7000b576090975b97aec03763d82e9d7184443798171936c437ee.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/d370edf7a96abfcec30518353daaff2b12b012e695524ddb795a8975c21eac06.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/a7fe903432b49de8be3b7067080cfe84dc00ac5c44119bff13210a59eb8e78d2.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/c1d00cf0c2cc937ed6b35c35c9d0fccfb760fa00726986575f4938c2631c32fb.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/a6c93f4f9dad1f3d6ad09a17f50b30b53cde90571a0d90c991bc8a9ba6b968cd.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/8dcac5dd46e61d3312be39846d5e41af78a1202858797038dc7ba0724793dcb0.webp)

오래 묵은 버그 9개를 한 번에 고침

- 락픽 도중 자동 저장되면 오류 창이 뜨던 문제 수정
- 음수 피해 효과로 회복될 때 최대 HP를 넘지 않음
- 불굴의 괴물(Relentless Hulk)이 현실 거품 끝에 있는 플레이어도 봄
- 펫이 목줄을 끊고 풀려나면 목줄도 사라짐
- 무작위 NPC가 호수, 강 위에 스폰되지 않음
- 개 찾기 임무를 완료한 뒤 그 개가 죽어도 임무가 실패로 바뀌지 않음
- 구덩이에 빠진 메크가 조종사를 내보낼 때 오류가 안 뜸
- 조종사가 공간이동으로 사라지면 메크 무기를 떨굼
- 우호적인 하수구 악어 쪽으로 움직이면 물리지 않고 자리를 바꿈

### [여러 건물 지붕 배치 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11175)

버스 정류장, 비상 대피소, 교회, 서점, 레스토랑, 경찰서, 버려진 창고 등 수십 개 건물의 지붕 구성을 다시 맞춤

지붕 위 기본 구조물 목록을 써야 할 건물과 쓰면 안 되는 건물을 나눠, 지붕에 엉뚱한 물건이 깔리지 않게 함

- 레스토랑 빗물 홈통이 없거나 엉뚱한 자리에 있던 문제 수정
- 노점상 지붕에 남아 있던 불필요한 지붕 타일 제거
- 버려진 창고 지붕 2종에서 어긋나 있던 지붕 구조물 위치 수정
- 모든 지붕에 넣었던 태양광 장치를 다시 빼고 비상 대피소, 방사선 조사 시설 지붕에만 둠

### [토끼 털, 토끼 꼬리 변이를 야수 계열에서 제외](https://github.com/cataclysmbn/Cataclysm-BN/pull/11177)

토끼 털(Rabbit Fur), 토끼 꼬리(Rabbit Tail)가 야수 계열 변이 목록에서 빠짐. 야수 계열에 이미 있는 솜털 꼬리, 털가죽과 충돌해서 겹치기만 했음

### [인챈트 효과 설명 끝에 숫자 3이 붙던 문제 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11181)

"Affected by current strength level3"처럼 능력치에 비례하는 인챈트 설명 끝에 쓸데없는 3이 붙던 문제 고침

## 12월 7일

### [동료 NPC가 비행선 줄사다리를 탐](https://github.com/cataclysmbn/Cataclysm-BN/pull/11185)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/c27f3e4d8366094fd393e6d8fa864a245c9e088f757293998d653cb8a50f7e90.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/1b751b59a31dbeae9473323f3d90c3eebf1d22fb0c912d3d0cc2ed733db88017.webp)

동료가 비행선 줄사다리를 못 타서 착륙한 뒤 문으로만 타던 문제 고침

비행선이 2층 높이에 떠 있어도 땅에 남은 동료가 줄사다리로 갑판까지 올라오고, 내려갈 때도 줄사다리를 씀

### [Filthy Clothing 모드 실험판 기본 포함](https://github.com/cataclysmbn/Cataclysm-BN/pull/11204)

예전에 본편에서 빠졌던 더러운 옷 옵션을 Filthy Clothing 모드로 되살려 실험판에 기본 포함함

모드에 필요한 기능도 추가됨. 아이템 성질이 분해 결과물에 이어지게 하거나, 제작 재료로 못 쓰게 막을 수 있음

### [쇼핑 카트에 든 음료를 마시면 오류 창이 뜨던 문제 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11196)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/3f49c805207753b07f83c2550d4b724e246db4080c7a15445fc8625ab18f367e.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/2011542b3033578340d2a37a90b9df8e1d604a508eb6489eb31142b565f5f19e.webp)

쇼핑 카트 같은 차량 화물칸에 둔 탄산음료 캔을 그 자리에서 마시면 오류 창이 뜨던 문제 고침. 차량 냉장고에서 꺼낸 음식도 냉장고 온도를 제대로 읽음

### [부표가 불 켜진 채로 스폰](https://github.com/cataclysmbn/Cataclysm-BN/pull/11199)

차량 조명을 항상 켜 두는 설정이 추가되고, 물 위 부표가 조명이 켜진 상태로 스폰됨

## 12월 8일

### [Tab으로 2층 이상 높이의 적도 조준](https://github.com/cataclysmbn/Cataclysm-BN/pull/11209)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/c1379ff20e5060abe95937462438bf9a128bc0ff8ac1d4ffd36a3d8985b8f868.webp)

높은 지붕 위 이성을 잃은 인간을 수동 조준으로는 맞출 수 있는데 Tab 대상 목록에는 안 잡히던 문제 고침

2층 이상 떨어진 대상도 사이를 바닥이 막지 않으면 Tab 목록에 들어감. 예: 2층 건물 옆 길에서 사격하면 대상 수가 1에서 2로 늘어남

- 리치 무기 공격과 괴물의 끌어당기기도 사이에 바닥이 있는지 똑같이 확인함

### [해체 결과물 하나가 손상된 채 떨어지던 문제 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11207)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/57e369e70da27e69b23be4c39b2ba355a5b0e2509a09e598fd6dea317ab9e7e9.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/5f23e6e0bae4845e2bf88cb7369a46e8b4917dd4e47cca9ceca57a769801f4ab.webp)

멀쩡한 물건을 해체해도 결과물 하나가 손상된 채 바닥에 떨어지던 문제 고침

예: 가짜 롱소드를 해체하면 3개만 해체됐다고 뜨고 손상된 주괴 1개가 바닥에 떨어졌는데, 이제 손상 없는 주괴가 다 나옴

- 제작 재료로 못 쓰게 막은 아이템이 쌓이는 물건, 총, 배터리여도 제작에 쓰이지 않음

### [읽기 메뉴에서 같은 기술 책을 레벨 순으로 정렬](https://github.com/cataclysmbn/Cataclysm-BN/pull/10436)

R로 여는 읽기 메뉴에서 같은 기술 책이 챕터 시간 순으로 섞여 있던 걸 책 레벨 낮은 순으로 바꿈

예: 응급치료는 구급상자 사용 설명서(1) -> 간이 응급처치 설명서(2) -> 의료대백과(3) 순으로 나옴

### [생존자 캠프 화살 수백 개, 화학 가스 탱크 거의 빈 채 스폰 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11215)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/b358257606f80d6260124a53088cc716d64a1ba655869f2682e5884fc31f2c77.webp)

생존자 캠프의 임시 화살이 10~30묶음씩 나와 수백 발이 쌓이던 걸 10~30발로 고침. 과학 물품 그룹의 가압 화학 가스 탱크가 항상 1/800으로만 나오던 문제도 고침

### [생존자가 사는 고철 하치장 도로 연결 방향 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11216)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/8dfaee2bfe854ae5ada3474118d270df6c57aff2d40ff32f7b9fa18de01f7880.webp)

도로가 서쪽 벽에 붙던 걸 실제 입구가 있는 북쪽으로 연결되게 고침

## 12월 9일

### [여러 분류를 한 번에 고르는 영역 관리자 추가](https://github.com/cataclysmbn/Cataclysm-BN/pull/10798)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/f34eeebd3bdf465fda20cfb078916d964cc9fee902f55ad0293e56bf2dd2d060.webp)

물품 보관 영역 하나에 물품 분류 여러 개를 체크리스트로 한꺼번에 지정 가능

예전엔 새 게임마다 도구 영역만 6개씩 따로 만들어야 했는데, 이제 영역 하나에 그룹째로 켜거나 하나씩 골라 넣으면 됨

- 고른 영역의 분류, 필터, 규칙을 목록 아래에 보여 줘서 긴 이름이 줄바꿈으로 깨지지 않음
- 직접 입력하는 텍스트 필터와 기존 기능 영역도 그대로 쓸 수 있음
- 인터페이스 설정에서 새 영역 관리자가 기본으로 켜져 있음. 끄면 예전 영역 선택 창으로 돌아가고, 저장된 영역과 물품 정리 방식은 그대로임

![새 영역 관리자 켜기/끄기 설정](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/b51074d7eca45932b9f002bc3ee037389f1d6f7d2cb6cda6b94a2c5088bce800.webp)

### [양모 조각 제작에 세제 등 사용 가능, 재료와 시간 감소](https://github.com/cataclysmbn/Cataclysm-BN/pull/11239)

양털 뭉치로 양모 조각 하나 만드는 데 비누가 5개나 들던 레시피를 고침

비누 5개 대신 비누, 비누 조각, 세제 등 중 하나 1회분만 쓰면 됨. 물 (3 -> 1), 제작 시간 (15분 -> 5분)

- 비눗물 레시피도 같은 비누 대체재 목록을 씀

### [이성을 잃은 자 제거, 말벌 제거 모드가 새 괴물을 못 막던 문제 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11241)

두 모드를 켜도 새로 추가된 이성을 잃은 인간 변종, 거대 산성 말벌 여왕 등이 계속 스폰되던 문제 고침

괴물 ID를 하나하나 막던 방식에서 분류째로 막게 바꿈. 이성을 잃은 인간, 말벌, 더마틱 60종 중 26종이 빠져나가던 게 0종이 됨

- Arcana_BN 모드의 미치광이 인간들도 이성을 잃은 자 제거 모드로 막힘

### [GPU가 셰이더를 못 쓰면 CPU 계산으로 자동 전환](https://github.com/cataclysmbn/Cataclysm-BN/pull/11240)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/f403ab6aac69ac9e69e55e45956cb770f6f0b15e9c08e966f0de8c777bb00fe8.webp)

계산 가속을 auto로 두면 셰이더를 못 쓰는 GPU에서 세이브를 불러올 때 오류 화면이 뜨던 문제 고침. 이제 auto는 알아서 CPU 계산으로 넘어가고, gpu 설정은 예전처럼 GPU를 씀

### [칠할 수 있는 벽에도 개폐식 문 설치 가능](https://github.com/cataclysmbn/Cataclysm-BN/pull/11229)

페인트칠할 수 있는 벽도 성문, 차고 문 같은 개폐식 문을 달 수 있는 벽으로 인식함

## 12월 10일

### [물품 정리하기가 다른 층 영역으로도 옮겨 줌](https://github.com/cataclysmbn/Cataclysm-BN/pull/11186)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/061ba57943faacbdf0b05c246eaece283d26b0f35262f88eab3887495e785e2b.webp)

영역 행동 > 물품 정리하기가 위아래 층에 있는 영역까지 물건을 날라 줌

예: 6층 미분류 영역에 쌓인 물건을 0층, 1층, 2층의 분류별 영역으로 나눠 옮김

### [비행 차량 자동운전이 허공 위에서 다시 작동](https://github.com/cataclysmbn/Cataclysm-BN/pull/11257)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/240f9156d40abe6c2278bfd0c6150ec6c4ac4a147d23ccea8f11c48dfd150217.webp)

헬기 같은 비행 차량을 자동운전하면 속도 0에서 멈추던 문제 고침

지난 패치로 허공 타일이 전부 보이는 함정 취급되면서 자동운전이 허공을 막힌 길로 판단했음. 이제 비행 차량은 허공 위를 날아가고, 같은 높이의 벽 앞에서만 멈춤

- 일반 차량은 알려진 곰 덫, 구덩이, 허공, 벽, 깊은 물, 탁자 앞에서 계속 멈춤

### [정밀 조준이 빈 땅, 열 신호, 죽은 대상에 안 쏘던 문제 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11255)

정밀 조준(Precise Shot)을 눌러도 총알이 안 나가던 세 가지 경우를 고침

빈 땅이나 밤에 보이는 열 신호에 p를 두 번 눌러도 안 쏘던 게 이제 쏨. 조준 중 대상이 죽거나 시야에서 사라지면 쏘지 않고 커서를 가장 가까운 적에게 옮김

| 대상 | 전 | 후 |
| --- | --- | --- |
| 빈 땅 | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/ef0eff24e9889634f73c685d28115107eed1e0a314738a1e7c704817fb2604a8.webp) | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/f3e1938718bfaca40f7388f8aa7b7fbdfdac13443bfa4be258194aac7439a142.webp) |
| 한밤중 8칸 앞 열 신호 | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/4b0b9dbcb4318e595938605ef856198e66ff8cc59e4a7a953488e15115049ec9.webp) | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/94ff49b86e22e7806b7cdecadc81ac7e670250c04ae2889c25094970c138f62d.webp) |
| 조준 중 대상 사망 | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/5641a3b0a66a8b21a20a0784ac9474351661bfeb551c783382c0295de38f4a98.webp) | ![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/4dbeb89547de2eca49aad58ebb5afc12990b120dbca49aa984abc6d538ebe472.webp) |

### [다이나믹 캐릭터 모드에서 엎드린 모습 표시](https://github.com/cataclysmbn/Cataclysm-BN/pull/11256)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/207af497d280a8b7952291ab401c0f49366f952e7c84f28a89243b86da16d37e.webp)

다이나믹 캐릭터 모드에서 엎드려도 서 있는 모습으로 나오던 걸, 넘어졌을 때처럼 누운 모습으로 보여 줌

### [차량 투하 부품으로 맨핵 같은 괴물 투하 가능](https://github.com/cataclysmbn/Cataclysm-BN/pull/7829)

맨핵처럼 사용하면 괴물로 배치되는 아이템을 차량 투하 부품으로 떨어뜨리면 땅에 괴물로 나타남

## 12월 11일

### [차원을 지우면 세이브 용량도 줄어듦](https://github.com/cataclysmbn/Cataclysm-BN/pull/11261)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/a9cd00105ac760c03d2b0280ee3773ec361e8f93cd820a5daf489c151b3ae5c5.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/60907dd67eee4c59a98b53b919dd3a40450e38a6a1a01b35fd0f74a2d179556b.webp)

하늘섬처럼 차원을 만들고 지우기를 반복하면 지운 차원 용량이 남아 세이브가 계속 커지던 문제 고침

차원을 지우면 바로 빈 공간을 돌려주고, 기존 세이브는 월드를 불러올 때 한 번 압축함. 4번 다녀온 뒤 맵 파일 약 6.5MB -> 0.68MB (-90%)

### [야광봉이 기다리거나 자는 동안 안 닳던 문제 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11273)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/9a79f301a0baf5badb7fcf7a9890fcec0278aeed4ee080818f17cdc6f85d3095.webp)

야광봉을 켜고 12시간 기다려도 야광봉 (켜짐) (1257/1400) 그대로 남던 문제 고침

이제 기다리거나 자는 동안 30턴마다 1씩 닳아서 12시간 뒤엔 야광봉 (꺼짐)이 됨

- 같은 종류 도구 하나를 끄면 나머지 도구의 남은 시간까지 초기화되던 문제도 고침

### [Lupine 계열 변이 Man's Best Friend, Pack Hunter 추가](https://github.com/cataclysmbn/Cataclysm-BN/pull/11246)

DDA에서 Lupine 계열 변이 2개를 가져와 다른 전투형 포유류 계열과 차이를 둠

- Man's Best Friend: 사람들이 충견을 떠올려서 외모 불이익 일부를 상쇄함
- Pack Hunter: 포식자 계열과 전투 기술 보너스는 같음. 최상위 포식자 보너스 일부를 포기하는 대신 대화, 지능 불이익이 없음

### [육척봉이 거리에 따라 다른 공격을 씀](https://github.com/cataclysmbn/Cataclysm-BN/pull/11263)

무기 공격마다 최소, 최대 사거리를 정할 수 있게 되고, 육척봉에 가까울 때와 멀 때 쓰는 타격 공격이 따로 생김

공격을 고를 때 최신 피해량, 명중 공식을 씀. 모든 공격의 최대 피해가 0이면 튕기던 문제도 고침

### [까마귀가 자기 알을 먹던 문제 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11267)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@197c60635c90090f7bca08b11685a2bb334dd9c4/2796eede3207e868657d064a689ab6dae10823c03530a546dfe50d6a4d9708df.webp)

까마귀 먹이 목록에서 알을 빼서 까마귀가 자기 알을 먹지 않음

---

이 변경 내역은 AI(claude-opus-5-5)로 자동 생성되었습니다.
