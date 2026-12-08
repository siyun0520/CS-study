1. DEPT0 테이블에 DYEAR 컬럼을 추가한다. (데이터 형식은 VARCHAR(10)으로 한다.)

ALTER TABLE DEPT0
ADD DYEAR VARCHAR(10);

2. DYEAR 컬럼에 DYEAR의 범위가 1960이상 이고 2020이하인 CHECK 제약 조건을 설정한다. (제약 조건의 이름은 dept0_ck_dyear 로 한다.) 

ALTER TABLE DEPT0
ADD CONSTRAINT dept0_ck_dyear
CHECK (CAST (DYEAR AS UNSIGNED)
BETWEEN 1960 AND 2020);

A

3. DEPT0 테이블의 UNIQUE 제약 조건을 삭제한다. (삭제 후 DEPT0 테이블의 전체 제약조건을 확인한다.)

ALTER TABLE DEPT0
DROP INDEX DNAME;