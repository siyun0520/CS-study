## Stored Program

### Trigger
- 테이블에 Insert, Update, Delete 작업이 발생하면 자동으로 수행
- 데이터의 무결성 보장 장치
- 사용자가 직접 실행X
```
DELIMITER $$
CREATE TRIGGER trigger_name
	trigger_time trigger_event
	ON 테이블명 FOR EACH ROW 
	[trigger_order] 
	// FOLLOWS 다른 트리거가 실행된 다음에 현재 트리거 실행| PRECEDES 현재 트리거가 실행된 다음에 다른 트리거 실행
	BEGIN
		트리거 코딩부
	END $$
DELIMITER ; 
```
- 트리거 종류
	- AFTER 트리거 
		- 테이블에 변경 작업이 일어났을 때 작동하는 트리거 (변경 작업 후 실행)
	- BEFORE 트리거
		- 테이블에 변경 작업이 일어나기 전에 작동하는 트리거 (변경 작업 전 실행)
- NEW 테이블과 OLD 테이블
	- 트리거에서 변경 작업이 수행되면 임시로 사용되는 시스템 테이블
	- 별도 테이블이 아닌 가상적인 테이블 참조
	- UPDATE 트리거에서는 NEW와 OLD를 모두 사용함
	- OLD →DELETE로 삭제된 데이터 또는 UPDATE로 바뀌기 전의 데이터 
	- NEW →INSERT로 삽입된 데이터 또는 UPDATE로 바뀐 후의 데이터
![[Pasted image 20261211125254.png]]![[Pasted image 20261211125304.png|395]]

- Trigger의 활용
- 변경되기 전 데이터를 저장할 백업 테이블 생성
``` sql
CREATE TABLE backup_DEPT
(
	DEPTNO int(10),
	DNAME varchar(14),
	LOC varchar(13),
	modType char(4), //변경 유형 (수정 or 삭제)
	modDate date //변경된 날짜
);
```

- 데이터를 수정했을 때 작동하는 dept_up_trg 트리거
```sql
DELIMITER $$
CREATE TRIGGER dept_up_trg
	AFTER UPDATE
	ON DEPT
	FOR EACH ROW
BEGIN
	INSERT INTO backup_DEPT VALUES(OLD.DEPTNO, OLD.NAME, OLD.LOC, '수정', CURDATE());
END $$
DELIMITER ;
```
- 데이터를 삭제했을 때 작동하는 dept_del_trg 트리거
```sql
DELIMITER $$
CREATE TRIGGER dept_del_trg
	AFTER DELETE
	ON DEPT
	FOR EACH ROW
BEGIN
	INSERT INTO backup_DEPT VALUES(OLD.DEPTNO, OLD.NAME, OLD.LOC, '삭제', CURDATE());
END $$
DELIMITER;
```
- 데이터를 삽입하기 점 작동하는 sal_in_trg 트리거
```sql
DELIMITER $$
CREATE TRIGGER sal_in_trg
	BEFORE INSERT
	ON EMP
	FOR EACH ROW
BEGIN
	IF NEW.sal < 800 THEN
		SET NEW.sal = 0;
	ELSEIF NEW.sal > 4500 THEN
		SET NEW.sal = 4500;
	END IF;
END $$
DELIMITER;
```

### Cursor
- 프로시저 내부에서 복수 행을 처리할 때 사용하는 구성요소
- 파일 포인터가 열린 파일에서의 현재 위치를 표시하는 것처럼 커서는 결과 집합에서 현재 위치를 표시
- 쿼리의 결과 행 집합에서 한 행씩 옮겨가며 명령 처리
- 커서 기본 사용 순서
	- DECLARE - OPEN - FETCH - CLOSE
![[Pasted image 20261211131553.png|435]]

```sql
DELIMITER $$
CREATE PROCEDURE info_hiredate(IN p_year CHAR(5))
BEGIN
	DECLARE cnt INT DEFAULT 0;
	DECLARE empName VARCHAR(10);
	DECLARE endOfRow BOOLEAN DEFAULT FALSE; //행의 끝 여부
	
	DECLARE userCursor CURSOR FOR //커서 선언
		SELECT ename
		FROM emp
		WHERE YEAR(HIREDATE) = p_year;
		
	DECLARE CONTINUE HANDLER FOR NOT FOUND SET endOfRow = TRUE;
	//행의 끝일 때 HANDLER 정의
	
	OPEN userCursor; //커서 열기
	cloop: WHILE TRUE DO
		FETCH userCURSOR INTO empName;
		IF endOfRow THEN
			LEAVE cloop;
		END IF;
		
		SET cnt=cnt+1;
		SELECT CONCAT(cnt, '번', empName);
		
	END WHILE;
	CLOSE userCursor;
END $$
DELIMITER ;
```
### Index
- SQL 명령문의 처리 속도를 향상시키기 위해 특정 컬럼에 대해 생성하는 개체
	- 데이터 검색 시 데이터에 더 빠른 접근
	- 테이블에 저장된 데이터를 액세스 하기 위한 목적
	- INSERT, UPDATE 속도 저하 단점
- 클러스터형 인덱스
	- 테이블당 하나만 생성 가능
	- 내용 자체가 순서대로 정렬되어 있는 책 같음
- 보조 인덱스 (비클러스터형 인덱스)
	- 찾아보기가 별도로 있어 -> 찾아보기로 페이지 확인 후 내용 확인하는 책 같음
	- 테이블당 여러개 생성 가능
- 자동 생성 인덱스
	- 기본키 설정 시 자동으로 기본키 열에 클러스터형 인덱스 생성
		- 기본키 설정 -> 클러스터형 인덱스
		- UNIQUE 제약 조건 설정 -> 보조 인덱스