1.
BENNY 학생의 전공을 Computer Engineering으로 바꾸는sql문을 작성하시
오.
UPDATE STUDENTS
SET MAJOR = 'Computer Engineering'
WHERE USER_NAME = 'Benny';

2.
이름에 a가 포함되는 학생의 정보(데이터)를 삭제하는 sql문을 작성하시오.

DELETE FROM STUDENTS
WHERE USER_NAME  LIKE '%a%';

3.
Students 테이블의 구조와 데이터를 복사한 upStudents테이블을 생성하시오
CREATE TABLE upStudents SELECT * FROM STUDENTS;
CREATE TABLE upStudents LIKE STUDENTS:
INSERT INTO upStudents SELECT * FROM Students;