

- 멀티워드블록
	- 캐시 블록(라인) 하나를 여러개의 word로 구성 -> cache miss 발생했을 때 인접한 데이터를 한꺼번에 가져오는 구조
![[Pasted image 20261207131954.png]]


![[Pasted image 20261207132234.png]]
- 블록이 4k이므로 index 12비트, offset 4비트 (byte offset + bloct offset), tag 16비트
- word 4개 중 하나 골라야하니까 4-to-1 MUX 추가

#### Block Size와 Miss rate
![[Pasted image 20261207132644.png|526]]
- 블록을 키우면 spatial locality를 더 잘 활용하므로 miss rate가 처음에는 줄어듦
- 그런데 캐시 용량이 고정되어있으면 블록이 커질수록 블록 수가 줄어든다 → 블록끼리 들어갈 자리 경쟁이 심해져서 conflict miss 증가, miss rate 증가
- 블록이 크면 한 번 가져오는 양이 많으므로 miss penalty도 증가


#### Associativity Spectrum

|구조|블록이 들어갈 수 있는 위치|index|한 번에 비교하는 tag 수|
|---|---|---|---|
|Direct-mapped (1-way)|정해진 칸 1개|log₂(블록 수)|1|
|n-way set-associative|정해진 set 안의 n칸 중 아무 곳|log₂(set 수)|n (병렬 비교기 n개와 n-to-1 MUX)|
|Fully associative|캐시 어디든|없음|전체 블록 수|
```
byte offset = log2(블록 바이트 수)
set 수 = 블록 수 ÷ n
index  = 블록 주소 mod set 수
tag    = 블록 주소 ÷ set 수
```

세 줄 공식에서 "캐시 블록 수" 자리에 **set 수**를 넣으면 됨
연관도를 2배로 올리면 set 수가 절반. 그래서 index는 1비트 줄고 tag는 1비트 늘어남

For fixed cache capacity, highter associativity leads to higher hit rates

---
![[Pasted image 20261207133558.png|425]]
- Associativity 높이면 conflict miss 감소, 개선폭은 1way에서 2way로 갈 때 가장 크고, 그 뒤로는 점점 작아짐. 대신 비교기가 늘어나 cost와 hit time이 증가
---
#### LRU Replacement Policy
- set안의 칸이 모두 차 있으면 가장 오랫동안 쓰이지 않은 블록을 내쫓는다
- Direct mapped는 들어갈 칸이 하나뿐이라서 replacement policy 사용하지 않음

---
#### 문제 29
교재의 4-way set-associative 캐시 그림입니다. 32비트 byte 주소를 쓰고, 블록 하나는 one-word(32비트 데이터)이며, **index 범위가 0~511**입니다.

- (a) 캐시에 저장되는 데이터 용량은 몇 KB입니까? 
	- 8KB
		- set 수 = 512 
		- 블록 수 = 512 x 4 = 2048
		- 데이터 용량 = 2048 x 4바이트 = 2KB x 4 = 8KB
- (b) 데이터 용량과 블록 크기를 그대로 두고 4-way를 direct-mapped로 바꾸면 index는 몇 비트입니까? 
	- 11비트
- (c) 4-way 구조와 데이터 용량을 그대로 두고 블록 크기를 8바이트로 늘렸습니다. 예 또는 아니오로 답하세요. 
    - 1. byte offset 필드가 2비트에서 3비트로 늘어난다.
	    - 예
	    - 바이트 오프셋 = 블록 안에서 몇 번째 비트인가 = log<sub>2</sub> (블록 바이트 수) = log<sub>2</sub>8 = 3
    - 2. 블록이 커져서 spatial locality의 손실이 생긴다.
	    - 아니오
	    - 블록이 커지면 한번에 이웃 데이터를 더 많이 가져온다 그래서 spatial locality를 더 잘 활용할 수 있게 된다
	    - 손실이 아니라 이득.
	    - 블록이 커졌을 때 생기는 문제는 블록 수가 줄어 자리 경쟁이 심해지고, miss penalty가 커지는 것임
    - 3. index 범위가 늘어나서, 주소에서 index가 차지하는 영역이 넓어지고 tag 범위는 1비트 줄어든다.
	    - 아니오
	    - index는 9비트에서 8비트로 줄어들고 tag는 변하지 않는다
    - 4. 주소에서 tag로 쓰이는 범위는 31~12번째 비트가 된다.
	    - 아니오
	    - tag는 변경 전후 모두 31~11 번째 비트 (21비트)
- 블록이 4바이트에서 8바이트가 됨 → 바이트 오프셋이 3비트로 증가 → 캐시 용량은 8KB 그대로인데 블록 하나의 크기가 커졌으니 블록 수는 절반이 됨 → set 수도 512개에서 256개로 절반이 됨 → 가리킬 set이 줄어들었으니까 index는 8비트가 됨

### 변형 문제

**문제 30.** one-word 블록 8개짜리 캐시입니다. 블록 주소 0, 8, 16, 0, 8, 24, 0 순서로 접근합니다. 처음에는 비어 있고, 교체는 LRU를 씁니다. 다음 각 구조의 miss 수는?

- (a) Direct-mapped → 7회
- (b) 2-way set-associative → 7회
	- 2way 인데도 hit이 발생하지 않는 이유는 다시 접근하려는 블록이 이미 LRU에 의해 제거되기 때문
- (c) 4-way set-associative → 4회
	- 4,5,7번째 cache hit

**문제 31.** 블록 1024개, 8-word(32B) 블록, 32비트 주소입니다.

- (a) 데이터 용량은 몇 KB입니까?
	- 32KB
- (b) DM, 4-way, FA 각각의 index와 tag 비트 수는?
	- DM index 10비트 tag 17비트
	- 4way index 8비트 tag 19비트
	- FA index 0비트 tag 27비트
- (c) DM에서 valid까지 포함한 전체 비트 수는 몇 Kibit입니까?
	- 8word 블록이라 32B x 8 = 256비트
	- 블록 하나 = 데이터 256 + tag 17 + valid 1 = 274Bit
	- 전체 = 1024 x 274 = 274Kibit

**문제 32.** 블록 128개, 블록 크기 32바이트인 direct-mapped 캐시입니다. byte 주소 5000의 블록 주소, offset, index, tag는?
- 블록주소 = 5000 / 32 = 156
- offset = 5000 mod 32 = 8
	- 블록 주소 구할 때 나온 나머지가 offset임
- index = 156 mod 128 = 28
- tag = 156 / 128 = 1