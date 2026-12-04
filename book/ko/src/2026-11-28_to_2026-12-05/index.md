# 밝밤) 11월 28일 ~ 12월 5일 패치

## 11월 29일

### [개미총 지하 1층에 지상으로 올라가는 경사로 복구](https://github.com/cataclysmbn/Cataclysm-BN/pull/11067)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/3f393b3a9d714404dc6b11dc736bea5e03b3b1a33b3d2b91f1fb3b67f9a9ae68.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/7a9d4c2b55934697bb065a7fc6639670c7bf9bada332b3be8caecd4ab5f7be15.webp)

개미총 입구 바로 아래 지하 1층에 올라가는 경사로가 안 생겨서 갇히던 버그 수정

- 이제 지하 1층 경사로로 다시 지상까지 올라올 수 있음
- 기존 세이브의 개미총에도 경사로가 생김

### [세이브를 불러온 뒤 Craft as last time 사용 시 튕김 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11077)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/9f6a7a9f1dd01e578782820bedc6f3708ad2097605f3ad09769596ad6246744b.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/41e41c2a198c07ebaa3abfa286d19d81babe311d1a477a2a4d3f05c1750acc3f.webp)

게임을 껐다 켜지 않고 세이브를 불러오거나, 죽고 새 캐릭터로 시작한 뒤 Craft as last time을 쓰면 게임이 튕기던 버그 수정

이제 튕기지 않고 "무언가를 만들어야 이전 물품 제작이 가능합니다." 메시지만 뜸

- NPC 조작 후에도 정상 작동

### [부서진 차량 패널 너머가 보이도록 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11072)

![슬레지 해머로 패널을 부순 뒤 전(왼쪽)은 계속 어둡고, 후(오른쪽)는 뒤의 상자가 보임](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/a5fe5c499847f98d3a61283f69b6a4f4788dd52c8a9dfee1a9d655bc3cfc7cd5.webp)

시야를 가리는 차량 패널이 부서져도 그 칸 너머가 계속 안 보이던 버그 수정

- 직접 부수든 괴물이 밀거나 부숴서 깨지든 바로 너머가 보임

### [mycus juice 추가](https://github.com/cataclysmbn/Cataclysm-BN/pull/11019)

마이커스 열매로 만드는 음료 mycus juice와 제작법 추가

마이커스 열매보다 갈증은 더 채워 주고 칼로리, 비타민은 적음. 말로스 와인 대신 마시는 무알코올 음료

### [윈도우에서 한글 월드 이름으로 바로 실행 가능](https://github.com/cataclysmbn/Cataclysm-BN/pull/11076)

윈도우판 실행 파일이 UTF-8을 쓰도록 바뀌어 --world 옵션에 한글 같은 비영어 월드 이름을 넣어도 제대로 실행됨. 긴 파일 경로와 고해상도(DPI) 화면도 지원함

## 11월 30일

### [먹이로 동물 유인 가능](https://github.com/cataclysmbn/Cataclysm-BN/pull/10859)

오리, 사슴처럼 잡기 힘든 동물을 바닥에 둔 먹이로 꾀어낼 수 있음

겁먹거나 적대 상태가 아니면 좋아하는 먹이가 있는 타일로 와서 1분간 먹고, 날아다니는 동물도 먹을 땐 내려앉음

- 동물마다 먹는 재료가 다름 (채소, 고기, 견과류 등)
- 먹는 동안 회피 -3, 다 먹으면 포식함 상태가 되어 더는 먹이를 찾지 않음
- 사료로 길들이는 동물은 사료를 찾아와 먹음
- 이미 길들인 애완동물은 바닥 음식을 주워 먹지 않음
- 올라설 수 없는 가구 위, 밭 작물처럼 밀봉된 가구 안, 바로 옆이 아닌 보관 가구 안의 먹이는 못 찾음

### [말로스 전도사 거점 Collective Center 추가](https://github.com/cataclysmbn/Cataclysm-BN/pull/11011)

말로스 전도사 NPC 5명이 사는 특수 장소 Collective Center 추가

- 도서관, 냉장고, 진균체 나선 방 등으로 구성
- 진균체 나선 방에 말로스 덤불이 자라고 열매가 다시 열림
- DDA 원판보다 도서관 책이 적고 냉장고에 일반 음식이 나올 확률이 낮음
- 진균 괴물 제거 모드를 켜면 생성되지 않음

