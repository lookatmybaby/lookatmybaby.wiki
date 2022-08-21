## 프론트엔드와 백엔드 세팅 어떻게 하나로 합칠 수 있을까요? - CORS 관련 오류

localhost:3000을 쓰는 react와 localhost:8080을 쓰는 Spring Boot를 연동해주어야한다.

**CORS (Cross Origin Resource Sharing)**
서버와 클라이언트가 동일한 IP주소에서 동작하고 있다면, resource를 제약 없이 서로 공유할 수 있지만, 만약 다른 도메인에 있다면 원칙적으로 어떤 데이터도 주고받을 수 없도록 하는 매커니즘이다.

**setupProxcy.js**
TypeScript CRA를 이용한 프로젝트에서 http-proxy-middleware를 사용하여 proxy를 설정할 때는 setupProxy.ts가 아닌 setupProxy.js로 작성해야한다. Node의 JavaScript만 지원하기 때문에 src/setupProxy.js로 작성해야 하는데, 이렇게 작성해도 내부에서는 이상 없이 동작한다.

참고자료

[create-react-app.dev](https://create-react-app.dev/docs/proxying-api-requests-in-development/)
[[https://velog.io/@u-nij/Spring-Boot-React.js-개발환경-세팅](https://velog.io/@u-nij/Spring-Boot-React.js-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85)](https://velog.io/@u-nij/Spring-Boot-React.js-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85)
[https://freestrokes.tistory.com/164](https://freestrokes.tistory.com/164)