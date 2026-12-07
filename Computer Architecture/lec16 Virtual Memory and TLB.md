
1) Virtual Memory Concept
	- 목적 : 사용자에게 물리 메모리의 크기와 위치를 숨김
	- 각 프로세스는 2<sup>n</sup> 바이트짜리 가상 주소 공간을 갖고, 그 중 일부만 실제 물리 메모리에 올림. 나머지는 디스크 (swap 공간)에 둔다
2) Paging and Address Translation
	- 가상 공간은 page, 물리 메모리는 frame이라는 같은 크기의 조각으로 나눈다
	- address translation
		- 가상 주소 = VPN (virtual page number) | offset
		- 물리 주소 = PFN (physical frame number) | offset
		- offset은 변환하지 않고 그대로 쓰고 VPN만 PFN으로 바꿈
```
offset 비트 = log₂(페이지 크기)
VPN 비트   = 가상 주소 비트 − offset
PFN 비트   = 물리 주소 비트 − offset
```
3) Page table
	- 프로세스마다 하나씩 있고 메모리에 저장됨. VPN으로 indexing
	- 각 항목 (PTE)에는 valid(resident) bit, dirty bit, reference(use) bit, PFN이 들어 있음
	- valid=0 이면 그 page는 disk에 있다
	- **page table 크기 = 2^(VPN 비트) × PTE 크기**
		- 교재 예: 32비트 가상 주소, 4KB 페이지, 4바이트 PTE이면 2²⁰ × 4B = **4MB**

4) Page fault
	- To access disk, it takes millions of clock cycles & OS가 처리함 
		- → 비용 매우 큼. → page fault 최대한 낮추도록 설계
		- placement : Fully associative
		- LRU replacement
		- write back만 가능 (write through는 디스크 쓰기가 너무 느려서 불가능)

5) Page fault handler 순서
	1) falut를 일으킨 가상 주소로 PTE 찾음
	2) 디스트에서 page 위치 찾음
	3) 교체할 frame 고름. 그 frame이 dirty면 먼저 디스크에 씀
	4) page 읽어들이고 page table 갱신
	5) fault를 일으킨 명령어부터 다시 실행

6) Effective access time (lect16 예제)
	- 메모리 접근 100ns, 디스크 접근 25ms, page fault 확률이 p일 때:

```
EAT = 100(1 − p) + 25,000,000p    (단위: ns, 25ms = 25,000,000ns)
```

- 성능 저하를 10% 이내로 막으려면:

```
110 > 100 + 25,000,000p   (1 − p ≈ 1로 근사)
p < 4 × 10⁻⁷              (참조 2,500,000번에 fault 1번 이하)
```
7) LRU 구현 (lect16)
	1) 최근에 쓴 순서대로 page를 스택에 쌓습니다. 맨 위가 MRU이고, 교체할 때는 맨 아래의 LRU page를 내보냅니다.

8) Page 크기의 장단점
	- 작은 page 
		- 내부 단편화가 적고 메모리 활용이 좋음
		- page table이 크고 fault 처리 부담이 큼
	- 큰 page
		- page table이 작고 fault 처리 부담이 적음
		- 내부 단편화가 많음


9) TLB (Translation Lookaside Buffer)

- 문제: TLB가 없으면 가상 주소로 한 번 접근할 때마다 **메모리를 최소 2번** 접근해야함. PTE를 읽는 데 1번, 실제 데이터를 읽는 데 1번
- 해결: PTE를 CPU 안에 캐싱하는 것이 TLB page table
    - 보통 16~512개 PTE, hit은 0.5~1클럭, miss는 10~100클럭, miss rate는 0.01~1%
    - 보통 **fully associative**로 만든다
- TLB miss가 나면 두 경우로 나뉨
    - page가 메모리에 있으면 page table에서 PTE를 TLB로 가져오고 다시 시도
    - page가 메모리에 없으면 page fault. OS가 처리한 뒤 명령어를 다시 시작작

10) TLB, Page table, Cache 조합 

