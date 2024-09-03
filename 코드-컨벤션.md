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


