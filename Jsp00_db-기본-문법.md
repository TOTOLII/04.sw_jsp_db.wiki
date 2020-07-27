  **이클립스 서버 web modules 에서 path 설정은 "/"로 할 것.**      
  **파일 위치 앞에 "/"를 붙히면 절대 경로임 안붙힐 경우 하위 폴더에서 찾음.**

* 테이블 및 컬럼 생성      
  create table "테이블 명" "컬럼명" "컬럼 데이터 형식"       
  컬럼이 여러개 이면 테이블 명 다음에 "("를 삽입하여 작성 분류는 ","로 함.      
      
* 컬럼 추가 및 수정        
  alter table "테이블 명" add "컬럼 명" : 새로운 컬럼 추가     
  alter table "테이블 명" modify "컬럼 명" "데이터 형식" : 해당되는 컬럼의 데이터 형식을 변경      
  alter table "테이블 명" drop column "컬럼 명" : 해당되는 컬럼 삭제      
  alter table "테이블 명" rename column "컬럼 명" to "바꿀 컬럼명" : 해당되는 컬럼의 이름 변경      
      
* 테이블 삭제       
  drop table "테이블 명" : 테이블 삭제     
       
* 데이터 입력     
  insert into 
  