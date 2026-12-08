
#### 데이터베이스 생성
CREATE DATABASE dbplus;

#### 데이터베이스 목록 확인
(테이블 이름 목록 조회)
SHOW DATABASES;
#### 테이블 상세 정보 조회
SHOW TABLES STATUS;
#### 해당 테이블 인덱스 정보 조회
SHOW INDEX FROM EMP;

#### SQL 입력 시 대소문자 구별하지 않고 작성 가능
#### 작업하고자 하는 데이터베이스 선택
USE 또는 \u + 데이터베이스명;

#### 현재 데이터 베이스 확인
SELECT DATABASE();

#### 데이터 베이스 삭제
DROP DATABASE 삭제할 데이터베이스명;

#### 존재 여부 확인 후 삭제
DROP DATABASE IF EXISTS 삭제할 데이터베이스명;

#### 외부에 저장된 SQL 명령문 파일을 읽어서 실행
SOURCE 파일명;

#### SQL 종결 기호 변경
DELIMITER 기호
```sql
DELEMITER //
```

#### DESC
- 테이블의 상세 칼럼 정보 확인 가능
- DESC 테이블명;

#### SHOW COLUMNS
- SHOW COLUMNS FROM 테이블명;

#### 모든 행과 열 선택
- 기본 값은 오름차순 (ASC)
```sql
SELECT * FROM EMP;
```

#### 질의 결과로 반환될 칼럼 선택
- 특정 컬럼만 선택
- , 로 컬럼 구분
```sql
SELECT DEPTNO, DNAME
FROM DEPT;
```

#### 모든 컬럼 선택
- SELECT * FROM DEPT;

#### 연산자
```
- + - * / ()
```
- 문자열에는 적용 불가
- 연산자를 컬럼에 사용할 경우 컬럼명은 그대로 나옴
```sql
SELECT DEPTNO, DEPTNO/10, DNAME
FROM DEPT;
```

#### 컬럼에 대한 별칭 사용
- AS 키워드 사용
- SELECT 컬럼명 AS 별칭
- 생략 가능
```sql
SELECT DEPTNO/10 AS NUMBER, DNAME AS 이름
FROM DEPT;
```

#### NULL
- 아무런 값이 아니라는 뜻
- NULL 값을 포함한 수식은 계산 되지 않음
```sql
SELECT EMPNO, COMM, COMM* 10 AS COMM2
FROM EMP;
```

#### IFNULL
- NULL값을 특정한 값으로 치환함
- 값1이 NULL이면 값2로 대치하고 
- 그렇지 않으면 값1을 출력
```sql
SELECT EMPNO, IFNULL (COMM,1) * 10 AS COMM
FROM EMP;
```
#### DISTINCT
- 중복되는 열 제거
- 다중 컬럼에도 적용 가능
```sql
SELECT DISTINCT JOB, DEPTNO
FROM EMP;
```

#### ORDER BY
- ROW 값을 정렬 (기본 값은 오름차순)
	- ASC : 오름차순
	- DESC : 내림차순
- ORDER BY 컬럼 (ASC | DESC)
- SQL 문의 가장 뒤에 옴
```sql
SELECT ENAME, JOB
FROM EMP
ORDER BY JOB;
```
- 만약 NULL 값인 경우 오름차순에서는 가장 처음에, 내림차순에서는 가장 나중에 등장
- 컬럼명 대신 숫자 (인덱스)를 사용할 수도 있음
- 복수의 컬럼에 대한 정렬도 가능
```sql
SELECT ENAME, JOB
FROM EMP
ORDER BY JOB, 1 DESC
//이때 1은 ENAME 컬럼을 지칭함
```
#### CLEAR
- SQL 클라이언트 실행할 시 화면을 클리어할 때 사용하는 명령어
- system clear 혹은 system cls

---

#### DDL 데이터 정의 언어
- 스키마, 테이블, 뷰, 인덱스를 정의하거나 변경, 삭제할 때 사용하는 언어
- CREATE
- DROP
- ALTER
- RENAME
- TRUNCATE

#### DML 데이터 조작 언어
- 사용자가 질의어를 통해 실질적으로 조작하는데 사용하는 언어
- INSERT
- DELETE
- UPDATE
- SELECT

#### DCL 데이터 제어 언어
- 데이터의 보안, 무결성, 회복, 병행 제어 등을 정의하는 데 사용되는 언어
- 데이터베이스 사용자의 권한을 제어하는 언어
- GRANT
- REVOKE
- COMMIT
- ROLLBACK

