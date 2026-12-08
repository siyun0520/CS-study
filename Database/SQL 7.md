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