### [NPC가 작업을 도와줘도 시간 건너뛰기 유지 (최대 34배 빠름)](https://github.com/cataclysmbn/Cataclysm-BN/pull/11087)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/1689d46ccb4cf864cb16d53d201851e8655440a2cdd33f7459717b92dea6bf1b.webp)

동료와 같이 채광하는 것처럼 NPC가 돕는 작업도 시간을 건너뛰며 처리함

NPC와 60분 채광 시 턴당 처리 시간 (7.26ms -> 0.21ms)

- 애완동물과 놀아 줄 때 동물이 노는 시간보다 훨씬 오래 기다리던 버그 수정 (놀이 162턴에 8100턴 대기)
- 성능 설정의 시간 건너뛰기 괴물 LOD 단계 기본값을 설명대로 0에서 1로, 최댓값 2

### [기술 성장 속도 설정이 월드 불러올 때마다 초기화되던 버그 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11078)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/8ab8bdebec022c13c9bc4f41e216a2c168b200840e5b380ffe4df1ad49de6783.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/d8209c360dd55560b11769851d99bb8c1626258145c6f26840b2ffc0c0ff299b.webp)

기술 성장 속도를 100으로 맞춰도 월드를 불러오면 1.00으로 돌아가던 버그 수정

- 이제 월드를 불러와도 설정값 그대로 유지
- 살해 수 반영 기술 성장 모드 월드에서는 모드가 정한 값(0.00)이 회색으로 보이고, 바꾸려 하면 팝업이 뜨며 막힘
- 전에는 1.00으로 보이고 수정도 됐지만 실제론 적용 안 됐음

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/8b99e8cb59064f3c5697e599e7aa516583b676598d3d297e5a5603ce11e91b75.webp)

![설정 메뉴: 전에는 1.00으로 수정 가능, 후에는 0.00 회색 표시](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/7d79cfe481292626bfad4d7c6350bedeb91a19eb3ddcfd61ca67583ea19abab1.webp)

### [긴 작업 중에도 해 질 녘, 새벽 밝기 반영](https://github.com/cataclysmbn/Cataclysm-BN/pull/11093)

시간을 건너뛰는 긴 작업이 시작할 때 밝기를 계속 쓰던 버그 수정

오후 9시부터 채광 시 오후 10시 25분 진행도 (70.1% -> 54.4%), 어두운 만큼 느려짐

- 해 질 녘에 시작한 채광을 어둠 속에서도 최대 속도로 하던 문제 해결
- 횃불이 꺼져도 채광 속도가 그대로이던 문제 해결
- 새벽에도 "너무 밝아서 잘 수가 없습니다."가 안 뜨고 계속 자던 문제 해결

### [뼈로 수지 만들기 추가](https://github.com/cataclysmbn/Cataclysm-BN/pull/11096)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/698747eddf9bed1f9c756975e17d30d668779a35c8cf4ea13f114852b969c31e.webp)

뼈를 고아 수지를 얻는 제작법 추가

칼로리 0인 뼈로 만들어도 수지는 원래 칼로리를 가짐. 기존 세이브의 수지 칼로리는 그대로임

### [태양광 발전소, oil rig, 제재소 오버맵 타일 추가](https://github.com/cataclysmbn/Cataclysm-BN/pull/11091)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/13de2b974926d2da8bb96e6cb36f664ce5517f13e2cdc5b8ea1d3fd68fa12f9c.webp)

타일셋 오버맵에서 ASCII 문자로 나오던 태양광 발전소, oil rig, 제재소에 스프라이트 추가

### [물건 옮기기, 제작, 읽기 중 렉 감소](https://github.com/cataclysmbn/Cataclysm-BN/pull/11085)

시간을 건너뛰는 동안 지난 턴 소리가 안 지워져 괴물이 같은 소리를 매 턴 다시 듣던 문제 수정. 벽 너머 충돌음 같은 소리는 플레이어가 여전히 들을 수 있음

### [시간 건너뛰기 중 새로 불러온 지역의 시간이 더 흐르던 버그 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11084)

