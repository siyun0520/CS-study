다중 테이블에서 데이터 검색


#### JOIN
- 하나 이상의 테이블에 대한 질의에 사용
- 일반적으로 기본키나 외래키를 사용하여 행들을 조인
- 조인의 방법
	- Inner Join
	- Outer Join
	- Self Join
	- Set Operators

#### Inner Join
- 2개의 테이블의 컬럼과 컬럼을 처리하여 데이터를 출력
- 두 테이블의 교집합 영역
- WHERE 절 / ON에 조인의 조건을 설정
	- 두 테이블의 동일한 컬럼 이름이 조건이 등장해서는 안됨
- 동일한 컬럼 이름은 테이블 이름으로 명확히 구분
	=> 두 개의 테이블을 조인할 때 양쪽 테이블에 이름이 똑같은 컬럼이 존재할 경우, 어느 테이블의 컬럼을 가리키는지 명확히 알려줘야함
```sql
SELECT DNAME,ENAME
FROM DEPT JOIN EMP
ON DEPT.DEPTNO = EMP.DEPTNO;
```
```SQL
SELECT ENAME, ENAME
FROM DEPT, EMP
WHERE DEPT.DEPTNO = EMP.DEPTNO;
```

#### Cartesian Product
- 조인의 조건이 생략되거나 유효하지 않을 때 수행되는 결과
- 모든 행이 다른 테이블의 모든 행과 조인
- 카티션 프로덕트를 피하기 위해서는 정확한 조인의 조건 설정이 필요
```SQL
SELECT *
FROM DEPT, EMP;
```

#### Equi Join
- = 을 사용하는 조인
- 공통 속성의 동등 비교만을 사용
```SQL
SELECT *
FROM DEPT, EMP
WHERE DEPT.DEPTNO = EMP.DEPTNO;
```

#### Non-EquiJoin
- =을 사용하지 않는 조인
- 정확히 일치하지 않는 컬럼들에 대한 조건을 통해 조인
```SQL
SELECT *
FROM DEPT, EMP
WHERE DEPT.DEPTNO > EMP.DEPTNO();
```
```SQL
SELECT E.EMPNO, E.ENAME, S.GRADE
FROM EMP E, SALGRAGE S
WHERE S.SAL BETWEEN S.LOSAL AND S.HISAL
ORDER BY S.GRADE DESC;
```

#### 추가 조건 사용
- 결과에 등장하는 컬럼명이 중복되는 경우 별칭을 지정함으로써 모호함을 피할 수 있음
```SQL
SELECT DEPT.DEPTNO AS 'DEPT_DEPTNO', EMP.DEPTNO AS 'EMP_DEPTNO'
FROM DEPT, EMP
WHERE DEPT.DEPTNO = EMP.DEPTNO;
```
- AND 연산자를 이용해 다중의 조건을 적용
```SQL
SELECT *
FROM DEPT, EMP
WHERE DEPT.DEPTNO = EMP.DEPTNO
AND SAL > 1000;
```

#### 테이블 별칭 사용
- 테이블의 별칭을 이용해 특정 컬럼을 지정
```SQL
SELECT D.DNAME, E.ENAME, E.JOB, E.SAL
FROM DEPT D, EMP E
WHERE D.DEPTNO = E.DEPTNO
ORDER BY D.DNAME;
```

#### Outer Join
- 두 테이블의 교집합 이외의 영역을 포함한 데이터를 출력

#### Left Join ~ on
- 왼쪽의 테이블 데이터를 기준으로 오른쪽의 테이블을 결합
- 왼쪽 데이터는 모두 출력하고 일치하는 오른쪽 데이터를 추가함
```SQL
SELECT DNAME, ENAME
FROM DEPT
LEFT JOIN EMP
ON DEPT.DEPTNO = EMP.DEPTNO();
```

#### Right Join ~ on
- 오른쪽의 테이블 데이터를 기준으로 왼쪽의 테이블을 결합
- 오른쪽의 데이터는 모두 출력하고 일치하는 왼쪽 데이터를 추가함
```sql
SELECT DNAME, ENAME
FROM DEPT
RIGHT JOIN EMP
ON DEPT.DEPTNO = EMP.DEPTNO;
```

#### Self Join
- 하나의 테이블을 조인
- 하나의 테이블에 다른 별칭을 주고 조인을 수행
```sql
SELECT A.ENAME, A.JOB, B.ENAME, B.JOB
FROM EMP A, EMP B
WHERE A.MGR = B.EMPNO;
```


#### Subquery
- 하나의 SQL 문장의 절에 중첩된 SELECT 문장
- 괄호로 묶어서 사용
- 서브 쿼리의 결과가
	- 1개면
	- ```sql
SELECT ENAME
	  FROM EMP
	  WHERE DEPTNO = (SELECT DEPTNO
					   FROM EMP
					   WHERE ENAME='SCOTT');
	  ```
		- 1개 이상이면 IN
