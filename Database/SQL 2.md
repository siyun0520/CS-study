#### ORDER BY

- EMP TABLE에서 모든 칼럼을 출력하되, JOB을 기준으로 오름차순 정렬하고 JOB이 같으면 HIREDATE를 기준으로 내림차순 정렬
```sql
SELECT *
FROM EMP
ORDER BY JOB ASC, HIREDATE DESC;
```
- EMP TABLE에서 EMPNO, ENAME, SAL을 출력하되, SAL을 기준으로 내림차순 정렬하고 SAL이 같으면 EMPNO를 기준으로 오름차순 정렬
```SQL
SELECT EMPNO, ENAME, SAL
FROM EMP
ORDER BY SAL DESC, EMPNO ASC;
```

#### WHERE
- 조건 지정
- SELECT, UPDATE, DELETE + WHERE 조건;
```SQL
SELECT ENAME, JOB
FROM EMP
WHERE JOB = 'SALESMAN';
```

#### BETWEEN ... AND ...
- 범위 검색 수행
- WHERE 컬럼명 BETWEEN 시작 값 AND 끝 값;
- WHERE 컬럼 >= 값1 AND 컬럼 <= 값2 과 같은 결과
- 부정은 NOT BETWEEN ... AND ...
```SQL
SELECT ENAME, JOB, SAL
FROM EMP
WHERE SAL BETWEEN 1000 AND 2000;
```

#### IN
- 조건에 다수의 나열된 값을 지정하여 매칭되는 값을 추출
- WHERE 컬럼명 IN (값1, 값2,...);
- 컬럼명 = 값1 OR 컬럼명 = 값2 OR 컬럼명 = 값3 OR ..과 같은 결과
- 부정은 NOT IN (LIST)
```SQL
SELECT ENAME, JOB
FROM EMP
WHERE JOB IN ('ANALYST','CLERK');
```

#### LIKE
- 문자열 완전 혹은 부분 매칭 수행
- 와일드카드 %(다수의 문자), _ (하나의 문자) 사용
- 부정은 NOT LIKE
```SQL
SELECT ENAME, JOB
FROM EMP
WHERE ENAME LIKE '%A%';
```

```SQL
SELECT ENAME, JOB
FROM EMP
WHERE ENAME LIKE '__L%';
// 이때 _ 두번 사용했으므로 두 글자 의미함
```
#### IS NULL
- NULL 값을 검색할 경우 반드시 논리 연산자 = 대신 IS NULL 사용
- 부정은 IS NOT NULL
```SQL
SELECT ENAME, COMM
FROM EMP
WHERE COMM IS NULL;
```

#### 다중 조건 적용
- AND와 OR을 동시에 사용할 때는 소괄호를 사용하여 연산자 우선순위 지정
```SQL
SELECT MGR, SAL
FROM EMP
WHERE MGR = 7698 OR (MGR = 7839 AND SAL > 1500);
```

#### 연산자 예제
- EMP TABLE에서 이름(ENAME)이 사전 배열 상 A에서 H 사이에 있는 사원의 모든 정보를 이름을 기준으로 오름차순으로 출력
```SQL
SELECT *
FROM EMP
WHERE ENAME BETWEEN 'A' AND 'H'
ORDER BY ENAME ASC;
```
- EMP TABLE에서 이름(ENAME)에 알파벳 A가 포함되고 급여(SAL)가 2000 이상인 사원의 모든 정보 출력
```SQL
SELECT *
FROM EMP
WHERE ENAME LIKE '%A%' AND SAL >= 2000;
```
- EMP 테이블에서 자신의 상관(MGR)이 없는 직책(JOB) 출력
```SQL
SELECT DISTINCT JOB
FROM EMP
WHERE MGR IS NULL;
```
#### 단일 행 함수의 형식
- 인자들을 받아서 하나의 값을 반환
- 하나의 행에 대해 하나의 결과를 반환
- 데이터 형을 수정
- 충접해서 사용할 수도 있음
```sql
FUNCTION_NAME(column | expression, [arg1,arg2,...])
```

#### LOWER, LCASE
- 소문자로 변환
#### UPPER, UCASE
- 대문자로 변환

```sql
SELECT DNAME, LOWER(DNAME)
FROM DEPT;
```
#### REPLACE
- 문자열의 일부분을 치환
- REPLACE(컬럼, ‘해당 문자열’, ‘바꿀 문자열’)
```SQL
SELECT LOC, REPLACE(LOC, 'NEW','HAPPY')
FROM DEPT;
```
#### CONCAT
- 문자열에 문자 혹은 문자열을 결합
```SQL
SELECT ENAME, CONCAT('DB_',ENAME,'님')
FROM EMP;
```

#### SUBSTRING, MID
- 문자열의 일부를 반환
- 컬럽 데이터의 일부분을 반환
- SUBSTRING(컬럼, 시작 인덱스, 끝 인덱스)
- MID(컬럼,2,4)
```SQL
SELECT JOB, SUBSTRING(JOB,1,3)
FROM EMP;
```

#### LENGTH
- 문자열의 길이를 반환 (문자열의 길이 측정)
```SQL
SELECT JOB, LENGTH(JOB)
FROM EMP;
```

#### REVERSE
- 문자열을 거꾸로 뒤집은 문자열을 반환
```SQL
SELECT JOB, REVERSE(JOB)
FROM EMP;
```

### 치환 함수
- DATE_FORMAT
	- 날짜를 지정한 형식에 맞게 문자열로 변환
```SQL
SELECT DATE_FORMAT(NOW(),'%Y %M %D %W
);
```
- TIME_FORMAT
	- 시간을 지정한 형식에 맞게 문자열로 변환
```SQL
SELECT TIME_FORMAT(NOW(),'%p %k %i %s');
```
- STR_TO_DATE
	- 문자열을 날짜 데이터로 변환
	- 날짜 포함 시 DATE(년-월-일) 값
	- 시간 포함 시 TIME(시:분:초) 값 반환
	- str이 유효하지 않은 값을 포함할 시 NULL 반환
```sql
SELECT STR_TO_DATE('25.09.2020 14.41','%d.%m.%Y %H.%i');
```
- CAST
	- 데이터 형식 변환
	- CAST (expression AS TYPE)
		- CAST (24 AS CHAR(2));
		- CAST('4' AS UNSIGNED);
		- CAST('20190927' AS DATE);
	- CAST 괄호 안의 순서 바꾸면 오류


![[Pasted image 20261008135908.png|521]]
### 숫자 함수
- ROUND
	- 두 번째 인자+1 자릿수에서 반올림한 결과 값 반환
	- ROUND(숫자, 자릿수)
```sql
SELECT SAL, ROUND(SAL/100,0)
FROM EMP;
```
- TRUNCATE
	- 두 번째 인자 자릿수 아래로 버린 결과 값 반환
	- TRUNCATE (숫자, 자릿수)
```SQL
SELECT TRUNCATE(4234.19565, -1);
```
- MOD
	- 첫 번째 인자를 두 번째 인자로 나눈 나머지 계산
```SQL
SELECT SAL, MOD(SAL,100)
FROM EMP;
```
- POW
	- 첫 번째 인자의 두 번째 인자 제곱 계산
```SQL
SELECT SAL, POW(SAL,2)
FROM EMP;
```
### 단일 행 함수의 중첩
- 함수는 중첩되어 사용할 수 있음
- 가장 깊이 있는 함수가 먼저 연산을 수행
```SQL
SELECT CONCAT(UPPER(JOB),LOWER(ENAME))
FROM EMP;
```