대기 중 균열로 공간이동해 지도가 바뀌면, 새로 불러온 지역의 연기 같은 필드와 켜진 횃불, 수류탄 신관, 썩는 음식이 불러오기 전 시간까지 더 흐르던 버그 수정

- 공간이동 1번마다 최대 5분씩 더 흐르던 것이 이제 불러온 뒤부터만 계산됨

## 12월 1일

### [자동운전이 이유 없이 멈추거나 느려지던 버그 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11099)

RV나 버스 같은 큰 차량에서 자동운전이 앞에 뭔가 있다거나 길이 안 보인다며 계속 멈추던 버그 수정

- 차량이 방금 지나가 비운 타일을 장애물로 보던 문제 해결
- 시야를 가리는 패널 때문에 안 보이는 칸이라도 내 차량이 있는 칸이면 감속하지 않음

### [특이한 지역 생성 빈도 설정 추가](https://github.com/cataclysmbn/Cataclysm-BN/pull/11092)

월드 설정에 특이한 지역 생성 빈도 배율(Map extras density) 추가

- 특이한 지역이 너무 좋다 싶으면 줄이고, 더 보고 싶으면 늘리면 됨
- 지하철처럼 반드시 생성되는 특이한 지역은 영향 없음

### [바닥에 둔 UPS 개조 용광로로 제작해도 UPS 전력이 안 줄던 버그 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11029)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/b988361d86843e569ba3c834a3fdbec3308fe8083ccc54ae673f551dc73c7fd1.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/89d19a8c767c2822dcbb733d9464df79c352beabd74ce005b98ad18e74b32c0f.webp)

UPS로 개조한 용광로를 바닥에 두고 UPS를 들고 제작하면 UPS가 1000에서 안 줄던 버그 수정

이제 STANAG 20발 탄창 제작 시 UPS가 1000에서 800으로 정상 소모됨

- 소지품, 주변, UPS(바닥, 용기 안, 차량 화물칸) 순서로 전력을 씀

### [캐릭터 템플릿이 다른 월드 퀘스트 진행도를 가져오던 버그 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11094)

허브 01 퀘스트를 2개 깬 뒤 저장한 템플릿으로 새 월드를 시작하면 인터콤이 전에 거절당했다며 일을 안 주던 버그 수정. 대화, 퀘스트 진행도만 지우고 나머지는 유지함

### [길고 뾰족한 막대기로 철책 너머 공격 가능](https://github.com/cataclysmbn/Cataclysm-BN/pull/11100)

다른 창처럼 길고 뾰족한 막대기로도 철책 너머 적을 찌를 수 있음

## 12월 2일

### [금고 따기, 구덩이 메우기, 물품 정리 최대 10배 빠름](https://github.com/cataclysmbn/Cataclysm-BN/pull/11086)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/2ac6b1da6e864061360748808bc8a851df27bff6699203b37c2c7191e568c760.webp)

금고 따기, 구덩이 메우기, 구역 물품 정리에도 시간 건너뛰기 적용

턴당 처리 시간 금고 따기 (0.44ms -> 0.043ms), 물품 정리 (0.69ms -> 0.063ms)

- 금고 1분 따는 데 실제로 몇 초씩 걸리던 문제 해결
- 벌목 같은 구역 작업도 일을 넘긴 직후 바로 시간을 건너뜀
- 시간을 건너뛰는 동안에도 매 턴 스태미나 회복

### [장소 패널 지도와 픽셀 미니맵에 자동 이동 경로 표시](https://github.com/cataclysmbn/Cataclysm-BN/pull/11102)

![타일판: 픽셀 미니맵에 파란 선으로 경로 표시, 도착하면 사라짐](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/58acce723589582ca842830a8eb497694d01140ee094952c19ee635eb669dcdf.webp)

오버맵에서만 보이던 자동 이동 경로가 사이드바 지도에도 보임

- 장소 패널 지도에는 오버맵처럼 파란 ! 로 표시
- 위층 경로는 ^, 아래층 경로는 v 로 표시
- 타일판 픽셀 미니맵에는 파란 선으로 표시

![커스판: 장소 패널 지도에 파란 ! 경로](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/5dcb57a3d7ee2f454dfc571f2064fdcf6e8a68cda8a59338b20550941eae0096.webp)

