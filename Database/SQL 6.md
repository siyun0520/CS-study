
#### 스토어드 프로그램
- MySQL에서 제공하는 프로그램 언어 기능
- 쿼리를 하나로 묶어 이름을 붙이고 호출하는 원리로 동작
- Stored Procedure
- Stored Function
- Trigger
- Cursor

- 변수 선언
	- DECLARE 변수 이름 데이터 형식;
	- `DECLARE num1 INT;` num1 변수 선언
- 값 대입
	- SET 변수이름 = 값;
	- `SET num1=100;` num1 변수에 값 대입

#### Stored Procedure
- 쿼리의 집합으로서 어떠한 동작을 일관 처리하는데 사용
- 모듈화해서 필요할 때마다 호출

- 스토어드 프로시저의 코딩할 부분을 묶는 역할
	- `DELIMITER $$`
	- 종료 문자를 `$$`으로 변경한다

```SQL
DELIMITER $$
CREATE PROCEDURE 스토어드프로시저이름(매개변수)
BEGIN
	SQL 프로그램 코딩부
	
END $$
DELIMITER;
```

- 생성한 스토어드 프로시저 호출(실행)
	- `CALL 스토어드프로시저이름();`

- 입력 매개변수 지정
	- `IN 입력매개변수이름 데이터형식`
- 출력 매개변수 지정
	- `OUT 출력매개변수이름 데이터형식`
- 입력 매개변수가 있는 스토어드 프로시저 실행
	- `CALL 프로시저이름(전달값)`

```SQL
DELIMITER $$
CREATE PROCEDURE userPROC()
BEGIN
	SELECT * FROM EMP;
	SELECT * FROM DEPT;
END $$
DELIMITER ;

CALL userPROC();
```

- 저장된 스토어드 프로시저의 확인
	- `SHOW CREATE PROCEDURE userPROC;`

- Stored Procedure의 활용
	- STD 테이블 생성
```sql
CREATE TABLE STD
(
SNO INT PRIMARY KEY,
SNAME VARCHAR(14) NOT NULL,
AGE INT NOT NULL
);
```
- 이 테이블에 데이터 삽입을 여러 번 수행
	- 이때 Stored Procedure 활용
- 매개변수 
```SQL
DELIMITER $$
CREATE PROCEDURE ADD_STD
(
IN P_SNO INT,
IN P_SNAME VARCHAR(14),
IN P_AGE INT
)
BEGIN
	INSERT INTO STD VALUES (P_SNO, P_SNAME, P_AGE);

END $$
DELIMITER;

CALL ADD_STD(10,'PARK',21);
CALL ADD_STD(20,'JANG',18);
```
```SQL
DELIMITER $$
CREATE PROCEDURE PRINT_STD(IN P_SNO INT)
BEGIN
	SELECT * FROM STD WHERE SNO = P_SNO;
END $$
DELIMITER ;

CALL PRINT_STD(20);
```

- 조건에 따라 분기하는 명령 (이중 분기)
```SQL
IF 조건1 THEN
	SQL 명령1;
ELSEIF 조건2 THEN
	SQL 명령2;
	...
ELSE
	SQL 명령N;
END IF;
```

```SQL
DELIMITER $$
CREATE PROCEDURE PRINT_NUM(IN NUM INT)
BEGIN
	IF(NUM>10) THEN
		SELECT NUM;
	ELSEIF(NUM<10)THEN
		SELECT NUM * 10;
	ELSE
		SELECT POW(NUM,2);
	END IF;
END $$
DELIMITER;
```

- CASE 문 - 조건에 따라 분기하는 명령 (다중 분기)
```SQL
// SELECT 문에서의 CASE 사용
CASE
	WHEN 조건1 THEN '반환 값'
	WHEN 조건2 THEN '반환 값'
	ELSE '반환 값'
END;
```
```SQL
// Stored Procedure 내에서의 CASE 사용
CASE
	WHEN 조건1 THEN
		SQL 명령1;
	WHEN 조건2 THEN
		SQL 명령2;
	ELSE
		SQL 명령N;
END CASE;
```

- EMP 테이블에 존재하는 7876번 사원의 급여가 1300 미만이면 LOW, 1300이상 2900미만이면 MIDDLE, 2900 이상이면 HIGH로 표시
```SQL
SELECT EMPNO, ENAME, JOB, SAL,
(CASE
	WHEN SAL < 1300 THEN 'LOW'
	WHEN SAL < 2900 THEN 'MIDDLE'
	ELSE 'HIGH'
END)AS 'RANK'
FROM EMP
WHERE EMPNO = 7876;
```

