* mvc 패턴     
  MVC란 Model, View, Controller를 뜻하는 용어로 개발 형태의 일종이다.    
  M(Model) : 데이터 베이스와 관계를 담당한다. 필요한 자료를 데이터베이스로 부터 추출하거나, 수정하여 Controller로 전달. servlet(java) 파일로 많이 만든다.           
  V(View) : 사용자한테 보여지는 UI화면, 주로 .jsp파일로 작성, Controller에서 어떤 View 컴포넌트를 보여줄지 결정한다. jsp파일로 많이 만든다.     
  C(Controller) : 클라이언트의 요청을 받고, , 적절한 Model에 지시를 내리며, Model에서 전달된 데이터를 적절한 View에 전달한다.      
       
* Model1 기법     
  MVC에서 View와 Controller가 같이 있는 형태     
  클라이언트 > jsp > DAO > DataBase       
  DataBase > DAO > Jsp > 클라이언트 로 이루어져 있다.     
  **JSP가 View + Controller 역활, DAO가 Model 역활을 한다.**      
  빨리 개발을 해야 할 때 사용.      
      
* Model2 기법      
  Model, View, Controller가 모두 모듈화(부품화) 되어 있는 형태       
  클라이언트 > servlet > command > DAO > DataBase        
  DataBase > DAO > Command > Servlet > controller > JSP > 클라이언트(웹 브라우저)       
  **Command, DAO가 Model, Servlet이 Controller, JSP가 View이다.**     
       
* 전체적인 컴포넌트 설계     
  클라이언트 > 요청(request) > FrontController(로직 실행 지시) > Command n > DOA > DB     
  DB > DOA > Command > FrontController > 응답(response) > UI화면       
      
* DataBase 생성      
  id, Name, Title, Content, Date, Hit, Group, Step, Indent 객체를 가진 데이터 베이스 생성    
  각각 아이디, 이름, 제목, 내용, 등록일, 조회수, 답글구현을 위한 객체 1, 2, 3이다.     
       
* 시퀀스 생성
  시퀀스는 유일한 값을 생성해 주는 오라클 객체로,      
  기본키와 같이 순차적으로 증가하는 컬럼을 자동으로 생성한다.     
  보통 primary key와 같이 사용한다.      
  시퀀스는 테이블과 독립적으로 저장되고 생성된다.      
    