* JSTL(JSP standard Tag Library)     
  JSP의 경우 HTML 태그와 같이 사용되어 전체적인 코드의 가독성이 떨어지는데     
  이러한 단점을 보완하기 위해 만들어진 태그 라이브러리가 JSTL이다.     
  JSTL의 경우 사용하고 있는 TOMCAT 컨테이너에 포함되어 있지 않으므로 별도의 설치가 필요하다.    
      
* JSTL 라이브러리     
  1. Core : 출력, 제어문, 반복문 같은 기능이 포함되어 있다.       
            <%@ taglib uri=http://java.sun.com/jsp/jstl/core prefix="c" %>로 사용    
            // taglib ~ core까지는 절대 변하지 않는 주소임.       
            // prefix는 여기서 부터는 core라이브러리를 쓴다는 선언임.      
            // 사용자가 바꿀수 있음. 보통 사용할 라이브러리의 앞글자를 사용.              
    * Core 속성         
      출력태그 = <c:out value="출력 값" default="기본값" escapeXml="true or false">        
      변수설정 = <c:set var="변수명" value="설정값" target="객체" property="값" scope="범위">      
      변수제거 = <c:remove var="변수명" scope="범위">        
      예외처리 = <c:catch var="변수명">      
      제어문(if) = <c:if test="조건" var="조건 처리 변수명" scope="범위">      
      제어문(swich) = <c:choose>        
                     <c:when test="조건"> 처리내용 </c:when>      
                     <c:otherwise> 처리내용 </c:otherwise>     
                     </c:choose>      
      반복문(for) : <c:forEach items="객체명" begin="시작 인덱스" end="끝 인덱스" step="증감식" var="변수명" varStatus="상태변수">      
      페이지 이동 : <c:redirct url="url주소">      
      파라미터 전달 : <c:praram name="파라미터명" value="값">       
              
  2. XML Processing     
  3. I18N formatting     
  4. SQL     
  5. Functions     