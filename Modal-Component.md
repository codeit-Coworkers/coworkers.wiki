<h1 data-start="106" data-end="123">Modal Component</h1>
<p data-start="125" data-end="249">Portal 기반으로 렌더링되는 <strong data-start="143" data-end="165">공통 Modal 컨테이너 컴포넌트</strong>입니다.<br data-start="169" data-end="172">
모달의 오버레이, 열림/닫힘 제어, 스크롤 잠금 등의 <strong data-start="202" data-end="215">기본 동작만 담당</strong>하며,<br data-start="218" data-end="221">
실제 콘텐츠는 <code data-start="229" data-end="239">children</code>으로 전달받습니다.</p>
<hr data-start="251" data-end="254">
<h2 data-start="256" data-end="267">📦 Props</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Prop | Type | Required | Description
-- | -- | -- | --
isOpen | boolean | ✅ | 모달 표시 여부
onClose | () => void | ✅ | 배경 클릭 시 호출되는 닫기 콜백
children | React.ReactNode | ❌ | 모달 내부 콘텐츠

</div></div>
<hr data-start="484" data-end="487">
<h2 data-start="489" data-end="500">🎨 주요 특징</h2>
<h3 data-start="502" data-end="538">1️⃣ Portal 기반 렌더링 (createPortal)</h3>
<p data-start="540" data-end="580">이 컴포넌트는 DOM 트리 외부의 <code data-start="559" data-end="571">#modalRoot</code>에 렌더링됩니다.</p>
<p data-start="582" data-end="592">필수 DOM 구조:</p>
<pre class="overflow-visible! px-0!" data-start="594" data-end="654"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-html"><span><span><span class="hljs-tag">&lt;<span class="hljs-name">div</span></span></span><span> </span><span><span class="hljs-attr">id</span></span><span>=</span><span><span class="hljs-string">"root"</span></span><span>&gt;</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">div</span></span></span><span>&gt;
</span><span><span class="hljs-tag">&lt;<span class="hljs-name">div</span></span></span><span> </span><span><span class="hljs-attr">id</span></span><span>=</span><span><span class="hljs-string">"modalRoot"</span></span><span>&gt;</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">div</span></span></span><span>&gt;
</span></span></code></div></div></pre>
<hr data-start="656" data-end="659">
<h3 data-start="661" data-end="679">2️⃣ Open 상태 제어</h3>
<ul data-start="681" data-end="760">
<li data-start="681" data-end="728">
<p data-start="683" data-end="728"><code data-start="683" data-end="701">isOpen === false</code> → 컴포넌트 렌더링 안 함 (<code data-start="718" data-end="724">null</code> 반환)</p>
</li>
<li data-start="729" data-end="760">
<p data-start="731" data-end="760"><code data-start="731" data-end="748">isOpen === true</code> → Portal 생성</p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="762" data-end="797"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ts"><span><span><span class="hljs-keyword">if</span></span><span> (!isOpen) </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-literal">null</span></span><span>;
</span></span></code></div></div></pre>
<hr data-start="799" data-end="802">
<h3 data-start="804" data-end="827">3️⃣ Overlay 클릭 시 닫힘</h3>
<p data-start="829" data-end="860">배경(overlay)을 클릭하면 <code data-start="847" data-end="856">onClose</code> 호출:</p>
<pre class="overflow-visible! px-0!" data-start="862" data-end="896"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-tsx"><span><span>&lt;div onClick={onClose}&gt;
</span></span></code></div></div></pre>
<p data-start="898" data-end="918">모달 내부 클릭은 이벤트 전파 차단:</p>
<pre class="overflow-visible! px-0!" data-start="920" data-end="967"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-tsx"><span><span>onClick={</span><span><span class="hljs-function">(<span class="hljs-params">e</span></span></span><span>) =&gt; e.</span><span><span class="hljs-title function_">stopPropagation</span></span><span>()}
</span></span></code></div></div></pre>
<hr data-start="969" data-end="972">
<h3 data-start="974" data-end="998">4️⃣ Body Scroll Lock</h3>
<p data-start="1000" data-end="1026">모달이 열리면 페이지 스크롤을 자동 차단합니다.</p>
<pre class="overflow-visible! px-0!" data-start="1028" data-end="1078"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ts"><span><span><span class="hljs-variable language_">document</span></span><span>.</span><span><span class="hljs-property">body</span></span><span>.</span><span><span class="hljs-property">style</span></span><span>.</span><span><span class="hljs-property">overflow</span></span><span> = </span><span><span class="hljs-string">"hidden"</span></span><span>;
</span></span></code></div></div></pre>
<ul data-start="1080" data-end="1117">
<li data-start="1080" data-end="1095">
<p data-start="1082" data-end="1095">닫힐 때: <code data-start="1088" data-end="1095">unset</code></p>
</li>
<li data-start="1096" data-end="1117">
<p data-start="1098" data-end="1117">컴포넌트 언마운트 시에도 자동 복원</p>
</li>
</ul>
<hr data-start="1119" data-end="1122">
<h3 data-start="1124" data-end="1159">5️⃣ 반응형 레이아웃 (Mobile / Desktop)</h3>
<h4 data-start="1161" data-end="1169">모바일</h4>
<ul data-start="1171" data-end="1217">
<li data-start="1171" data-end="1183">
<p data-start="1173" data-end="1183">하단 슬라이드 형태</p>
</li>
<li data-start="1184" data-end="1204">
<p data-start="1186" data-end="1204"><code data-start="1186" data-end="1204">rounded-t-[24px]</code></p>
</li>
<li data-start="1205" data-end="1217">
<p data-start="1207" data-end="1217">full width</p>
</li>
</ul>
<h4 data-start="1219" data-end="1229">md 이상</h4>
<ul data-start="1231" data-end="1289">
<li data-start="1231" data-end="1238">
<p data-start="1233" data-end="1238">중앙 정렬</p>
</li>
<li data-start="1239" data-end="1260">
<p data-start="1241" data-end="1260">고정 폭 <code data-start="1246" data-end="1260">md:w-[384px]</code></p>
</li>
<li data-start="1261" data-end="1289">
<p data-start="1263" data-end="1289">전체 라운드 <code data-start="1270" data-end="1289">md:rounded-[24px]</code></p>
</li>
</ul>
<p data-start="1291" data-end="1299">Overlay:</p>
<pre class="overflow-visible! px-0!" data-start="1301" data-end="1355"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ts"><span><span>fixed inset-</span><span><span class="hljs-number">0</span></span><span> flex items-end </span><span><span class="hljs-attr">md</span></span><span>:items-center
</span></span></code></div></div></pre>
<hr data-start="1357" data-end="1360">
<h3 data-start="1362" data-end="1380">6️⃣ 디자인 시스템 반영</h3>
<ul data-start="1382" data-end="1499">
<li data-start="1382" data-end="1406">
<p data-start="1384" data-end="1406">Overlay: <code data-start="1393" data-end="1406">bg-black/50</code></p>
</li>
<li data-start="1407" data-end="1450">
<p data-start="1409" data-end="1450">Modal background: <code data-start="1427" data-end="1450">bg-background-primary</code></p>
</li>
<li data-start="1451" data-end="1499">
<p data-start="1453" data-end="1460">Radius:</p>
<ul data-start="1463" data-end="1499">
<li data-start="1463" data-end="1481">
<p data-start="1465" data-end="1481">Mobile: top only</p>
</li>
<li data-start="1484" data-end="1499">
<p data-start="1486" data-end="1499">Desktop: full</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1501" data-end="1504">
<h2 data-start="1506" data-end="1517">💻 사용 예시</h2>
<pre class="overflow-visible! px-0!" data-start="1519" data-end="1894"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-tsx">