```sql
SELECT ENAME
FROM EMP
WHERE EMPNO IN (SELECT EMPNO
				FROM EMP
				WHERE SAL > 1500);
```
- From + Subquery
	- From 절에 서브쿼리가 쓰일 수 있다 (단 반드시 별칭을 붙여야 함, 붙이지 않으면 오류)
```SQL
SELECT EMPNO, ENAME
FROM (SELECT EMPNO, ENAME
	  FROM EMP
	  WHERE SAL > 1500)AS t
WHERE ENAME LIKE 'A%';
```
- WHERE 절에 ENAME은 테이블 t의 속성

#### Group Functions
- 특정 그룹에 대해 하나의 결과를 도출
- 그룹 함수는 SELECT 절과 HAVING 절을 구성하는 요소로 사용
```SQL
SELECT column, group_funtion
FROM table
[WHERE condition]
[GROUP BY group_by_expression]
[HAVING group_condition]
[ORDER BY column]
```

-  그룹 함수의 종류
	- AVG() ; 평균 구함
	- COUNT() ; 결과 행의 수 구함
	- MAX()
	- MIN()
	- SUM()
- 그룹 함수는 NULL 값 무시함
```sql
SELECT AVG(SAL), COUNT(SAL), SUM(SAL)
FROM EMP;

SELECT MAX(SAL), MIN(SAL)
FROM EMP;
```
- GROUP BY
	- 그룹을 형성하는 기준이 되는 칼럼 지정
```SQL
SELECT JOB, AVG(SAL)
FROM EMP
GROUP BY JOB;
```
- HAVING
	- 형성된 그룹의 조건 설정
```SQL
SELECT JOB, SUM(SAL)
FROM EMP
GROUP BY JOB
HAVING SUM(SAL) > 5000;
```
- UNION
	- 여러 개의 테이블 데이터를 묶어 하나의 결과로 출력
	- 각각의 테이블에 대한 SELECT 결과를 통해서 서로 결합된 내용 출력
```SQL
SELECT ENAME FROM EMP WHERE ENAME LIKE 'A%'
UNION
SELECT ENAME FROM EMP WHERE ENAME LIKE 'B%';
```
- UNION ALL
	- 중복 데이터를 허용하지 않는 UNION과 달리 중복 허용
```SQL
SELECT ENAME FROM EMP WHERE ENAME LIKE 'A%'
UNION ALL
SELECT ENAME FROM EMP WHERE ENAME LIKE '%A%';
```

---
예제 
**EMP TABLE에서 모든 사원의 이름, 직책, 상관의 이름을 출력하시오**
**(단, NULL값 허용 안함)**

```SQL
SELECT E.ENAME AS EMP_NAME, E.JOB AS EMP_JOB, M.ENAME AS MGR_NAME
FROM EMP E, EMP M
WHERE E.MGR = M.EMPNO;
```

 또는 
 ```SQL
 SELECT E.ENAME AS EMP_NAME, E.JOB AS EMP_JOB, M.ENAME AS MGR_NAME
 FROM EMP E
 JOIN EMP M ON E.MGR = M.EMPNO;
 ```

2. **위 예제에서 각 사원들의 담당부서 DNAME도 함께 출력하시오**
```SQL
SELECT E.ENAME AS EMP_NAME, E.JOB AS EMP_JOB, M.ENAME AS MGR_NAME, D.DNAME AS DEPT_NAME
FROM EMP E, EMP M, DEPT D
WHERE E.MGR = M.EMPNO AND E.DEPTNO = D.DEPTNO;
```
또는
```SQL
SELECT E.ENAME AS EMP_NAME, E.JOB AS EMP_JOB, M.ENAME AS MGR_NAME, D.DNAME AS DEPT_NAME
FROM EMP E,
```

2. **EMP TABLE에서 모든 사원의 이름, 직책, 상관의 이름을 출력하시오. (단, 상관이 없는 최고 직급도 NULL로서 출력할 것)**
```sql
SELECT E.ENAME AS EMP_NAME, E.JOB AS EMP_JOB, M.ENAME AS MGR_NAME
FROM EMP E
LEFT JOIN EMP M
ON E.MGR = M.EMPNO;
```