- 앞의 SQL문을 응용하여 EMPNO를 입력받아 '이름(ENAME), 급여(SAL), 급여정도(HIGH, MIDDLE, LOW)' 를 구분하는 Stored Procedure를 작성한다

```SQL
DELIMITER $$
CREATE PROCEDURE RANK_SAL (IN P_EMPNO INT(10))
BEGIN
	SELECT ENAME, SAL,
		(CASE
			WHEN SAL < 1300 THEN 'LOW'
			WHEN SAL < 2900 THEN 'MIDDLE'
			ELSE 'HIGH'
		END) AS 'GRADE'
	FROM EMP
	WHERE EMPNO = P_EMPNO;
END $$
DELIMITER;

CALL RANK_SAL(7876);
```

- WHILE문 
	- 조건이 참인 동안 while 문 내의 명령을 반복함
```sql
WHILE 조건 DO
	SQL 명령문;
END WHILE;
```

- LABEL지정
	- WHILE 문에 LABEL을 지정
- ITERATE문
	- ITERATE 문을 만나면 바로 WHILE 문으로 이동하여 다시 조건 비교
- LEAVE문
	- LEAVE 문을 만나면 WHILE 문을 빠져나옴

예제
- 1~100의 수 중 5의 배수를 제외한 나머지 수들의 합계를 구하는데, 합이 500이 넘지 않도록 하는 프로그램

```SQL
DELIMITER $$
CREATE PROCEDURE CAL_SUM()
BEGIN
	DECLARE i INT;
	DECLARE sum INT;
	SET i=1;
	SET sum=0;
myLoop: WHILE (i<=100) DO
	IF(i%5=0) THEN
		SET i=i+1;
		ITERATE myLoop;
	END IF;
SET sum = sum +i;
	IF (sum > 500) THEN
		SET sum = sum -i;
		LEAVE myLoop;
	END IF;
SET i=i+1;
END WHILE myLoop;

SELECT sum AS TOTAL;

END $$
DELIMITER ;
```

- Exception
	- 오류 처리 DECLARE 액션 HANDLER FOR 오류조건 처리할 문장;
		- 액션 : 오류가 발생했을 때의 행동을 정의
			- CONTINUE ; 처리할 문장 부분을 처리하고 계속 진행
			- EXIT ; 처리할 문장 부분을 처리하고 Stored Procedure 종료
		- 오류 조건 : 어떤 오류를 처리할 것인지 지정
		- 오류 조건 값
			- MYSQL_ERRORCODE
			- SQLSTATE
			- SQLWARNING
			- SQLEXCEPTION

- Stored Function 스토어드 함수
	- 사용자 정의 함수
	- SELECT문 안에서 호출
	- RETURNS문으로 하나의 값을 반환
```sql
DELIMITER $$
CREATE FUNCTION 스토어드 함수 이름(매개변수)
	RETURNS 반환 형식
BEGIN 
	SQL 프로그래밍 코딩부
	RETURN 반환값;
END $$
DELIMITER ;
SELECT 스토어드함수이름();
```


- 스토어드 함수 생성 시 시스템 변수인 log_bin_trust_function_creators를 on으로 변경
```sql
SHOW global variables like 'log_bin_trust_function_creators';
SET global log_bin_trust_function_creators = 1;
```

```
mysql> SET GLOBAL log_bin_trust_function_creators=1;
Query OK, 0 rows affected, 1 warning (0.03 sec)

mysql> SHOW GLOBAL VARIABLES LIKE 'log_bin_trust_function_creators';
+---------------------------------+-------+
| Variable_name                   | Value |
+---------------------------------+-------+
| log_bin_trust_function_creators | ON    |
+---------------------------------+-------+
1 row in set (0.00 sec)
```

- Stored Function 활용
- 출생연도를 입력하면 나이가 출력되는 함수
```SQL
DELIMITER $$
CREATE FUNCTION getAgeFunc(byear INT)
	RETURNS INT
BEGIN
	DECLARE age INT;
	SET age = YEAR(CURDATE()) - byear +1;
	RETURN age;
END $$
DELIMITER;

SELECT getAgeFunc(1988);
```
- 10%의 세율을 얻는 함수
```sql
DELIMITER $$
CREATE FUNCTION tax(p_value INT)
	RETURNS DECIMAL(5,2)
BEGIN
	RETURN (p_value * 0.1);
END $$
DELIMITER ;

SELECT tax(1300);
```