import { useState } from "react";
import Modal from "@/components/common/Modal";

function Example() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <button onClick={() => setIsOpen(true)}>모달 열기</button>

      <Modal isOpen={isOpen} onClose={() => setIsOpen(false)}>
        <h2>제목</h2>
        <p>모달 내용</p>
      </Modal>
    </>
  );
}

</span></span></code></div></div></pre>
<hr data-start="1896" data-end="1899">
<h2 data-start="1901" data-end="1911">⚠️ 주의사항</h2>
<h3 data-start="1913" data-end="1926">✅ 브라우저 전용</h3>
<p data-start="1928" data-end="1949"><code data-start="1928" data-end="1938">document</code>를 직접 사용하므로:</p>
<ul data-start="1951" data-end="2010">
<li data-start="1951" data-end="1968">
<p data-start="1953" data-end="1968">SSR 환경에서는 사용 불가</p>
</li>
<li data-start="1969" data-end="2010">
<p data-start="1971" data-end="2010">Next.js App Router에서는 <code data-start="1993" data-end="2007">"use client"</code> 필요</p>
</li>
</ul>
<hr data-start="2012" data-end="2015">
<h3 data-start="2017" data-end="2035">✅ modalRoot 필수</h3>
<p data-start="2037" data-end="2059">아래 노드가 없으면 렌더링되지 않습니다:</p>
<pre class="overflow-visible! px-0!" data-start="2061" data-end="2099"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-html"><span><span><span class="hljs-tag">&lt;<span class="hljs-name">div</span></span></span><span> </span><span><span class="hljs-attr">id</span></span><span>=</span><span><span class="hljs-string">"modalRoot"</span></span><span>&gt;</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">div</span></span></span><span>&gt;
</span></span></code></div></div></pre>
<hr data-start="2101" data-end="2104">
<h3 data-start="2106" data-end="2119"></h3>