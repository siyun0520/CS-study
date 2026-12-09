1. 리버스 엔지니어링의 이해
2. 리버스 엔지니어링 툴
	1. 이뮤니티 디버거
		- ModuleEntryPoint ; 운영체제에서 프로그램으로 처음 진입하는 지점
			- 역할 
				- 프로그램의 스택과 힙 초기화
				- 전역/정적 변수 초기화
				- main 함수 호출
				- main이 종료되면 종료 루틴 (exit()) 호출
		- main 함수의 EntryPoint에서 Printf 찾기
			- 어셈블리어 창에서 Search for - All referenced text strings
				- 문자열 검색 하는 이유
					- 프로그램 기능 파악
					- 악성 코드 분석
					- 디버깅 및 취약점 분석
					- 출력 루틴 식별
		- 문자열 찾은 다음 Follow in Disassembler 타고 들어가면 main 함수 시작 위치에 브레이크 포인트 설정되어있음 - F4 누르면 브레이크 포인트 설정한 줄까지 실행
			- F7으로 프로그램 한줄씩 분석
				- PUSH EBP 
				- MOV EBP, ESP
				- SUB ESP, 40 ; ESP에서 64 뺀다 (스택에 0x40 (10진수 64) 바이트 공간 할당)
				- PUSH EBX, PUSH ESI, PUSH EDI ; 스택에 EBX, ESI, EDI 값 저장
				- `LEA EDI , DWORD PTR SS : [EBP-40]` ; EBP에서 0x40 뺀 주소를 EDI에 저장