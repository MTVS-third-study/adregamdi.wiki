## 패키지 구조
<div align="center">
 <img width="173" alt="image" src="https://github.com/MTVS-third-study/adregamdi/assets/115992753/298f2cf4-b521-404c-b67b-c58f54fe2378">
</div>


## com.ohgiraffers.adregamdi.User

### command

- getKakaoAccessToken : 인가 코드로 액세스 토큰 받아오기
- getKakaoUserInfo : 카카오에서 유저 정보(아이디, 닉네임, 이메일, 연령대, 성별) 가져오기
- login : 우리 DB에 유저 정보 저장 + 세션에 등록
- logout : 세션에서 유저 정보 삭제 + 카카오 로그아웃

### query

- findUserOne : 특정 유저 정보 조회

<br>

## com.ohgiraffers.adregamdi.schedule


**Command**

- insertSchedule : 일정 이름, 일정관리번호 등 전체 일정에 대한 고유 데이터 주입
- insertSchedulePlaces : 장소들 (일차, 몇 번째 일정) 주입
- updateSchedule : 일정 이름, 출발, 도착 일 수정
- updateScheulePlaces : 일정 내 장소들 수정
- deleteSchedule : 전체 일정 삭제
- deleteSchedulePlaces : 일정 내 장소 삭제

**Query**

- findScheduleByScheduleNO : 일정 번호로 일정 조회
- findScheduleByDay : 일차 수로 스케줄 조회 ( where dayNO == 1)
- findScheduleByPlace : 장소 별로 스케줄 조회
- 거리 좌표

<br>

## com.ohgiraffers.adregamdi.place


### **데이터**

**Command**

- insertPlaces : 장소 추가하기
- updatePlaces : 장소 수정
- deletePlaces : 장소 삭제

### query

- findPlaceDetailByPlaceSequence : 선택된 맵의 세부 정보창으로 넘겨주는 기능
- findPlaceReviewList : 세부 정보창에서 리뷰 조회 기능
- findPlaceList : 전체 장소 리스트 조회
- findPlaceListByCategory : 카테고리로 장소 리스트 조회
- findPlaceListBySearch : 검색으로 장소 리스트 조회
- findPlaceListBySearchAndCategory : 검색과 카테고리로 장소 리스트 조회
- findPlaceListByBounds : 넘겨 받은 좌표에서의 경계 내 장소 리스트 조회


<br>

## com.ohgiraffers.adregamdi.blacklist


Command

- UpdateChangeDecalartion (T/F) 회원 블랙리스트 체크 체인지
- UpdateReviewDeclarationAccess(T/F) 신고된 리뷰 동의하는지
- UpdateChangeUserGrade 유저 등급변경
- DeleteUser 회원강퇴

Query

- FindAllMember 회원 전체조회
- FindUserGradeBlack 회원등급블랙리스트인 회원 조회
- FindReviewDeclaration 신고된 전체리뷰 조회
- FindReviewCategoryDeclaration 신고된 카테고리 조회
- FindVisitor 방문자통계

<br>

## com.ohgiraffers.adregamdi.review


### command

- insertReview : 리뷰 추가 기능
- updateReview : 리뷰 수정 기능
- deleteReview : 리뷰 삭제 기능
- insertLikeNum : 좋아요 추가 기능
- deleteLikeNum : 좋아요 삭제 기능
- insertStarPoint : 별점 추가 기능
- insertStarPointAverage : 별점 평균 내는 기능
- insertImageIntoReview : 이미지 추가 기능

### query

- findAllReviewByPlaceNO: 한 장소의 모든 리뷰 조회

<br>

## com.ohgiraffers.adregamdi.report


### command

- insertReportCategory : 리뷰 신고 카테고리 등록 기능
- insertReport : 신고내용 등록 기능
- insertReporteAndRespondent : 신고자, 피신고자 등록 기능
- insertReportedDate : 신고일시 저장 기능

### query

- findReporterByName : 신고자 조회 기능
- findRespondentByName : 피신고자 조회 기능
- findReportByCategory : 카테고리로 신고 내용 조회하는 기능
- findReportedDate : 신고일시 조회 기능