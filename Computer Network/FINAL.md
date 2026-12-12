### 1. IP 주소체계와 헤더
1. IPv4 주소 구조, 클래스, 네트워크·호스트 부분, 프리픽스·서브넷 마스크
2. 서브넷 계산 : 마스크, 네트워크 주소, 브로드캐스트 주소, 호스트 범위, 개수
3. FLSM, VLSM 설계 원리와 절차, 두 방식의 차이, 주소 배정 순서
4. IPv4 헤더 필드 이름과 역할 : Version, IHL, Total Length, Identification, DF·MF, Offset, TTL, Protocol, Checksum
5. IP헤더의 16진수 덤프 해독
6. IP 단편화 : 발생 조건, DF·MF·Offset, 8바이트 단위, 목적지 재조립
7. IPv4, IPv6 헤더 비교 : 크기, 길이 필드, TTL/Hop Limit, Protocol/Next Header, 체크섬, 단편화

### 2. 라우팅 프로토콜
1. 목적지 네트워크, Next Hop, 직접 연결 경로, AD, Metric
2. 라우팅 테이블 읽기C·S·R·O, 목적지, `[AD/Metric]`, Next Hop, 출력 인터페이스
3. 정적 라우팅과 기본 경로: 설정 의미, 왕복 경로, `/0`의 사용 조건
4. RIP, OSPF 경로 비교 : 홉 수와 누적 Cost로 경로 선택
5. 프로토콜별 핵심 값 : AD, RIP 홉 제한, 갱신 주기, OSPF Cost 계산 기준

### 3. 전송계층과 TCP, UDP
1. TCP·UDP 기본 차이와 헤더 구조·크기, Window·Checksum의 역할
2. MSS와 데이터 분할, MTU 헤더 크기, 세그먼트 개수, 마지막 데이터 크기
3. Seq, ACK : 바이트 번호, 누적 ACK, 양방향 독립 번호, SYN, FIN의 번호 소비
4. 헤더 길이 필드 : HLEN×4, 옵션·패딩, IP 전체 길이에서 TCP 데이터 크기 계산
5. 상황별 TCP 제어 플래그 : SYN·ACK·FIN·RST·PSH·URG
6. 3-Way Handshake : Seq·ACK, 각 단계의 의미
7. **4-Way Handshake**: 그림, 플래그, Half-Close, TIME_WAIT의 이유
8. UDP의 고정 8바이트 헤더, Length 의미, TCP와의 길이 필드 비교
