# 코드 컨벤션 

<h2><strong>📍 기본 변수명 작성</strong></h2>
<ul>
<li>쉽고 간단한 단어를 사용하여 작명한다.</li>
<li>Control Structures 에 i, j, k, v 등의 네이밍을 사용하는 것은 복잡한 중첩 구조가 아닌 경우에는 허용된다.</li>
<li>컴포넌트일 경우에만 <code>.tsx</code> 확장자를 사용한다.</li>
<li>props는 구조 분해 할당으로 받아온다.</li>
<li>Boolean 값은 is, has, can의 prefix를 사용한다. <code>isNumber</code>, <code>canGetInform</code>, <code>hasUserName</code></li>
<li>null checking → optional chaining 연산자 (?.)를 사용한다.</li>
<li>Pull Request를 보내기 이전에는 console.log를 제거하는 것을 기본으로 한다.
남겨둬야 하는 console.log 주석 처리 후 PR, 왜 필요한지 comment 달기
<code>// data 체크</code></li>
</ul>
<h2><strong>📍 Naming</strong></h2>

구분 | 스타일 | 예시
-- | -- | --
변수 (Variable) | lowerCamelCase |  
함수 (Function) | camelCase |  
상수 (Constant) | SNAKE_CASE | FOO_BAR
타입 (type) | PascalCase | interface FooType { ... }
이벤트 핸들러 | handle--* Prefix 사용, Props로 넘길 경우 on--* Prefix |  
onEventHandler 공식 활용 |   |  
Props 타입명 | 컴포넌트 이름 + PropType | interface FooPropType { ... }


<h2><strong>📍 API Method (CRUD)</strong></h2>
<p>CRUD 기능의 함수를 구현할 때에는 아래와 같은 네이밍</p>
<pre><code class="language-jsx">

// Create 
const createData = () =&gt; {};  

// Read 
const fetchData = () =&gt; {};

// Update 
const updateData = () =&gt; {};

// Delete **(1개)**
const deleteData = () =&gt; {};

// Delete **(전체)** 
const removeData = () =&gt; {};
</code></pre>
<h1>컴포넌트 컨벤션</h1>
<h2><strong>📍 Component</strong></h2>
<h2>📍 컴포넌트의 선언</h2>
<ul>
<li>컴포넌트의 기본 골격을 구성하는 함수를 제외한 나머지 유틸 함수들은 화살표 함수를 사용한다. (UI 담당 / 기능 담당의 구분 측면)</li>
<li>컴포넌트는 default export를 사용한다.</li>
</ul>
<pre><code class="language-jsx">function MyComponent(){
	... 
}

export default MyComponent;
</code></pre>
<ul>
<li>export default async function 은 너무 길어지잖음</li>
</ul>
<h2>📍 컴포넌트 작성 방식</h2>
<h3>Props</h3>
<pre><code class="language-jsx">interface MyComponentPropType {
	id: string,
	name: string,
	password: string
} 
//예ㅖ시
function MyComponent({id, name, password} : MyComponentPropType){
	... 	
}
export default MyComponent;
</code></pre>
<ul>
<li>컴포넌트의 <code>Props</code>는 <code>interface</code>로 선언하고
<ul>
<li><code>컴포넌트 명 + PropType</code>로 명명한다.</li>
</ul>
</li>
<li>props는 컴포넌트 내부에서 구조 분해 할당을 통해 사용한다.
<ul>
<li>컴포넌트 선언부의 가독성을 해치지 않고, 일관성을 유지하기 위해 사용</li>
</ul>
</li>
</ul>
<h2>📍 Layout 명명</h2>
<ul>
<li>레이아웃 컴포넌트의 명명은 <code>*--Layout</code> 으로 한다.</li>
</ul>
<!-- notionvc: 13f55358-1b71-4c0e-9a19-45c0365428f7 -->

# 타입 컨벤션 

- 네이밍은 기본적으로 `PascalCase`를 사용한다.
- 네이밍은 `-*Type` 사용을 기본으로 한다.
- 객체의 타입은 `interface`로 선언하고, 이외의 타입이나 유틸리티 타입을 활용하는 경우 `type`으로 선언한다.
    - 예외) Union을 사용해야 할 경우에는 type을 써야 할 수밖에 없겠지