### [중앙 연구소 작은 방 종류 추가](https://github.com/cataclysmbn/Cataclysm-BN/pull/11111)

![4x4 검사실](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/59eca6fd34841bb50018e0ca4cc7b25c9e430afa76c749384040ed2e84a9f994.webp)

중앙 연구소에 나오는 작은 방 종류가 늘어남

- 7x7 방: 전기 이상 현상이 생길 수 있는 발전기실, 무작위 차원 괴물이 든 격리실, 가운데에 차원 피로가 있는 부서진 방
- 14x14 방: 컨베이어 벨트가 있는 공장실, 병영과 무기고를 합친 구역, 보스급보다 약한 돌연변이, 사이보그, 좀비를 가둔 작은 감방
- 해부실에 해부하고 남은 잔해가 나올 수 있고, 시체 처리실 추가
- 벙커 지하실 자살 시체가 쥔 권총 종류가 다양해지고 시체가 옷을 입음
- 작은 병영 사물함 배치 오류 수정

### [애프터쇼크: 고장 난 로봇 분해 가능](https://github.com/cataclysmbn/Cataclysm-BN/pull/11103)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/32061bd0c02dd3a786912cf6124cec8ce3c885da6e66fdb1f5a7157042a10bcd.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/915c81fe9057c20eec7f0b7a801f09d381bbdf5325a6a962a7f60d8436af6d4f.webp)

애프터쇼크 모드에서 집까지 끌고 온 고장 난 로봇이 물품 분해 메뉴에 안 나오던 문제 수정

다용도로봇, 군용로봇, 스키터봇 등 로봇 26종을 분해해 부품을 얻을 수 있음

### [인챈트 설명 대신 "invalid vector subscript"가 뜨던 버그 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11110)

C.R.I.T 모드 무기 드래곤 슬레이어를 살펴보면 전기 보호 인챈트 설명 대신 오류 문구가 뜨던 버그 수정. 이제 받는 전기 피해에 대한 효과가 제대로 표시됨

### [macOS 다운로드 파일을 버전별 1개로 통합](https://github.com/cataclysmbn/Cataclysm-BN/pull/11122)

macOS판을 커스/타일, 인텔/애플 실리콘 조합 4개 중 고를 필요 없이 커스판, 타일판마다 둘 다 지원하는 DMG 1개만 받으면 됨. 예전 파일 이름으로도 올라가서 런처는 그대로 작동

## 12월 3일

### [풍력 터빈 발전량이 풍속 따라 바뀜](https://github.com/cataclysmbn/Cataclysm-BN/pull/11106)

![큰바람일 때 발전량](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/10cf07838028c2dec073faa108eced3e559bfcb4bc2e5a7b7cddd85f91668c4c.webp)

가구로 설치한 풍력발전용 터빈과 풍력 발전 단지 로터도 차량 부품처럼 바람이 셀수록 전기를 많이 만듦

풍력 발전 단지 로터는 못 옮기는 대신 발전량이 아주 큼

- 가만히 서 있어도 5분마다 사이드바 풍속이 2배로 뛰거나 절반으로 떨어지던 버그 수정
- 풍속이 월드 시드와 시간대로 정해져 같은 시간대 안에서는 안 바뀜

![큰센바람일 때 발전량](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/a6a838e06a272de52ee1f0dd4e31853634867e00bde035243d0076e6363cf6db.webp)

![싹슬바람일 때 발전량](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/e5fb0022afdb8ab0429f40b7611f1e84e3ac93092196de1d7a01aa33707801af.webp)

### [물품, 임무, 괴물 관련 버그 10개 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11137)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/32341289e50a24c646f5277233bae07044a49333a01988cfc3e0912ac01db926.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/f9833191193f69c49b32ce2aba00b2dd4935b377f294bfc680e26afc1d8e5b57.webp)

오래 묵은 소소한 버그를 한 번에 수정함

