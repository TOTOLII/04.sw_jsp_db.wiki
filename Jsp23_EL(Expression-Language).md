* EL(Expression Language)      
  표현식 또는 액션 태그를 대신해서 값을 표현하는 언어     
  표현식 : <%= value%>, 액션태그 : <jsp : usebean ~> 이다.      
  이를 쉽게 바꾸어 EL로 표현하면 ${ value } 로 표현할 수 있다.     
        
* EL 연산자     
  산술 : +, -, *, /, %     
  관계형 : ==, !=, <, >, <=, >=   
  조건 : a? b:c //a값이 true이면 b의 값을 취하고 false이면 c의 값을 취하라
  논리 : &&, ||  //and, or 연산자    
     
* 액션 태그로 사용 될때      
  <jsp:getProperty name="member" property="name"/>을 아래와 같이 바꿀수 있다.     
  ${member.name}     
    
* 내장 객체    
  pageScope : page객체를 참조하는 객체     
  requestscope : request 객체를 참조하는 객체    
  sessiomScope : session 객체를 참조하는 객체     
  applicationScope : application 객체를 참조하는 객체    
       
  param : 요청 파라미터를 참조하는 객체       
  request.getParameter("id") 로 받던 것을 ${ param.id}로 쓸 수 있음.          
        
  paramValues : 요청 파라미터(배열)을 참조하는 객체     
  initParam : 초기화 파라미터를 참조하는 객체      
  String id = getServletContext().getInitParameter("id"); 로 받았던 값을 $ {initParam.id} 로 받을 수 있음          
 
  cookie : cookie 객체를 참조하는 객체     
