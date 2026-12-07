앞서 공부했던 Static Branch Prediction과 Dynamic Branch Prediction의 구분 기준과 비슷합니다.

|구분|Static Scheduling|Dynamic Scheduling|
|---|---|---|
|누가 순서를 결정하는가?|컴파일러|CPU 하드웨어|
|언제 결정하는가?|프로그램 실행 전|프로그램 실행 중|
|명령어 재배치|컴파일러가 수행|CPU가 수행|
|대표적인 기술|Static Dual Issue, Loop Unrolling|Out-of-order Execution|
|하드웨어 복잡도|상대적으로 낮음|높음|
|주요 장치|컴파일러의 스케줄링 기능|Reservation Station, ROB 등|

----

**문제 21.** 다음 코드에서 add가 EX 단계에서 overflow를 일으킵니다.

```
200 and $3, $1, $2
204 sub $4, $5, $6
208 add $7, $7, $8
20C or  $9, $10, $11
210 lw  $12, 0($13)
```

- (a) add가 EX 단계에 있을 때 ID와 IF 단계에 있는 명령어는?
	- or, lw
	- add(208)가 EX에 있으면 바로 다음 명령어 or(20C)는 ID에, 그다음 lw(210)는 IF에 있습니다. 파이프라인에서는 명령어가 한 단계씩 차례로 뒤따라오기 때문입니다.
- (b) 정상적으로 완료되는 명령어는?
	- and, sub
	- exception을 일으킨 명령어보다 앞선 명령어들은 정상적으로 완료됨
- (c) Cause 레지스터 값과, 다음에 인출하는 명령어의 주소(16진수)는?
	- Cause=1, 다음 클럭에 인출되는 명령어의 주소는 0x8000 0180
	- Cause 레지스터에는 레지스터 번호가 아니라 **exception의 원인 코드**가 들어갑니다. 수업에서는 1비트로 가정했고, 0은 정의되지 않은 opcode, 1은 overflow입니다. 이 문제는 overflow이므로 1입니다.
- (d) $7의 값은 갱신됩니까?
	- 안됨. overflow를 일으킨 명령어는 목적 레지스터에 결과를 쓰지 않음

**문제 22.** 3GHz 4-way multiple issue 프로세서의 최대 BIPS, 최대 IPC, 최소 CPI는?
- 12BIPS, 최소 CPI 0.25, 최대 IPC 4
- 최대 IPC는 한 클럭에 issue할 수 있는 명령어 수이므로 4입니다.
- 최대 BIPS = 클럭 주파수 × IPC = 3 × 10⁹ × 4 = 12 × 10⁹ 명령어/초, 즉 12 BIPS입니다.
- 최소 CPI = 1 / IPC = 0.25입니다.

**문제 23.**  위 반복문을 2번 펼친 코드입니다. 교재의 dual-issue 가정을 따릅니다.

```
Loop: addi $s1, $s1, -8
      lw   $t0, ...
      lw   $t1, ...
      addu $t0, $t0, $s2
      addu $t1, $t1, $s2
      sw   $t0, ...
      sw   $t1, ...
      bne  $s1, $zero, Loop
```

offset은 신경 쓰지 않아도 됩니다.

- (a) 최소 몇 클럭에 스케줄링할 수 있습니까?
	- 5개
	- 5클럭이 최소인 이유는 의존  때문입니다. lw $t1은 load/store 슬롯이 하나뿐이라 빨라야 2클럭째에 들어갑니다. 그러면 addu $t1은 load-use latency 때문에 4클럭째, sw $t1은 다음 패킷인 5클럭째가 됩니다.
- (b) 그때의 IPC는?
	- 1.6

**문제 24.** 예 또는 아니오로 답하세요.

- (a) Static multiple issue에서는 하드웨어가 실행 중에 함께 issue할 명령어를 결정한다.
	- 아니오. static 방식은 컴파일러가 실행 전에 issue packet으로 묶는다
- (b) Dynamic scheduling은 명령어를 out-of-order로 실행하지만, 결과의 commit은 in-order로 한다.
	- 예
- (c) Loop unrolling에서 서로 다른 레지스터를 쓰는 것은 antidependence(name dependence)를 없애기 위해서다.
	- 예
- (d) Exception이 발생하면, 그 명령어보다 앞선 명령어들도 모두 flush된다.
	- 아니오
	- 앞선 명령어는 완료하고 exception을 일으킨 명령어와 그 뒤의 명령어만 flush
- (e) Interrupt는 overflow처럼 CPU 내부에서 발생하는 사건을 말한다.
	- 아니오
	- 외부 I/O 컨트롤러에서 발생