```tsx
export interface TodoItem {
  id: number;
  title: string;
  content: string;
  updateDate: YYYYMMDDHHMM;
  endDateTime: YYYYMMDDHHMM;
}

const TodoItem : TodoItemType = {

}

export type TodoItemWithoutIdType = Omit<TodoItem, 'id'>;
```

- Props Type 컨벤션은 `ComponentNamePropType` 로 한다
- 객체와 함수에는 타입을 필히 작성한다.
- `enum`을 사용할 때는 단독 `enum` 보다 `const enum` 으로 작성하여 런타임에 영향가지 않도록 한다.
- `any`보다는 `unknown` 사용, `unknown`은 반드시 타입 체크를 진행한다.
- `any`를 사용할 일이 있다면 왜 `any`로 해야 하는가 팀원들을 충분히 설득하고 사용하도록 한다. (`any` 안 쓰기 목표)
- `any`와 `as`의 유혹을 이겨낸다. (→ 시크릿키같은 경우 `as` 활용 인정)
- 제네릭은 필요할 때만 쓴다.

## 📍 types 디렉터리에 관해

- root 경로에 `/types` 폴더 생성, `index.ts`에서 export하는 방식 사용
- 지역적으로 쓰이는 type들을 간소화하기 위하여 해당 루트 옆 따로 작성하는 경우 허용
- 반복 사용되는 type은 `/types` 하위에 연관된 타입끼리 묶어서 관리한다.

```jsx
📁 src
	ㄴ📁 types
		ㄴ🗒️ todoItem.ts
		ㄴ🗒️ todoList.ts
		ㄴ🗒️ index.ts
```

- 각 타입마다 `export` 를 사용한다.

```tsx
export interface Rulu {
  foo: string;
  bar: number;
}

export type Youth = 'foo' | 'bar';

export type WizzardRabbit = 'baz' | 'qux';
```


# 브랜치 컨벤션

GitFlow 방식을 사용하며, main, develop, feature, hotfix 4가지의 브랜치를 사용한다. feature에서 각각의 기능을 개발 후, develop에 취합하여 하나의 릴리즈 버전이 완성되면 main 브랜치에서 배포를 진행한다.

# 커밋 컨벤션 
<ul>
<li>husky를 이용한 커밋 검사를 진행한다. ( 이슈 번호 붙였는지 Prefix 붙였는지 ~)</li>
</ul>
<h2>📍 Commit Prefix</h1>

커밋 헤더 | 설명
-- | --
Feat | 새로운 기능 추가
Fix | 버그 수정
Design | CSS 등 사용자 UI 디자인 변경
Refactor | 리팩토링
Style | 코드 포맷팅, 세미콜론 추가: 비즈니스 로직에 변경 없음
Docs | 문서 추가, 수정, 삭제
Test | 테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음
Chore | 기타 변경사항 (빌드 스크립트 수정 등)
Dir / Rename | 파일 혹은 폴더의 경로를 옮기는 작업을 한 경우 (추가했어욧) 파일 혹은 폴더명을 수정하는 작업을 한 경우
Remove | 파일을 삭제하는 작업만 수행한 경우 (remove dead code)
HotFix | 긴급 버그 수정
WIP | Work In Process. 중간 세이브 포인트


<h2>📍 rule</h2>
<ol>
<li><code>Prefix: 커밋 내용 #num</code></li>
<li>간략하고 핵심적인 부분만 작성한다.
내용이 길어질 경우 경우 제목 + 본문을 분리하여 작성한다.</li>
<li>커밋 메세지(제목)에 이슈 번호를 포함한다.</li>
</ol>
<pre><code>Fix: 로그인 버튼 클릭 시 발생하는 오류 수정 #23
- 이전에는 클릭 시 에러가 발생했으나, 이제 정상적으로 작동함
- onClick 이벤트 리스너 수정
Chore: husky설치, react-in-jsx-scope rule 변경 #3
Feat: Header 컴포넌트 기능 구현 #2 
</code></pre>
<p>내용이 길어질 경우 바디까지 이어서 작성하되, 항목별로 (줄 바꿈시) <code>-</code> 붙이기</p>
<!-- notionvc: fe485d3c-3542-4182-b16a-cbb94b3a4743 -->