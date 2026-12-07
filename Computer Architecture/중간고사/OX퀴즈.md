
- lw/sw의 offset은 바이트 단위이므로 Shift left 2를 거치지 않고, beq의 offset은 워드 단위이므로 Shift left 2를 거친다
- 단일 사이클 데이터패스에서는 명령어를 보관하는 Instruction Register가 필요하지 않다
	- Instruction Register는 다중 사이클에서 필요해진다
- beq의 16비트 offset으로 도달할 수 있는 범위는 (PC+4) 기준 
	- 부호 있는 16비트 → ±2¹⁵ 워드 = ±2¹⁷ 바이트 = ±128KB
- 다중 사이클 제어기는 opcode 만으로 제어 워드가 결정되므로 단일 사이클과 같은 디코더로 구현할 수 없다
	- 같은 opcode라도 <mark style="background:rgba(136, 49, 204, 0.2)">클럭마다 다른 제어 신호가 필요하므로</mark> FSM (State machine, 순차회로)가 필요함

- MIPS에서 exception이 발생하면 하드웨어는 현재 PC를 $ra에 저장한 뒤 exception handler로 이동한다 
	-> <mark style="background:rgba(136, 49, 204, 0.2)">틀림, $ra가 사용중이라고 가정할 수 없으므로 전용 레지스터 EPC에 PC를 저장하고, 원인은 Cause 레지스터에 기록함. 복귀는 rfe로 EPC에서 PC를 복원함</mark>

- 1에서 2 상승 클럭 단계는 명령 종류를 구분하지 않고 수행하므로, Rtype 명령에서도 ALUOut에 branch target이 저장된다. 그러나 값이 덮어써지므로 무관함. R-type은 2->3 클럭에 연산 결과로, lw,sw는 주소로 덮어쓰므로 side effect가 없음. beq일 때만 그 값이 실제로 사용됨.

- ALUOut 출력이 레지스터 파일의 Write data 쪽과 메모리 주소 쪽으로 동시에 연결되어 있으므로, 둘 중 하나만 선택하는 DEMUX가 반드시 필요하다
	- 틀림
	- <mark style="background:rgba(136, 49, 204, 0.2)">값이 양쪽으로 가더라도 RegWrite, MemRead/MemWrite,IRWrite 등 enable 신호가 켜지지 않으면 저장, 접근이 일어나지 않음. 따라서 DEMUX가 필요없음</mark>

- 슬라이드 FSM에서 ALUSrcB = 11이 선택하는 입력과 사용 상태는?
	- sign-extended immediate <<2, 상태1 (Decode)에서 branch target 계산
	- ALUSrcB : 00=B, 01=4, 10=imm, 11=imm<<2
	- 상태 1에서 ALUSrcA=0(PC), ALUSrcB=11, ALUOp=00으로 PC+4+(imm<<2)를 계산함

- PC의 write enable 신호를 만드는 논리식
	- PCWrite OR (PCWriteCond AND Zero)
	- 무조건 갱신과 조건부 갱신을 합친다
		- Fetch와 jump에서는 PCWrite로 무조건 갱신하고, beq에서는 PCWriteCond와 Zero가 모두 1일때만 갱신하므로 OR(AND) 구조가 됩니다.

- jump 주소는 `PC[31:28]` 과 `instruction[25:0]<<2` 를 결합해 만드는데, 두 값을 합치기 위해 별도의 MUX가 필요함
	- 상위 4비트와 하위 28비트는 비트 위치가 겹치지 않으므로 버스 라인을 그대로 이어 붙이면 됩니다. MUX는 필요 없습니다.


- sw 명령에서 B 레지스터에 저장할 값이 들어가는 시점과, 그 값이 실제로 메모리에 기록되는 시점을 고르면
	- 2번째 에지, 4번째 에지 
	- (1->2 클럭 상승, 3->4 클럭 상승)
		- 2번째 에지 : 1번째 클럭 구간이 끝나는 순간, 1번째 구간 동안 IR의 rt 필드가 레지스터 파일에서 값을 선택해 내보내고 있다가, 이 에지에서 B에 저장됨
		- 4번째 에지 : 3번째 클럭 구간이 끝나는 순간, 3번째 구간 동안 ALUOut(주소)가 메모리 주소로, B가 Write data로 와 있고 MemWrite=1 인 상태에서, 이 에지에서 메모리에 기록됨

- 완성된 multi cycle 설계에서 R-type 명령을 실행할 때, 2번째 에지 직후 ALUOut에는 분기 목적지 주소가 들어있다
	- 1→2 단계는 모든 명령이 똑같이 수행합니다. 
	- 1→2 단계는 명령과 무관하게 PC+4+imm×4를 ALUOut에 넣습니다. 
	- R-type이면 3번째 에지에 A op B 결과로 덮어써지므로 side effect가 없습니다

- beq의 2→3클럭 구간에서 Zero=1일 때 PC에 들어가는 값은 어디서 오는가?
	- ALUOut 레지스터 (PCSource=01)
	- ALU가 비교에 쓰이는 동안 목적지 주소는 어디에 보관되어 있었나요? 
		- 이 구간의 ALU는 A−B 비교에 쓰이고 있으므로, 1→2클럭에 미리 계산해 둔 ALUOut의 분기 목적지를 PC로 보냅니다. 이 경로가 원래 그림에 없어서 PCSource MUX를 추가했습니다(7주차 2차시 30:21~50:50).

- beq에서 rs와 rt가 다르면 (Zero=0), 2->3 클럭 동안 PC는 아무 값도 받지 않고 1번째 에지에 저장된 PC+4를 그대로 유지한다
	- 이 구간에서 PCWrite=0, PCWriteCond=1 이므로 Zero=0 이면 PC 쓰기 조건이 0임. PC는첫번째 에지에 들어간 PC+4를 유지하고, 그것이 다음 명령 주소가 됨.

