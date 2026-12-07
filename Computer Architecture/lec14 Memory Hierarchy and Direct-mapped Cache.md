
#### Cache Hit과 Cache Miss
- Cache hit : 원하는 데이터가 캐시에 존재함 
- Cache miss : 원하는 데이터가 캐시에 존재하지 않아 하위 메모리에서 가져와야 함
	- Compulsory Miss (Cold Miss)
		- 해당 메모리 블록에 처음 접근하기 때문에 발생
	- Conflict Miss 
		- 캐시에 빈 공간이 남아 있는데도 주소의 매핑 규칙 때문에 기존 데이터가 쫓겨나서 발생하는 Miss
		- Direct-mapped Cache에서 대표적으로 발생

|접근 주소|3번 칸의 기존 데이터|결과|접근 후 데이터|
|---|---|---|---|
|3|없음|Compulsory Miss|3|
|11|3|Compulsory Miss|11|
|3|11|Conflict Miss|3|
|11|3|Conflict Miss|11|
주소 11이 주소 3을 밀어냈더라도, 주소 11에 최초로 접근한 것이므로 해당 접근 자체는 Compulsory Miss
이후 주소 3에 다시 접근했을 때, 충돌로 인해 주소 3이 사라져 있으므로 Conflict Miss
**판단 기준: 이전에 접근했던 블록이 매핑 충돌 때문에 사라졌는가?**

- Capacity Miss 
		- 캐시 전체 저장 용량이 부족해서 발생하는 Miss
		- **판단 기준: 같은 용량의 Fully Associative Cache에서도 저장 공간 부족으로 Miss가 발생하는가?**

### **세 가지 Miss 비교**

|구분|Compulsory|Conflict|Capacity|
|---|---|---|---|
|발생 원인|최초 접근|매핑 위치 충돌|전체 용량 부족|
|처음 접근한 블록인가?|O|X|X|
|Fully Associative에서도 발생하는가?|O|X|O|
|다른 명칭|Cold Miss|충돌 미스|용량 미스|
|주요 해결 방법|Prefetching 등|연관도 증가|캐시 용량 증가|

---
캐시 주소 문제 푸는 공식
```
① 블록 주소 = byte 주소 ÷ 블록 크기(바이트)     → 몫
② index    = 블록 주소 mod 캐시 블록 수        → 나머지
③ tag      = 블록 주소 ÷ 캐시 블록 수          → 몫
```
블록 크기를 키우거나 set-associative 캐시로 바꿀 때도 그대로 쓰면 됨
(블록 크기와 블록 수(set-associative에서는 set 수)만 바꿔서)

---

- index의 비트 수 구하기 = log<sub>2</sub> (캐시 블록 개수)
- 실제 index 번호 = (블록 주소) mod (캐시 블록 개수)
- Tag의 비트 수 = 전체 주소 비트 − Index 비트 − Offset 비트
- 실제 Tag 값 = 블록 주소 ÷ 캐시 블록 개수의 몫

---
**문제 25.** one-word 블록 8개로 이루어진 direct-mapped 캐시입니다. 처음에는 비어 있습니다. word 주소 순서는 3, 11, 3, 16, 24, 3, 16, 11입니다.

- (a) 각 접근의 hit/miss를 쓰세요.

word 주소가 주어졌고 one-word 블록 = word 주소가 블록 주소
캐시 블록이 8개이므로 
index = 주소 mod 8
tag = 주소 ÷ 8의 몫

| 접근  | index (mod 8) | tag (÷ 8) | 그 칸의 기존 내용 | 결과      | 접근 후 그 칸   |                                       |
| --- | ------------- | --------- | ---------- | ------- | ---------- | ------------------------------------- |
| 3   | 3             | 0         | 비어 있음      | miss    | 3 (tag 0)  | compulsory(cold) miss (처음 접근)         |
| 11  | 3             | 1         | 3 (tag 0)  | miss    | 11 (tag 1) | compulsory(cold) miss (처음 접근, 3을 내쫓음) |
| 3   | 3             | 0         | 11 (tag 1) | miss    | 3 (tag 0)  | conflict (11에게 쫓겨났었음)                 |
| 16  | 0             | 2         | 비어 있음      | miss    | 16 (tag 2) | cold (처음 접근)                          |
| 24  | 0             | 3         | 16 (tag 2) | miss    | 24 (tag 3) | cold (처음 접근, 16을 내쫓음)                 |
| 3   | 3             | 0         | 3 (tag 0)  | **hit** | 3 (tag 0)  |                                       |
| 16  | 0             | 2         | 24 (tag 3) | miss    | 16 (tag 2) | conflict (24에게 쫓겨났었음)                 |
| 11  | 3             | 1         | 3 (tag 0)  | miss    | 11 (tag 1) | conflict (3에게 쫓겨났었음)                  |