- Stored Function 생성한 함수 확인 
	- SHOW CREATE FUNCTION 함수명;

- 프로시저 삭제 : DROP PROCEDURE 프로시저명;
- 함수 삭제 : DROP FUNCTION 함수명;

![[Pasted image 20261211125150.png]]

---


```
mysql> DELIMITER $$
mysql> CREATE PROCEDURE userPROC()
    -> BEGIN
    -> SELECT * FROM EMP;
    -> SELECT * FROM DEPT;
    -> END $$
ERROR 1304 (42000): PROCEDURE userPROC already exists
mysql> DELIMITER ;
mysql> CALL userPROC();
+-------+--------+-----------+------+------------+---------+---------+--------+
| EMPNO | ENAME  | JOB       | MGR  | HIREDATE   | SAL     | COMM    | DEPTNO |
+-------+--------+-----------+------+------------+---------+---------+--------+
|  7369 | SMITH  | CLERK     | 7902 | 1980-12-17 |  800.00 |    NULL |     20 |
|  7499 | ALLEN  | SALESMAN  | 7698 | 1981-02-20 | 1600.00 |  300.00 |     30 |
|  7521 | WARD   | SALESMAN  | 7698 | 1981-02-22 | 1250.00 |  500.00 |     30 |
|  7566 | JONES  | MANAGER   | 7839 | 1981-04-02 | 2975.00 |    NULL |     20 |
|  7654 | MARTIN | SALESMAN  | 7698 | 1981-09-28 | 1250.00 | 1400.00 |     30 |
|  7698 | BLAKE  | MANAGER   | 7839 | 1981-03-01 | 2850.00 |    NULL |     30 |
|  7782 | CLARK  | MANAGER   | 7839 | 1981-06-09 | 2450.00 |    NULL |     10 |
|  7788 | SCOTT  | ANALYST   | 7566 | 1982-12-09 | 3000.00 |    NULL |     20 |
|  7839 | KING   | PRESIDENT | NULL | 1981-11-17 | 5000.00 |    NULL |     10 |
|  7844 | TURNER | SALESMAN  | 7698 | 1981-09-08 | 1500.00 |    0.00 |     30 |
|  7876 | ADAMS  | CLERK     | 7788 | 1983-01-12 | 1100.00 |    NULL |     20 |
|  7900 | JAMES  | CLERK     | 7698 | 1981-12-03 |  950.00 |    NULL |     30 |
|  7902 | FORD   | ANALYST   | 7566 | 1981-12-03 | 3000.00 |    NULL |     20 |
|  7934 | MILLER | CLERK     | 7782 | 1982-01-23 | 1300.00 |    NULL |     10 |
+-------+--------+-----------+------+------------+---------+---------+--------+
14 rows in set (0.08 sec)

+--------+------------+----------+
| DEPTNO | DNAME      | LOC      |
+--------+------------+----------+
|     10 | ACCOUNTING | NEW YORK |
|     20 | RESEARCH   | DALLAS   |
|     30 | SALES      | CHICAGO  |
|     40 | OPERATIONS | BOSTON   |
+--------+------------+----------+
4 rows in set (0.13 sec)

Query OK, 0 rows affected (0.13 sec)

mysql> SHOW CREATE PROCEDURE userPROC;
+-----------+-----------------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------+----------------------+----------------------+--------------------+
| Procedure | sql_mode                                                                                                              | Create Procedure                                                                                          | character_set_client | collation_connection | Database Collation |
+-----------+-----------------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------+----------------------+----------------------+--------------------+
| userPROC  | ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION | CREATE DEFINER=`root`@`localhost` PROCEDURE `userPROC`()
BEGIN
SELECT * FROM EMP;
SELECT * FROM DEPT;
END | cp850                | cp850_general_ci     | utf8mb4_0900_ai_ci |
+-----------+-----------------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------+----------------------+----------------------+--------------------+
1 row in set (0.02 sec)

mysql> SHOW CREATE PROCEDURE userPROC\G
*************************** 1. row ***************************
           Procedure: userPROC
            sql_mode: ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION
    Create Procedure: CREATE DEFINER=`root`@`localhost` PROCEDURE `userPROC`()
BEGIN
SELECT * FROM EMP;
SELECT * FROM DEPT;
END
character_set_client: cp850
collation_connection: cp850_general_ci
  Database Collation: utf8mb4_0900_ai_ci
1 row in set (0.00 sec)


mysql> CREATE TABLE STD
    -> (
    -> SNO INT PRIMARY KEY,
    -> SNAME VARCHAR(14) NOT NULL,
    -> AGE INT NOT NULL
    -> );
Query OK, 0 rows affected (0.11 sec)

mysql> DELIMITER $$
mysql> CREATE PROCEDURE ADD_STD
    -> (IN P_SNO INT,
    -> IN P_SNAME VARCHAR(14),
    -> IN P_AGE INT)
    -> BEGIN INSERT INTO STD VALUES (P_SNO, P_SNAME, P_AGE);
    -> END $$
Query OK, 0 rows affected (0.03 sec)

mysql> DELIMITER ;
mysql> CALL ADD_STD(20,'JANG',18);
Query OK, 1 row affected (0.04 sec)

mysql> CALL ADD_STD(10,'PARK',21);
Query OK, 1 row affected (0.03 sec)

mysql> DELIMITER $$
mysql> CREATE PROCEDURE PRINT_STD (IN P_SNO INT)
    -> BEGIN SELECT * FROM STD WHERE SNO=P_SNO;
    -> END $$
Query OK, 0 rows affected (0.02 sec)

mysql> DELIMITER ;
mysql> CALL PRINT_STD(20);
+-----+-------+-----+
| SNO | SNAME | AGE |
+-----+-------+-----+
|  20 | JANG  |  18 |
+-----+-------+-----+
1 row in set (0.01 sec)

Query OK, 0 rows affected (0.01 sec)

mysql> DELIMITER $$
mysql> CREATE PROCEDURE PRINT_NUM (IN NUM INT)
    -> BEGIN
    -> IF (NUM > 10) THEN SELECT NUM;
    -> ELSEIF (NUM < 10) THEN SELECT NUM*10;
    -> ELSE SELECT POW(NUM,2);
    -> END IF;
    -> END $$
Query OK, 0 rows affected (0.03 sec)

mysql> DELIMITER ;
mysql> CALL PRINT_NUM(5);
+--------+
| NUM*10 |
+--------+
|     50 |
+--------+
1 row in set (0.02 sec)

Query OK, 0 rows affected (0.03 sec)

mysql> CALL PRINT_NUM(10);
+------------+
| POW(NUM,2) |
+------------+
|        100 |
+------------+
1 row in set (0.02 sec)

Query OK, 0 rows affected (0.03 sec)

mysql> CALL PRINT_NUM(20);
+------+
| NUM  |
+------+
|   20 |
+------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

mysql> SELECT EMPNO, ENAME, JOB, SAL,
    -> (CASE
    -> WHEN SAL < 1300 THEN 'LOW'
    -> WHEN SAL < 2900 THEN 'MIDDLE'
    -> ELSE 'HIGH'
    -> END) AS 'RANK'
    -> FROM EMP
    -> WHERE EMPNO = 7876;
+-------+-------+-------+---------+------+
| EMPNO | ENAME | JOB   | SAL     | RANK |
+-------+-------+-------+---------+------+
|  7876 | ADAMS | CLERK | 1100.00 | LOW  |
+-------+-------+-------+---------+------+
1 row in set (0.02 sec)

mysql> DELIMITER $$
mysql> CREATE PROCEDURE RANK_SAL (IN P_EMPNO INT(10))
    -> BEGIN
    -> SELECT ENAME, SAL,
    -> (CASE
    -> WHEN SAL < 1300 THEN 'LOW'
    -> WHEN SAL < 2900 THEN 'MIDDLE'
    -> END) AS 'GRADE'
    -> FROM EMP
    -> WHERE EMPNO = P_EMPNO;
    -> END $$
Query OK, 0 rows affected, 1 warning (0.01 sec)

mysql> DELIMITER ;
mysql> DELIMITER $$
mysql> CREATE PROCEDURE CAL_SUM()
    -> BEGIN
    -> DECLARE i INT;
    -> DECLARE sum INT;
    -> SET i=1;
    -> SET sum=0;
    -> myLoop: WHILE (i<=100) DO
    -> IF(i%5=0) THEN
    -> SET i=i+1;
    -> ITERATE myLoop;
    -> END IF;
    -> SET sum = sum +i;
    -> IF (sum > 500) THEN
    -> SET sum = sum -i;
    -> LEAVE myLoop;
    -> END IF;
    -> SET i=i+1;
    -> END WHILE myLoop;
    -> SELECT sum AS TOTAL;
    -> END $$
Query OK, 0 rows affected (0.04 sec)

mysql> DELIMITER ;
mysql> CALL CAL_SUM();
+-------+
| TOTAL |
+-------+
|   490 |
+-------+
1 row in set (0.02 sec)

Query OK, 0 rows affected (0.03 sec)

mysql> DELIMITER $$
mysql> CREATE PROCEDURE errorProc1()
    -> BEGIN
    -> DECLARE CONTINUE HANDLER FOR 1146
    -> SELECT '이 테이블은 존재하지 않습니다' AS '메시지';
    -> SELECT * FROM DEPT;
    -> SELECT * FROM noTable;
    -> SELECT * FROM EMP;
    -> END $$
Query OK, 0 rows affected (0.04 sec)

mysql> DELIMITER ;
mysql> CALL errorProc1();
+--------+------------+----------+
| DEPTNO | DNAME      | LOC      |
+--------+------------+----------+
|     10 | ACCOUNTING | NEW YORK |
|     20 | RESEARCH   | DALLAS   |
|     30 | SALES      | CHICAGO  |
|     40 | OPERATIONS | BOSTON   |
+--------+------------+----------+
4 rows in set (0.00 sec)

+------------------+
| ???              |
+------------------+
| ? ???? ???? ???? |
+------------------+
1 row in set (0.01 sec)

+-------+--------+-----------+------+------------+---------+---------+--------+
| EMPNO | ENAME  | JOB       | MGR  | HIREDATE   | SAL     | COMM    | DEPTNO |
+-------+--------+-----------+------+------------+---------+---------+--------+
|  7369 | SMITH  | CLERK     | 7902 | 1980-12-17 |  800.00 |    NULL |     20 |
|  7499 | ALLEN  | SALESMAN  | 7698 | 1981-02-20 | 1600.00 |  300.00 |     30 |
|  7521 | WARD   | SALESMAN  | 7698 | 1981-02-22 | 1250.00 |  500.00 |     30 |
|  7566 | JONES  | MANAGER   | 7839 | 1981-04-02 | 2975.00 |    NULL |     20 |
|  7654 | MARTIN | SALESMAN  | 7698 | 1981-09-28 | 1250.00 | 1400.00 |     30 |
|  7698 | BLAKE  | MANAGER   | 7839 | 1981-03-01 | 2850.00 |    NULL |     30 |
|  7782 | CLARK  | MANAGER   | 7839 | 1981-06-09 | 2450.00 |    NULL |     10 |
|  7788 | SCOTT  | ANALYST   | 7566 | 1982-12-09 | 3000.00 |    NULL |     20 |
|  7839 | KING   | PRESIDENT | NULL | 1981-11-17 | 5000.00 |    NULL |     10 |
|  7844 | TURNER | SALESMAN  | 7698 | 1981-09-08 | 1500.00 |    0.00 |     30 |
|  7876 | ADAMS  | CLERK     | 7788 | 1983-01-12 | 1100.00 |    NULL |     20 |
|  7900 | JAMES  | CLERK     | 7698 | 1981-12-03 |  950.00 |    NULL |     30 |
|  7902 | FORD   | ANALYST   | 7566 | 1981-12-03 | 3000.00 |    NULL |     20 |
|  7934 | MILLER | CLERK     | 7782 | 1982-01-23 | 1300.00 |    NULL |     10 |
+-------+--------+-----------+------+------------+---------+---------+--------+
14 rows in set (0.02 sec)

Query OK, 0 rows affected (0.06 sec)

mysql> DELIMITER $$
mysql> CREATE PROCEDURE errorProc2()
    -> BEGIN
    -> DECLARE EXIT HANDLER FOR 1146
    -> SELECT '이 테이블은 존재하지 않습니다
    '> ^C
mysql> CREATE PROCEDURE errorProc2()
    -> BEGIN
    -> DECLARE EXIT HANDLER FOR 1146
    -> SELECT 'This table does not exist' AS 'message';
    -> SELECT * FROM DEPT;
    -> SELECT * FROM noTable;
    -> SELECT * FROM EMP;
    -> END $$
Query OK, 0 rows affected (0.03 sec)


mysql> CALL errorProc2();
    -> CALL errorProc2() $$
+--------+------------+----------+
| DEPTNO | DNAME      | LOC      |
+--------+------------+----------+
|     10 | ACCOUNTING | NEW YORK |
|     20 | RESEARCH   | DALLAS   |
|     30 | SALES      | CHICAGO  |
|     40 | OPERATIONS | BOSTON   |
+--------+------------+----------+
4 rows in set (0.00 sec)

+---------------------------+
| message                   |
+---------------------------+
| This table does not exist |
+---------------------------+
1 row in set (0.01 sec)

Query OK, 0 rows affected (0.02 sec)

+--------+------------+----------+
| DEPTNO | DNAME      | LOC      |
+--------+------------+----------+
|     10 | ACCOUNTING | NEW YORK |
|     20 | RESEARCH   | DALLAS   |
|     30 | SALES      | CHICAGO  |
|     40 | OPERATIONS | BOSTON   |
+--------+------------+----------+
4 rows in set (0.02 sec)

+---------------------------+
| message                   |
+---------------------------+
| This table does not exist |
+---------------------------+
1 row in set (0.03 sec)

Query OK, 0 rows affected (0.03 sec)

mysql> DELIMITER ;

mysql> SHOW GLOBAL VARIABLES LIKE 'log_bin_trust_function_creators';
+---------------------------------+-------+
| Variable_name                   | Value |
+---------------------------------+-------+
| log_bin_trust_function_creators | OFF   |
+---------------------------------+-------+
1 row in set (0.10 sec)


mysql> SET GLOBAL log_bin_trust_function_creators=1;
Query OK, 0 rows affected, 1 warning (0.03 sec)

mysql> SHOW GLOBAL VARIABLES LIKE 'log_bin_trust_function_creators';
+---------------------------------+-------+
| Variable_name                   | Value |
+---------------------------------+-------+
| log_bin_trust_function_creators | ON    |
+---------------------------------+-------+
1 row in set (0.00 sec)

mysql> DELIMITER $$
mysql> CREATE FUNCTION getAgeFunc(byear INT)
    -> RETURNS INT
    -> BEGIN
    -> DECLARE age INT;
    -> SET age=YEAR(CURDATE()) - byear +1;
    -> RETURN age;
    -> END $$
Query OK, 0 rows affected (0.03 sec)

mysql> DELIMITER ;
mysql> SELECT getAgeFunc(1988);
+------------------+
| getAgeFunc(1988) |
+------------------+
|               39 |
+------------------+
1 row in set (0.03 sec)

mysql> SELECT getAgeFunc(2000);
+------------------+
| getAgeFunc(2000) |
+------------------+
|               27 |
+------------------+
1 row in set (0.00 sec)

mysql> DELIMITER $$
mysql> CREATE FUNCTION tax(p_value INT)
    -> RETURNS DECIMAL(5,2)
    -> BEGIN
    -> RETURN (p_value *0.1);
    -> END $$
Query OK, 0 rows affected (0.03 sec)

mysql> DELIMITER ;
mysql> SELECT tax(1300);
+-----------+
| tax(1300) |
+-----------+
|    130.00 |
+-----------+
1 row in set (0.00 sec)

mysql> SHOW CREATE FUNCTION tax;
+----------+-----------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------+----------------------+----------------------+--------------------+
| Function | sql_mode                                                                                                              | Create Function                                                                                                     | character_set_client | collation_connection | Database Collation |
+----------+-----------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------+----------------------+----------------------+--------------------+
| tax      | ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION | CREATE DEFINER=`root`@`localhost` FUNCTION `tax`(p_value INT) RETURNS decimal(5,2)
BEGIN
RETURN (p_value *0.1);
END | cp850                | cp850_general_ci     | utf8mb4_0900_ai_ci |
+----------+-----------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------+----------------------+----------------------+--------------------+
1 row in set (0.00 sec)

mysql> DROP PROCEDURE ADD_STD;
Query OK, 0 rows affected (0.07 sec)

mysql> DROP FUNCTIOn getAgeFunc;
Query OK, 0 rows affected (0.03 sec)

mysql>
```