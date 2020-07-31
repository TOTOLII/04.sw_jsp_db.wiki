* 글 목록 페이지 만들기       
  1. list.do 요청     
  2. FrontController (*.do로 맵핑이 되어 있어 확장자 명이 do일 경우 모두 받는다)      
  3. BListCommand       
  4. BDao    
  5. DTO를 이용해 BListCommand로 응답값을 전달      
  6. BListCommand에서 BfrontController로 응답값 전달     
  7. BForntController에서 list.jsp로 응답값 전달      
  8. 전달 받은 데이터를 화면에 구현
        
* 글 내용 보기 페이지 만들기     
  1. content_view.do (글 내용 보기 요청)     
  2. BFrontController    
  3. BContentCommand (DAO에 글 내용 보기 지시)       
  4. BDao     
  5. BDto
  6. BContentCommand      
  7. BFrontController     
  8. content_view.jsp (글 내용 보기 화면)    
      
* 글 내용 수정 페이지 만들기    
  1. content_view.jsp (글 내용 보기 화면)      
  2. BFrontController (글쓰기 로직 분기)       
  3. BModifyCommand (DAO에 글 수정 지시)     
  4. BDao (DB작업)       
  5. BDto
  6. BModifyCommand       
  7. BFrontControoller       
  8. List.jsp (화면 출력)    

* 글 삭제 페이지 만들기     
  1. content_view.jps (글 내용 보기 화면)       
  2. bFrontControler (글 삭제 로직 분기)     
  3. BDeleteCommand (DAO에 글 삭제 지시)      
  4. BDao (DB작업)        
  5. BDto      
  6. BDeleteCommand
  7. BFrontController     
  8. list.jsp  