- (b) hit rate는?
	- hit는 8번 중 1번이므로 hit rate는 1/8 = 12.5%입니다.
- (c) 마지막 접근 후 index 0과 index 3에 들어 있는 블록의 word 주소와 tag 값은?
	- 마지막 상태는 index 0에 16(tag 2), index 3에 11(tag 1)입니다.

**문제 26.** 32비트 byte 주소를 쓰고, one-word 블록이 4096개인 direct-mapped 캐시입니다.

- (a) byte offset, index, tag는 각각 몇 비트입니까?
	- byte offset : one-word 블록이 4바이트이고 4 = 2<sup>2</sup> 이므로 2비트
	- index : 블록이 4096 = 2<sup>12</sup> 이므로 12비트
	- tag : 나머지 이므로 32-12-2 = 18비트

 - (b) 데이터 용량은 몇 KB입니까?
	- 16KB
	- 4096블록 x 4바이트 = 16384바이트 = 16KB
		- 1024Byte = 1KB

- (c) valid bit까지 포함한 전체 비트 수는 몇 Kibit입니까? (1 Kibit = 1024비트)
	- **204 Kibit**  
	- 블록 하나에는 데이터 32비트, tag 18비트, valid 1비트가 들어 있어 51비트
	- 4096 × 51 = 208,896비트이고, 1024로 나누면 204 Kibit
	- 데이터만 따지면 16KB = 128 Kibit이므로, tag와 valid 때문에 약 1.6배

- (d) byte 주소 0x0001 2348의 index와 tag를 10진수로 쓰세요.
	- **index 2258, tag 4**  
16진수를 10진수로 변환
```
0x12348 = 1×65536 + 2×4096 + 3×256 + 4×16 + 8 = 74,568
```
그다음 세 줄 공식을 적용
```
① 블록 주소 = 74,568 ÷ 4 = 18,642
② index    = 18,642 mod 4096 = 18,642 − 4×4096 = 2,258
③ tag      = 18,642 ÷ 4096의 몫 = 4
```


**문제 27.** 예 또는 아니오로 답하세요.

- (a) Write-through 캐시에는 dirty bit가 필요하다.
	- 아니오
	- write back 캐시에서 dirty bit가 필요함
- (b) Write-back 캐시는 블록을 교체할 때 그 블록이 dirty이면 메모리에 쓴다.
	- 예
- (c) Write-through 캐시는 write buffer를 두어 메모리 쓰기 지연을 줄인다.
	- 예
- (d) 캐시는 ISA에 포함되어 있어 프로그래머가 직접 관리해야 한다.
	- 아니오
- (e) 반복문 안에서 같은 변수를 반복해서 쓰는 것은 spatial locality의 예이다.
	- 아니오
	- 같은 변수를 다시 쓰는 것은 시간에 관한 지역성 - temporal locality
- (f) 명령어 캐시에서 miss가 나면 블록을 가져온 뒤 명령어 인출을 다시 시작한다.
	- 예

**문제 28.** one-word 블록 16개로 이루어진 direct-mapped 캐시이고, 32비트 byte 주소를 씁니다.

- (a) byte 주소 300의 블록 주소, index, tag는?
	- 블록주소 75
	- index 11 (75 mod 16)
	- tag 4
- (b) byte offset, index, tag는 각각 몇 비트입니까?
	- byte offset = 2bit
	- index = 4bit
	- tag = 26bit
- (c) valid bit까지 포함한 전체 비트 수는?
	- 944bit = (32+26+1)x16bit
		- 전체 캐시 용량을 물어봤으므로 반드시 블록 개수 곱해야함
- (d) word 주소 순서가 5, 21, 5, 37, 21일 때 각 접근의 hit/miss는? (처음에는 비어 있음)

| 접근 주소 | Index | Tag | 기존 블록 | 결과   | Miss 종류    |
| ----- | ----- | --- | ----- | ---- | ---------- |
| 5     | 5     | 0   | 없음    | Miss | Compulsory |
| 21    | 5     | 1   | 5     | Miss | Compulsory |
| 5     | 5     | 0   | 21    | Miss | Conflict   |
| 37    | 5     | 2   | 5     | Miss | Compulsory |
| 21    | 5     | 1   | 37    | Miss | Conflict   |
Hit Rate 0% , Miss Rate는100%