- 착용한 스쿠버 탱크가 비면 사라지지 않고 꺼짐
- 접이식 의자 같은 설치형 물품을 설치해도 물품이 그대로 남던 문제 수정, 내용물이 든 가마는 설치 불가
- 신경과민 설명에 체력 감소 표기
- 톰슨 기관단총 무게 4.9kg, 2차대전 연합군 사용 설명 추가
- C.R.I.T 근접격투술을 모든 나이프로 사용 가능
- 나노제작기 템플릿으로 RM11B 정찰소총에 쓰는 탄창, 8x40mm 탄약, 수소 용기 출력 가능
- 연구소 임무 컴퓨터가 지상이 아닌 연구소 안에 생성
- 지하실 헬스장 벤치에 30% 확률로 무술 책 생성
- 기름칠이 필요 없는 총이 청소 후 기름칠되지 않음 상태가 안 됨
- 최종 진화형 괴물 22종이 더는 진화하지 않음

### [성공 확률 0%인 기술 판정 미리 경고](https://github.com/cataclysmbn/Cataclysm-BN/pull/11009)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/6125685a1b65dda1c838592de11798f6e09ae2b832984162b99b27b13023accc.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/6013d0686e64fc8c55777dd47ae117acb5089f20bc90a3ab758e7b82361e0e38.webp)

기계공학 0으로 합선시켜 시동걸기를 하면 아무 안내 없이 무조건 실패하던 문제 수정

보안 장치나 경보기가 작동하지 않는 차량에서는 이제 시도 자체가 막히고 메시지가 뜸

- 해킹, 로봇 제어 탈취, 메모리 카드 해독, 통발도 성공할 수 없으면 미리 경고
- 경고를 무시하고 시도해서 경험치를 조금 얻을 수는 있음
- 차량 해킹은 경고가 기존 확인 창을 대신하며, 거절해도 1초와 충전량 1을 소모

### [충전기, 수동식 배터리 충전기, 아티팩트로 배터리 도구 충전 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11058)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/615605eab07155aeaef2d55c9eb7b05f75f310b924ee4c2429d50d55bca1bb0a.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/69676bef68445f084b890e2b3312dfee7356320d77ce994f9897bc60ee6df659.webp)

배터리 충전소, 차량 충전기, 수동식 배터리 충전기, 아티팩트가 도구 대신 도구에 끼운 배터리를 충전함

- 모드에서 추가한 배터리 도구도 제대로 충전됨
- 차량 배터리 전력이 모자라 못 채운 만큼은 충전량에서 빠짐

### [주머니 차원 안의 연기, 전기 방전이 안 사라지던 버그 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11045)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/4debaaf220dd02b48f47f875023d59f3f62be565f8de5e57a31cd944b3ef5d74.webp)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/1ea62c458b5aef41ac8ac4048d9273b58d88c000846b155e9c0b89bf4aa05dd7.webp)

주머니 차원 안에서 전기 좀비의 방전이나 연기가 다시 불러올 때까지 몇 시간씩 남던 버그 수정

- 플레이어가 있는 주머니 차원은 항상 시뮬레이션됨
- 주머니 차원 시뮬레이션을 끔으로 두면 떠나온 주머니 차원만 멈춤

### [사이드바 켜고 걸을 때 1.21배 빠름](https://github.com/cataclysmbn/Cataclysm-BN/pull/11074)

![150걸음 걷기, 왼쪽 전, 오른쪽 후](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/3811f8efe85aebdd5ff4431d604a44d2c5406ae4a95cada0f478196cd0525536.webp)

SDL GPU 렌더러에서 사이드바를 매번 통째로 다시 그리지 않고 바뀐 칸만 그림. 150걸음 걷기 (1.636초 -> 1.353초)

### [커스판 다운로드 파일에서 소리 재생](https://github.com/cataclysmbn/Cataclysm-BN/pull/11133)

리눅스, macOS 커스판 다운로드 파일에 SDL3_mixer가 들어가 소리가 남. 사운드팩은 미포함

## 12월 4일

### [호수 수중 장소 위에 부표, 수중 연구소 딸린 청수 연구시설 추가](https://github.com/cataclysmbn/Cataclysm-BN/pull/11150)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/8b2f2d93aedd7d5d26df61f9b7814a08f55b5a0b286f3987a16db0a97341f2a4.webp)

호수 아래 숨은 장소를 수면에서 눈치챌 수 있는 단서가 생김

