* RequestDispathcher        
  서블릿 또는 JSP에서 요청을 받은 후 다른 콤포넌트로 요청을 위임하는 것.       
  요청 받은 요청객체를 위임하는 컴포넌트에 동일하게 전달 할 수 있다.      
  RequestDispatcher "변수명" = request.RequestDispatcher("변수명에 해당되는 데이터를 줄 주소(객체)");       
  "변수명".forward(request, rsponse);       
      
* HttpServletRespones      
  RequestDispathcher와 동일하게 요청을 위임하는 클래스이지만,       
  요청 받은 요청 객체를 위임받은 컴포넌트에 전달하는 것이 아닌 새로운 요청 객체를 생성하는 것.      
  클라이언트(웹 브라우져) > 요청(request) > 요청 받은 컴포넌트 > 응답(response)        
  > 클라이언트(웹 브라우져) > 요청(request) > 위임받은 컴포넌트