| TLB  | Page table | Cache | 가능 여부                                         |
| ---- | ---------- | ----- | --------------------------------------------- |
| hit  | hit        | miss  | 가능 (TLB가 hit이면 page table은 실제로 보지 않음)         |
| miss | hit        | hit   | 가능                                            |
| miss | hit        | miss  | 가능                                            |
| miss | miss       | miss  | 가능 (page fault 후 데이터는 반드시 cache miss)         |
| hit  | hit        | hit   | 가능                                            |
| hit  | **miss**   | 아무거나  | **불가능**: page가 메모리에 없으면 TLB에 변환 정보가 있을 수 없음   |
| miss | **miss**   | hit   | **불가능**: page가 메모리에 없으면 그 데이터가 cache에 있을 수 없음 |
**TLB ⊂ page table**, **cache ⊂ 메모리에 있는 page**

11) 3C와 설계 trade-off (lect16 "Sources of Misses")

| 바꾸는 것   | 줄어드는 miss       | 대가                                               |
| ------- | --------------- | ------------------------------------------------ |
| 캐시 크기 ↑ | capacity miss   | 접근 시간 증가                                         |
| 연관도 ↑   | conflict miss   | 접근 시간 증가                                         |
| 블록 크기 ↑ | compulsory miss | miss penalty 증가, 너무 크면 블록 수가 줄어 miss rate가 다시 증가 |

12) 공통 프레임워크 (교재 5.8)
	- 캐시, TLB, 가상메모리는 모두 같은 네 가지 질문으로 정리할 수 있음
		- 블록을 어디에 둘지(배치), 
		- 어떻게 찾을지(검색), 
		- 무엇을 교체할지(교체), 
		- 쓰기를 어떻게 처리할지(쓰기 정책)

---

**문제 37.** 32비트 가상 주소, page 크기 8KB, 물리 메모리 1GB(물리 주소 30비트), PTE 4바이트입니다.

#### 문제 조건

|항목|주어진 값|변환|
|---|---|---|
|가상 주소|32비트|\(2^{32}\) Bytes|
|Page 크기|8KB|\(2^{13}\) Bytes|
|물리 메모리|1GB|\(2^{30}\) Bytes|
|물리 주소|30비트|—|
|PTE 크기|4Bytes|32비트|

- (a) offset 비트 수는?
	- 8KB = 8 x 1024 = 8192 = 2<sup>13</sup> Bytes
	- 8192개의 Byte 위치를 구분해야하므로  Offset = log<sub>2</sub>(8192) = 13bits
- (b) VPN 비트 수와 PFN 비트 수는?
	- VPN = 가상 주소 비트 - offset 비트 = 32 - 13 = 19bits
	- PFN = 물리 주소 비트 - offset 비트 = 30 - 13 = 17bits
- (c) 프로세스 하나의 page table 크기는 몇 MB입니까?
	- VPN이 19비트이므로 표현 가능한 가상 페이지 개수는 2<sup>19</sup> 개
	- 각 PTE가 4바이트이므로 PageTableSize = 2<sup>19</sup> x 4 = 2<sup>21</sup> Bytes = 2MB

**문제 39.** frame이 3개 있고, LRU로 교체합니다. page 참조 순서는 1, 2, 3, 1, 4, 2, 5, 1, 2입니다. 처음에는 비어 있습니다. page fault는 몇 번 일어납니까?
- 7번

**문제 40.** 예 또는 아니오로 답하세요. 

- TLB는 frame 주소 대응 정보를 한 곳에만 저장할 수 있는 direct-mapped 방식을 사용한다.
	- 아니오
	- fully associative 방식 사용
- 가상 메모리 접근이 TLB에서 hit이면, page table을 다시 접근해서 물리 주소를 얻는다.
	- 아니오
	- TLB에서 hit이면 page table 보지 않음
- page table에 없는 물리 주소 번지가 TLB에는 존재할 수 있다.
	- 아니오
- TLB가 없다면, 가상 메모리 한 번의 접근에 최소 두 번 이상 실제 메모리를 접근해야 한다.
	- 예
	- PTE 읽는 데 1번, 실제 데이터를 읽는 데 1번
- 가상 메모리로 사용할 수 있는 최대 주소 크기는 실제 장착된 물리 메모리 크기 이하로 제한된다.
	- 아니오
- TLB miss, page table hit, cache hit인 경우는 가능하다.
	- 예
- 연관도를 높이면 compulsory miss가 줄어든다.
	- 아니오. conflict miss가 감소함
- 가상 메모리는 write-through 방식을 쓴다.
	- 아니오. write back 방식 사용