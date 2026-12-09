#### 테이블 생성 및 데이터 조작

- 테이블 명명 규칙
	- 테이블 이름은 문자로 시작
	- 전체 길이는 1~30자
	- `A~Z, a~z, 0~9, _, $` 만 사용
- 테이블 생성
	```sql
	CREATE TABLE CTEST1
	( 
	DEPTNO INT(2),
	DNAME VARCHAR(14),
	LOC VARCHAR(13),
	PRIMARY KEY(DEPTNO)
	);
	```
- 제약조건 
	- NOT NULL
	- UNIQUE : 삽입되는 값이 유일해야함
	- PRIMARY KEY
	- FOREIGN KEY

- INSERT
	- 하나의 레코드(행)을 삽입
	- INSERT INTO TABLE(컬럼1,컬럼2,...,컬럼N) VALUES (값1,값2,...,값N);
```sql
INSERT INTO CTEST1(DEPTNO,DNAME,LOC) VALUES (1,'DATABASE','DASOL-424');

INSERT INTO CTEST1 VALUES(2,'COMPUTER','DASOL-413');
```

- NULL 값의 삽입
	- NULL 값을 NULL로 표현
	- 만약 NULL값에 대해 기재하지 않으려면 정확한 칼럼명을 순서대로 나열해야함
```SQL
INSERT INTO CTEST2 VALUES(200221292,'PARK DI BI', NULL);
INSERT INTO CTEST2 (S_ID, S_NAME) VALUES (200421293, 'KANG DI BI');
```

- 테이블 복사 및 데이터 복사
	- 테이블 복사 (스키마 & 데이터) : 기본키와 외래키는 복사되지 않음
	```SQL
	CREATE TABLE 복사테이블 SELECT 컬럼 FROM 원본테이블 [WHERE 조건문];
	CREATE TABLE CTEST3 SELECT * FROM CTEST2[WHERE 조건문];
	```
	- 테이블 구조만 복사 : 기본키와 외래키 같이 복사됨
		`CREATE TABLE (IF NOT EXISTS) CTEST3 LIKE CTEST2;`
	- 데이터 복사
		`INSERT INTO CTEST3 SELECT * FROM CTEST2;`

- UPDATE
	- 하나 혹은 다중의 레코드(행)을 수정
```SQL
UPDATE 테이블명
SET 바꿀 컬럼 = 바꿀 데이터
WHERE 조건 ;

UPDATE CTEST2
SET S_DEP = 2
WHERE S_ID = 199821290;

UPDATE CTEST2
SET S_DEP = 1
WHERE S_DEP IS NULL;
```

- 전체 레코드 수정
	- 조건절 WHERE 없으면 전체를 수정
```SQL
UPDATE CTEST2
SET S_DEP = 1;
```

- DELETE FROM WHERE
	- 하나 또는 다중의 레코드(행) 삭제
	- 무결성 제약조건
```SQL
DELETE FROM 테이블명
WHERE 조건;

DELETE FROM CTEST2
WHERE S_ID = 200621290;
```

- 전체 레코드 삭제
	- 조건절 WHERE 없으면 전체를 삭제
```SQL
DELETE FROM CTEST2;
```

--- 
예제

1. 아래의 구조를 가진 Students 테이블을 생성하시오
	- sid : int, PRIMARY KEY
	- userName : varchar(10), NOT NULL
	- age : int
	- major : varchar(25)
	- cid : int
```SQL
CREATE TABLE STUDENTS
( 
sid INT,
userNAME VARCHAR(10) NOT NULL,
age INT,
major VARCHAR(25),
cid INT,
PRIMARY KEY(sid));
```

2. Students 테이블에 아래의 데이터 입력하시오
	- (101, 'Abel', 27, 'Chemistry', 45132)
	- (102, 'Dela', 24, 'Philosophy', 45132)
	- (112, 'Benny', 30, 'Accounting', 13579)
	- (122, 'Crystal', 22, 'Architecture', 24571)
	- (124, 'Jack', 35, 12468)
```SQL
INSERT INTO STUDENTS VALUES(101, 'Abel', 27, 'Chemistry', 45132);
INSERT INTO STUDENTS VALUES(102, 'Dela', 24, 'Philosophy', 45132);
INSERT INTO STUDENTS VALUES(112, 'Benny', 30, 'Accounting', 13579);
INSERT INTO STUDENTS VALUES(122, 'Crystal', 22, 'Architecture', 24571);
INSERT INTO STUDENTS(sid, userName, age, cid) VALUES(124,'Jack',35,12468);
```

3. BENNY 학생의 전공을 Computer Engineering으로 바꾸는sql문을 작성하시오.
```sql
UPDATE STUDENTS
SET major = 'Computer Engineering'
WHERE userName = 'Benny';
```

4. 이름에 a가 포함되는 학생의 정보(데이터)를 삭제하는 sql문을 작성하시오.
```sql
DELETE FROM STUDENTS
WHERE userName  LIKE '%a%';
```

5. Students 테이블의 구조와 데이터를 복사한 upStudents테이블을 생성하시오
```sql
CREATE TABLE upStudents SELECT * FROM STUDENTS;
CREATE TABLE upStudents LIKE STUDENTS:
INSERT INTO upStudents SELECT * FROM Students;
```
