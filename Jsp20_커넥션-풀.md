* DAO, DTO     
  DAO : Date Access Object : 데이터 베이스에 접속해서 데이터 추가, 삭제, 수정 등의 작업을 하는 클래스      
  DTO : Data Transfer Object : 데이터를 한곳에 모아 관리하기 위한 것. DAO를 한곳에 모아서 관리한다고 생각하면 됨.    
         
  **웹 브라우저 > request > servlet, JSP > DAO > Data Base**     
  **Data Base > response > DTO > Sevelet, JSP > 웹 브라우저**       
      
* PreparedStatement     
  Statement객체는 중복코드가 많아지는 단점이 있는데 이러한 단점을 보안하기 위해 나온 객체이다.      
         
* 커넥션 풀(DBCP)      
  클라이언트에서 다수의 요청이 발생 할 경우 데이터베이스에 부하가 발생한다.    
  이러한 문제를 해결 하기 위해 커넥션 풀(DataBase Connection Pool) 기법을 이용한다.     
  DBCP는 자바 소스에 있는 것이 아니라 서버 안에 있기 때문에 tomcat의 context.xml파일에 아래 내용을 추가한다.     
  ``` <Resource        
  auth = "Container"     
  driverClassName = "oracle.jdbc.driver.OracleDriver"     
  url = "jdbc:oracle:thin:@localhost:1521:xe"      
  username = "scott"     
  password = "tigger"     
  name = "jdbc/Oracle11g"      
  type = "javax.sql.DataSource"     
  maxActive = "50" //커넥션을 위한 예비 파일을 몇개 만들 것인지에 대한 설정           
  maxWait = "1000" //예비 파일을 다 사용한 뒤 다음 예비 파일이 만들어 지는 시간 1/1000초 단위임      
  /> </Context>
  ```           
