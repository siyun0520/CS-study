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

--- 
예제

1.
BENNY 학생의 전공을 Computer Engineering으로 바꾸는sql문을 작성하시오.
```sql
UPDATE STUDENTS
SET MAJOR = 'Computer Engineering'
WHERE USER_NAME = 'Benny';
```


2.
이름에 a가 포함되는 학생의 정보(데이터)를 삭제하는 sql문을 작성하시오.
```sql
DELETE FROM STUDENTS
WHERE USER_NAME  LIKE '%a%';
```


3.
Students 테이블의 구조와 데이터를 복사한 upStudents테이블을 생성하시오

```sql
CREATE TABLE upStudents SELECT * FROM STUDENTS;
CREATE TABLE upStudents LIKE STUDENTS:
INSERT INTO upStudents SELECT * FROM Students;
```