3. **위 예제에서 각 사원들의 담당부서도 함께 출력하시오**
```SQL
SELECT E.ENAME AS EMP_NAME, E.JOB AS EMP_JOB, M.ENAME AS MGR_NAME, D.DNAME AS DEPT_NAME
FROM EMP E
LEFT JOIN EMP M
ON E.MGR = M.EMPNO
JOIN DEPT D
ON E.DEPTNO = D.DEPTNO;
```
3. **위 예제에서 직급을 기준으로 내림차순 정렬하고 같은 직급의 경우 부서명을 기준으로 오름차순 정렬하시오**
```SQL
SELECT E.ENAME AS EMP_NAME, E.JOB AS EMP_JOB, M.ENAME AS MGR_NAME, D.DNAME AS DEPT_NAME
FROM EMP E
LEFT JOIN EMP M
ON E.MGR = M.EMPNO
JOIN DEPT D
ON E.DEPTNO = D.DEPTNO
ORDER BY E.JOB DESC, D.DNAME ASC;
```
3. **EMP TABLE에서 입사월이 같은 사원을 기준으로 그룹화 한 후, 그룹화된 각 월에 해당하는 사원이 몇 명 있는지를 월을 기준으로 오름차순 정렬하여 출력하시오 (월에 해당하는 포맷 : '%m')**
```SQL
SELECT DATE_FORMAT(HIREDATE,'%m') AS HIRE_MONTH, COUNT(*) AS EMP_COUNT
FROM EMP
GROUP BY DATE_FORMAT(HIREDATE, '%m')
ORDER BY HIRE_MONTH ASC;
```

4. **위의 예제에서 각 월에 해당하는 사원들의 평균 월급을 소수 첫째자리에서 반올림하여 출력하시오**
```SQL
SELECT DATE_FORMAT(HIREDATE, '%m') AS HIRE_MONTH, ROUND(AVG(SAL),0) AS AVG_SAL
FROM EMP
GROUP BY DATE_FORMAT(HIREDATE,'%m')
ORDER BY HIRE_MONTH ASC;
```



---

1. EMP 테이블에서 DEPTNO가 20 또는 30인 사원들을 대상으로 JOB을 기준으로 그룹화한 후, 평균 급여가 1500 이상인 그룹의 JOB, 사원 수, 평균 급여를 출력하 라. (단, 평균 급여는 소수점 이하를 반올림하여 출력한다.)
```SQL
SELECT E.JOB AS EMP_JOB, COUNT(*) AS EMP_COUNT, ROUND(AVG(E.SAL),0) AS AVG_SAL
FROM EMP E
WHERE E.DEPTNO=20 OR E.DEPTNO=30
GROUP BY E.JOB
HAVING AVG(E.SAL) >= 1500;
```
1. 조인을 이용하여 급여(SAL)가 2000 이상인 사원의 사원 번호(EMPNO), 이름 (ENAME), 급여(SAL), 부서명(DNAME)을 출력하라.

```SQL
SELECT E.EMPNO AS EMP_NO, E.ENAME AS EMP_NAME, E.SAL AS EMP_SAL, D.DNAME AS DEPT_NAME
FROM EMP E
JOIN DEPT D
ON E.DEPTNO = D.DEPTNO
WHERE E.SAL >= 2000;
```

1. 조인과 서브쿼리를 이용하여 회사 전체 평균 급여보다 적게 받는 사원의 상관 에 대한 사원 번호(EMPNO), 상관의 이름(ENAME), 상관의 직무(JOB), 부서명 (DNAME)을 출력하라. (단, 상관이 없는 최고 직급은 출력하지 않으며, 동일한 상관이 여러 번 조회되는 경우 중복을 제거한다.)
```SQL
SELECT DISTINCT M.EMPNO AS MGR_NO, M.ENAME AS MGR_NAME, M.JOB AS MGR_JOB, D.DNAME AS DEPT_NAME
FROM EMP E
JOIN EMP M ON E.MGR = M.EMPNO
JOIN DEPT D ON M.DEPTNO = D.DEPTNO
WHERE E.SAL < (SELECT AVG(SAL) FROM EMP);
```

1. 2번에서 출력한 사원의 사원 번호, 이름, 부서명과 3번에서 출력한 상관의 사원 번호, 이름, 부서명을 하나의 결과 테이블로 결합하여 출력하라. (단, 결합된 데이터에 중복이 있을 경우 중복을 허용하지 않는다.) 
```SQL
SELECT E.EMPNO AS EMP_NO, E.ENAME AS EMP_NAME, D.DNAME AS DEPT_NAME
FROM EMP E
JOIN DEPT D
ON E.DEPTNO = D.DEPTNO
WHERE E.SAL >= 2000
UNION
SELECT DISTINCT M.EMPNO AS MGR_NO, M.ENAME AS MGR_NAME, D.DNAME AS DEPT_NAME
FROM EMP E
JOIN EMP M ON E.MGR = M.EMPNO
JOIN DEPT D ON M.DEPTNO = D.DEPTNO
WHERE E.SAL < (SELECT AVG(SAL) FROM EMP);

```