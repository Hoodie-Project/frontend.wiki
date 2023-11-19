# 개발 환경 세팅 근거
### Next.js를 사용한 이유
> 결론적으로 초기 렌더링 속도를 줄이기 위해 결정했습니다.

서버에 저장된 이벤트 정보가 많을 것 같은데 데이터를 불러오는데 CSR을 사용시 첫 렌더링에 시간이 오래 걸릴 것이라는 생각이 들었습니다.
그래서 서버사이드렌더링을 지원해주는 Next.js를 선택하게 되었습니다.

뿐만 아니라 굳이 다른 라이브러리들이나 웹팩 설정을 하지 않아도 next자체에서 지원해주는 이미지, 폰트 최적화가 있다는 장점 또한 좋게 느껴졌습니다.
캘린더가 이미지와 폰트가 뭐가 중요하냐 생각들 수도 있지만, 추후 추가될 기능들을 고려하면 테마 설정을 위해 사용자 정의 글로벌 폰트 설정, 사진 일기 등등 기능이 추가될 것이며
이로 인해 최적화를 고려했어야 했습니다.

### TypeScript를 사용한 이유
> 컴파일 단계에서 오류를 찾기위해 결정했습니다.

타입으로 인해 예상 가능한 오류를 컴파일 단계에서 찾기 위해 결정했습니다.
JavaScript로 코드를 작성할 때, 함수 매개변수로 들어오는 값이 무엇인지 알기 위해 여러 파일을 살펴봤어야 했습니다. 하지만 TypeScript는 변수의 이름 뿐 아니라 데이터의 자료형까지 알 수 있게 되어 코드 작성에서 높은 생산성을 부여해줍니다. 

타입지정을 다 해주어 되려 개발 공수가 더 드는 거 아니냐는 질문이 생길 수도 있지만, 
추후 확장될 기능들을 생각하면 초반에 타입을 지정해서 예기치 못한 에러를 잡아 좀 더 견고한 프로젝트를 만드는 것이 이득이거니와, 자잘한 타입같은 경우는 타입 추론을 최대한 활용하면 된다 생각이 들었습니다.

또한 처음 선택한 Next.js가 타입스크립트로 작성된 프레임워크라는 점에서 고품질의 타입 정의가 가능했습니다. 

### styled-components를 사용한 이유
> 개발자의 편의, 경험(DX)의 장점을 포기하기 힘들었습니다

스타일을 제한된 영역에서 관리할 수 있기에 오직 해당 컴포넌트에만 적용시킬 수 있다는 점(scope를 지역적으로 제한해줌), 컴포넌트 코드와 스타일 코드를 한 곳에 모아 볼 수 있다는 점, 자바스크립트 변수를 스타일에 적용할 수 있어서 상태를 공유할 수 있다는 점 에서 CSS-in-Js를 선택했습니다.
그 중 직전 회사에서 사용했어서 손에 익은 styled-components를 고르게 되었습니다.

보통 CSS-in-Js는 알다시피 자바스크립트 해석 과정을 통해 생성되기에 CSS보다 성능 역시 떨어지고 원형의 모습이 잠깐 노출되는 단점이 있는데, 이런 점은 인터렉티브한 웹 페이지 구성시에 단점이 부각된다 생각합니다.

번들의 크기가 성능에 영향을 주는 것 같지만 우리의 웹페이지가 인터렉티브한 웹 페이지로 구성되어있지 않기에 다행이다라며 고르게 되었습니다.

### 상태관리 라이브러리 중 왜 zustand?
> 제가 경험해 본 라이브러리 중 제일 가벼웠습니다.

한 줄이면 설명 끝. 보일러 플레이트도 제일 적었고, redux를 배웠다면 쉽게 이해가 가능한 Flux모델에서 착안되었으며, _app에 따로 초기 설정 Provider로 감쌀 필요가 없기 때문에 선택했습니다.

다만, zustand와 typescript를 같이 사용할 때 persist 타입으로 인한 에러가 있어서 그 부분은 따로 d.ts파일에 커스텀 타입을 부여해줌으로써 해결을 했습니다.

