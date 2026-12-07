
**1) 실행 시간에 memory stall 추가**

```
CPU 시간 = (실행 클럭 + memory stall 클럭) × Tc
CPI      = base CPI + 명령어당 stall 클럭
```
hit time은 base CPI에 이미 들어있다고 가정함. miss로 추가되는 시간만 stall로 따로 계산

**2) 명령어당 stall 클럭 (명령어 캐시와 데이터 캐시를 나눠서 계산)**

```
I-cache stall = 1 × I-miss rate × miss penalty
D-cache stall = (load/store 비율) × D-miss rate × miss penalty
```
- 명령어 캐시: 모든 명령어가 인출되므로 명령어당 접근이 1번
- 데이터 캐시: lw와 sw만 접근하므로 그 비율만큼만 접근


**3) AMAT (평균 메모리 접근 시간)**

```
AMAT = hit time + miss rate × miss penalty
```

hit time도 포함

**4) Multilevel Cache **

```
CPI = base CPI + (L1 miss rate × L2 접근 시간) + (global miss rate × 메인 메모리 penalty)
```
- **global miss rate**: 전체 접근 중 메인 메모리까지 내려가는 비율
- **local miss rate**: L2에 들어온 접근 중 L2에서 miss가 나는 비율
	- global ÷ L1 miss rate로 구하고, 항상 global 이상
- L1 (primary cache) → focus on minimal hit time
- L2 cache → focus on low miss rate to avoid main memory access
	- 그래서 L1은 보통 single 캐시보다 작고, L1 블록은 L2 블록보다 작다.

**5) penalty는 클럭 수로 바꿔서 쓴다**

```
penalty(클럭) = 메모리 접근 시간 ÷ Tc
```

클럭이 빨라져도 메모리 접근 시간(ns)은 그대로
그래서 penalty의 클럭 수가 늘어난다

- base CPI를 낮출수록 전체 시간 중 stall의 비중이 커짐
- 클럭을 올려도 메모리 지연에는 효과가 없음

### 교재 예제 1: Calculating Cache Performance

I-miss 2%, D-miss 4%, base CPI 2, penalty 100클럭, load/store 36%일 때:

```
I stall = 0.02 × 100        = 2.00
D stall = 0.36 × 0.04 × 100 = 1.44
CPI     = 2 + 2.00 + 1.44   = 5.44
```

- 캐시가 완벽해서 miss가 없다면 CPI는 2이므로, 5.44 / 2 = **2.72배** 빨라진다
- base CPI를 1로 줄이면 CPI가 4.44가 되고, stall이 차지하는 비중은 63%에서 77%로 커진다
- 클럭을 2배로 올리면 penalty가 200클럭이 되어 CPI는 2 + 4 + 2.88 = 8.88
	- speedup은 5.44 / (8.88 × 0.5) ≈ **1.23*

### 교재 예제 2: AMAT

클럭 1ns, hit time 1클럭, miss rate 5%, penalty 20클럭일 때:  
AMAT = 1 + 0.05 × 20 = 2클럭 = **2ns**

### 교재 예제 3: 멀티레벨 캐시

base CPI 1.0, 4GHz(Tc 0.25ns), 메인 메모리 100ns, 명령어당 L1 miss rate 2%일 때:

- 메모리 penalty = 100 / 0.25 = 400클럭
- L1만 있으면 CPI = 1 + 0.02 × 400 = **9.0**
- L2(접근 5ns = 20클럭, global miss rate 0.5%)를 추가하면 CPI = 1 + 0.02 × 20 + 0.005 × 400 = 1 + 0.4 + 2.0 = **3.4**
- speedup은 9.0 / 3.4 ≈ **2.6**
- L2의 local miss rate는 0.5% ÷ 2% = 25%

---

**문제 33.** base CPI 1.5, I-miss 3%, D-miss 5%, load/store 30%, miss penalty 80클럭입니다.

- (a) 명령어당 stall 클럭은?
	- I stall = 2.4
	- D stall = 1.2
- (b) CPI는?
	- 5.1
- (c) 캐시가 완벽할 때(miss 없음)와 비교하면 몇 배 느립니까?
	- 3.4배
- (d) 메모리 접근 시간은 그대로 두고 클럭만 2배로 올리면, 원래보다 몇 배 빨라집니까? 소수 둘째 자리까지 구하세요.
	- 1.17
	- penalty 클럭 수가 2배가 되고 Tc가 절반이 됨
	- 새 stall = 0.03 × 160 + 0.3 × 0.05 × 160 = 4.8 + 2.4 = 7.2
	- 새 CPI   = 1.5 + 7.2 = 8.7
	- speedup  = (5.1 × Tc) / (8.7 × Tc/2) = 5.1 / 4.35 ≈ 1.17

**문제 34.** 클럭 0.5ns, hit time 1클럭, miss rate 4%, miss penalty 50클럭입니다. AMAT를 클럭 수와 ns로 각각 구하세요.
- 3클럭, 1.5ns
- AMAT = 1+0.04 x 50 = 3클럭
- 3 x 0.5ns = 1.5ns

**문제 35.** 2GHz 프로세서, base CPI 1.0, 메인 메모리 접근 80ns, 명령어당 L1 miss rate 4%입니다.

- (a) L1만 있을 때 CPI는?
	- 2GHz이므로 Tc(클럭주기)=1/(2x10^9) = 0.5ns
	- memory penalty = 80/0.5 = 160 클럭
	- CPI = 1.0 + (0.04 x 160) = 7.4
- (b) 접근 시간 10ns인 L2를 추가하고, 메인 메모리까지 가는 global miss rate가 1%일 때 CPI는?
	- L2 접근 = 10ns / 0.5ns = 20클럭
	- CPI = 1 + 0.04 x 20 + 0.01 x 160 = 1 + 0.8 + 1.6 = 3.4
- (c) (a) 대비 (b)의 speedup은? 소수 둘째 자리까지 구하세요.
	- 7.4  / 3.4 ≈ 2.17
- (d) L2의 local miss rate는?
	- global miss rate / L1 miss rate = 0.01 / 0.04 = 0.25

**문제 36.** 예 또는 아니오로 답하세요.

- (a) L1 캐시는 miss rate를 낮추는 데, L2 캐시는 hit time을 줄이는 데 중점을 둔다.
	- 아니오
	- L1은 hit time을 줄이는데, L2는 miss rate를 낮추는 데 집중한다
- (b) 메모리 접근 시간이 같아도 클럭을 높이면 miss penalty의 클럭 수가 커진다.
	- 예
- (c) base CPI가 낮아질수록 전체 실행 시간에서 memory stall이 차지하는 비율이 커진다.
	- 예
- (d) L2의 local miss rate는 global miss rate보다 항상 작거나 같다.
	- 아니오
	- 항상 크거나 같다
- (e) 일반적으로 L1의 블록 크기는 L2의 블록 크기보다 작다.
	- 예