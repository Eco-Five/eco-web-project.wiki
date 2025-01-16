## **1. 리액트에서 세션관리**
<br/>


> **Javascript** <br/>
JavaScript에서 세션을 관리할 때는 보통 서버에서 보내주는 세션 ID(예: 쿠키)를 사용하여 요청을 보내고, 서버에서 이를 기반으로 인증을 처리합니다. 이 과정에서, userId와 같은 정보를 직접적으로 변수로 가져오거나 sessionStorage, localStorage, cookies와 같은 클라이언트 측 저장소에 저장할 수 있습니다.

> **React** <br/>
리액트에서도 세션 관리와 기본적으로 같은 방식으로 작동하지만, 리액트는 백엔드와의 통신에 주로 axios를 사용하고 이때 axios는 세션 쿠키를 자동으로 처리합니다. 즉, 리액트에서 userId를 별도로 저장하거나 변수로 다룰 필요 없이, 브라우저의 세션 쿠키를 통해 인증 정보를 서버에 전달합니다.

axios에서 withCredentials 설정
기본적으로 axios의 withCredentials 옵션은 **false**입니다. 서버가 보내주는 쿠키를 클라이언트에서 자동으로 포함시키기 위해 withCredentials: true를 설정해야 합니다.



