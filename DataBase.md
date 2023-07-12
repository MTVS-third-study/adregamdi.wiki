![image](https://github.com/MTVS-third-study/adregamdi/assets/115992753/4118b647-11a1-4c5b-b967-178ad2506501)


```
-- 계정 생성 후 데이터베이스 활용

-- 1) 새로운 mtvs 계정 만들기
CREATE USER 'adregamdi'@'%' IDENTIFIED BY  'adregamdi'; -- 'localhost' 대신 '%'를 쓰면 외부 ip로 접속 가능하다.

-- 현재 존재하는 데이터베이스 확인
SHOW databases;

-- mysql 데이터베이스로 계정 정보 확인하기
USE mysql;    -- 기본 적으로 제공되는 mysql database

SELECT * FROM user;    -- mysql database에서 user를 확인해 계정이 추가된 것을 확인한다.

-- 2) 데이터베이스 생성 후 계정에 권한 부여
-- 데이터베이스(스키마) 생성
CREATE DATABASE adregamdi;
-- CREATE SCHEMA menudb;

-- 왼쪽 Navigator를 새로고침해서 menudb database(schema)가 추가된 것을 확인한다.
-- MySQL은 개념적으로 database와 schema를 구분하지 않는다.
-- (CREATE DATABASE와 CREATE SCHEMA가 같은 개념이다.)

GRANT ALL PRIVILEGES ON adregamdi.* TO 'adregamdi'@'%';    -- menu에 대한 모든 권한 부여

SHOW GRANTS FOR 'adregamdi'@'%';

-- 3) 새로운 접속기 생성 후 접속하고 데이터베이스 활용하기
-- 좌측 상단의 home 버튼을 눌러 mtvs 계정 접속기를 만들어 접속하고 database(schema)를 사용한다.
-- 접속기의 Connection Name은 'MTVS'로 지정
-- Parameters의 Username은 'mtvs'로 지정(계정명)
-- Default Schema(기본 데이터베이스(스키마) 설정)는 'menudb'로 지정
USE adregamdi;


------------------------------------------------------------------------------------



-- 테이블 삭제
DROP TABLE IF EXISTS USER_TBL CASCADE;
DROP TABLE IF EXISTS PLACE_TBL CASCADE;
DROP TABLE IF EXISTS SCHEDULE_TBL CASCADE;
DROP TABLE IF EXISTS REVIEW_TBL CASCADE;
DROP TABLE IF EXISTS BLACKLIST_TBL CASCADE;
DROP TABLE IF EXISTS REPORT_TBL CASCADE;

-- user 테이블 생성
CREATE TABLE IF NOT EXISTS USER_TBL
(
    user_no INT AUTO_INCREMENT COMMENT '유저번호',
    id VARCHAR(50) COMMENT '카카오유저아이디',
    kakao_nickname VARCHAR(50) COMMENT '카카오닉네임',
    service_nickname VARCHAR(50) COMMENT '서비스닉네임',
    email VARCHAR(50) COMMENT '이메일',
    age VARCHAR(50) COMMENT '연령대',
    gender VARCHAR(50) COMMENT '성별',
    report_count INT COMMENT '피신고횟수',
    review_count INT COMMENT '리뷰작성개수',
    grade INT COMMENT '유저등급',
    blacklist_status BOOLEAN COMMENT '블랙리스트상태',
    CONSTRAINT pk_user_no PRIMARY KEY (user_no)
) ENGINE=INNODB COMMENT '유저';

-- 테이블 생성
-- category 테이블 생성
CREATE TABLE IF NOT EXISTS SCHEDULE_TBL
(
    schedule_no    INT AUTO_INCREMENT COMMENT '일정관리번호',
		user_no INT NOT NULL COMMENT '회원번호',
    schedule_name INT COMMENT '일정이름',
    CONSTRAINT pk_schedule_no PRIMARY KEY (schedule_no),
    CONSTRAINT fk_user_no FOREIGN KEY (user_no) REFERENCES USER_TBL (user_no)
) ENGINE=INNODB COMMENT '일정';

-- 신고 테이블 생성
CREATE TABLE IF NOT EXISTS REPORT_TBL
(
    report_no INT AUTO_INCREMENT COMMENT '신고번호',
    reporter_no INT COMMENT '신고자번호',
    respondent_no INT COMMENT '피신고자번호',
    report_category_code int COMMENT '신고카테고리코드',
    report_contents VARCHAR(500) COMMENT '신고내용',
    reported_date DATE COMMENT '신고날짜',
    CONSTRAINT pk_report_no PRIMARY KEY (report_no),
    CONSTRAINT fk_reporter_no FOREIGN KEY (reporter_no) REFERENCES USER_TBL (user_no),
    CONSTRAINT fk_respondent_no FOREIGN KEY (respondent_no) REFERENCES USER_TBL (user_no)
) ENGINE=INNODB COMMENT '신고';
  
-- 리뷰 테이블 생성
CREATE TABLE IF NOT EXISTS REVIEW_TBL
(
		review_no INT AUTO_INCREMENT COMMENT '리뷰번호',
		like_num INT COMMENT '좋아요갯수',
    star_point INT COMMENT '별점',
    review_image VARCHAR(300) COMMENT '리뷰이미지',
		review_contents VARCHAR(600) COMMENT '리뷰 내용',
    report_status BOOLEAN default 'T' COMMENT '신고 여부',
		user_no INT COMMENT '유저 번호',
    place_no INT COMMENT '장소 번호',
		reg_date DATE COMMENT '등록 일시',
		CONSTRAINT fk_user_no FOREIGN KEY (user_no) REFERENCES USER_TBL (user_no),
		CONSTRAINT fk_place_no FOREIGN KEY (place_no) REFERENCES PLACE_TBL (place_no)
)
```