[TypeScript type conflict with persist middleware](https://github.com/pmndrs/zustand/issues/650)

하지만 위의 내용은 다소 오래된 내용 같습니다. 아래 공식문서에서 devtools, persist를 사용해 myMiddlewares로 상태를 감싸는 방법으로 추후 변경해야겠습니다.
https://docs.pmnd.rs/zustand/guides/typescript

# 로그인 전략
> 추후 정리해서 올릴 것..

# 이벤트 렌더링 전략
> Next.js를 선택한 이유.. 수많은 이벤트들의 렌더링을 최적화하기 위함
이벤트가 쌓이면 월별로 잘라서 불러온다 하더라도 분명 이벤트가 많으면 불러오는 리스트가 길어질 거고, 데이터들이 다 불러오기 전에는 렌더링이 안되는 문제가 있을테니 초기 렌더링 속도를 빠르게 하기 위해 Next.js를 선택했었습니다.

근데 이제 고민되는 부분이 이벤트 리스트들이 데이터 업데이트가 자주 발생하는 것인지에 따라 getStaticProps와 getServerSideProps 둘 중 무엇을 사용해야 할 지 고민이 되었습니다.  

### getStaticProps
페이지 내용이 외부 데이터에 의존하는 경우 많이 사용합니다. 렌더링 되기 전에 API 요청으로 원하는 데이터를 불러와야 하는 경우에 사용됩니다.

### getStaticPaths
페이지 경로가 외부 데이터에 의존하는 경우에 많이 사용합니다. 예를 들어 블로그 포스트들을 API 요청을 통해 불러오고 해당 블로그 포스팅 id로 path를 결정해야 하는 경우 사용합니다.

### getServerSideProps
HTML을 매 요청마다 생성합니다. request할 때마다 호출하기에 항상 최신 데이터를 사용자에게 제공합니다. 데이터가 자주 변경되는 경우에 적합합니다. 

저희 프로젝트는 초기 페이지 로드에 필요한 데이터량이 많다고 생각되었습니다. 많은 이벤트 데이터를 한 번에 로드해야 했고, 이벤트 추가, 삭제, 수정은 사용자 상호작용에 따라 변경되니 이 부분은 클라이언트 사이드에서 처리하면 된다고 생각했습니다.
그런데 사용자의 상호작용에 의해 이벤트가 변경되므로, 항상 최신 데이터를 제공해야 합니다. 그러면 getStaticProps가 아닌 getServerSideProps를 사용해 구현하는 전략이 효과적이라고 생각이 들었습니다.

### Next.js v13 이상은요..
> 출처: [https://mingeesuh.tistory.com/entry/Next-JS-13-적용해보기-데이터-불러오기-Data-Fetching-편](https://mingeesuh.tistory.com/entry/Next-JS-13-%EC%A0%81%EC%9A%A9%ED%95%B4%EB%B3%B4%EA%B8%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0-Data-Fetching-%ED%8E%B8)

기존의 getServerSideProps같은 복잡한 이름 대신 직관적으로 원하는 함수를 정의하고 해당 함수로 Post 데이터를 불러온 걸 확인할 수 있습니다.
```JavaScript
// app/posts/page.js

const fetchPosts = async () => {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts", {
    cache: "no-store",  // 매번 새로운 요청 시 새롭게 데이터 불러오도록
  });
  return response.json();
};

const Posts = async () => {
  const data = await fetchPosts();
  return data.map((item, index) => <div key={item.id}>{item?.title}</div>);
};

export default Posts;
```

위의 cache옵션만 변경해 주면 렌더링 방식을 바꿀 수 있다고 합니다.
`cache:"force-cache"`가 디폴트 값이고 생략이 가능한데, 생략한 상태면 SSG방식으로(getStaticProps) 불러올 수 있다고 합니다.

```JavaScript
// app/posts/page.js

const fetchPosts = async () => {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts"); // {cache: "force-cache"} 생략
  return response.json();
};

const Posts = async () => {
  const data = await fetchPosts();
  return data.map((item, index) => <div key={item.id}>{item?.title}</div>);
};

export default Posts;
```


추후 최적화 전략으로는 아래 두가지 전략을 생각해 볼 수 있겠습니다.
1. 캐싱 : 서버 사이드에서 데이터를 가져올 때 캐싱 전략을 적용합니다. 일정 시간 데이터를 캐시하여 서버 부하를 줄이고 응답 속도를 높입니다.
2. 분할 요청 : 첫 페이지 로딩에 필요한 필수적인 데이터만 먼저 로드하고, 나머지 데이터는 페이지가 완전히 로드된 후 비동기적으로 가져옵니다.