- 조명, 배터리, 접이식 태양 전지판을 단 작은 부표 차량 navigation buoy 추가
- 가라앉은 화물선 위엔 칸마다 50%, 수중 연구소 위엔 100% 확률로 부표가 뜨고, 화물선 위엔 쓰레기 섬이 생기기도 함
- 아무것도 없는 호수에 부표만 뜨는 경우도 있음
- 청수 연구시설 옆에 수중 연구소가 딸린 변형 추가 (25% 확률, 지역당 1개)
- 나무로 된 난파선에 아래층 포갑판 추가
- 작은 부두에서 보트가 엉뚱한 위치에 겹쳐 생기던 문제, 호숫가 부두가 안 생기던 문제 수정

### [백열성 껍데기 강화](https://github.com/cataclysmbn/Cataclysm-BN/pull/11142)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/a7b3d732f4cf8f909bfdc6509e308ef536558aba79580c6dbf781fab06961451.webp)

전기 면역만 있으면 손쉽게 잡히던 백열성 껍데기가 강해짐

- 기본 타격 피해 (1d2 -> 4d3), 회피 4
- 때린 상대에게 되돌려 주는 전기 충격 확률 (75% -> 100%)
- 물기, 붙잡기, 할퀴기 특수 공격 추가
- 문을 열고, 여럿이 함께 벽을 부수며, 다른 괴물을 밀치고, 노릴 대상을 골라 공격함

### [풍속 단위를 km/h로 변경](https://github.com/cataclysmbn/Cataclysm-BN/pull/11119)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/59a20f64b2b76acfff82b753a4e4e4640fb6e934648e587dd92db46c94cba1a3.webp)

풍속을 mph 대신 km/h 기준으로 계산하고 표시함

- 20km/h 바람이 산들바람 대신 건들바람으로 표시됨
- 나머지 값 차이는 1% 미만

### [CPU 조명에서 채광창 방이 어둡던 버그, 차량 벽 틈새 시야 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11147)

![밴 안: 전에는 벽 모서리 틈으로 바깥 풀이 보이고, 후에는 밴만 보임](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/36db4c5fccdaf36e8461b549f7ec0b464dea719c0b5e44fa007ef621a87f6d82.webp)

조명 계산을 CPU 계산으로 두거나 GPU가 없으면 한낮에 채광창 하나 아래 서도 방 나머지가 어둡던 버그 수정

- 벽 뒤에 둔 램프 불빛이 벽 끝으로 새어 보이지 않음
- GPU 조명에서 45도 돌아간 밴 안에서는 벽 틈으로 바깥이 보이고, 밖에서는 밴 바닥이 보이던 문제 수정

![밴 옆: 전에는 모서리 틈으로 화물칸 바닥이 보임](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/88bfa0f6b82d6ddb0b95c0fbf1f4cdbe9a22722bdbbf9f87691ff2e5c247c0b8.webp)

### [UPS 배터리 전환 모듈 단 전자 해킹 장치로 UPS 충전 켜고 끄기 가능](https://github.com/cataclysmbn/Cataclysm-BN/pull/10214)

![](https://cdn.jsdelivr.net/gh/cataclysmbn/changelog@abf4c491ce87c483f4879edba6aa6c17b1fd3952/57baa7678ceb2ee499573013de2c821de5b5ff07c84f6da657eea1d3d4c77e2d.webp)

전자 해킹 장치처럼 원래 사용 메뉴가 없는 도구에 UPS 배터리 전환 모듈을 달면 UPS 충전을 켜고 끌 수 없던 버그 수정

### [필드 2종류가 겹쳤던 타일에서 필드가 2배 빨리 사라지던 버그 수정](https://github.com/cataclysmbn/Cataclysm-BN/pull/11149)

야외에서 피를 흘린 타일 위로 연기가 지나가면, 비가 오거나 긴 제작을 할 때 핏자국이 2배 빨리 씻겨 나가던 버그 수정

## 12월 5일

### [괴물이 먼 소리를 끝까지 쫓아감](https://github.com/cataclysmbn/Cataclysm-BN/pull/11164)

40타일 떨어진 곳에서 경적을 울리면 좀비가 12걸음쯤 오다가 멈추던 버그 수정

- 소리가 먼 만큼 쫓는 시간도 늘어나 소리 난 곳까지 찾아옴
- 지금 쫓는 소리보다 큰 소리가 날 때만 방향을 바꿈

---

이 변경 내역은 AI(claude-opus-5-5)로 자동 생성되었습니다.
