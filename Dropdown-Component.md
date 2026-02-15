<h1 data-start="98" data-end="118">Dropdown Component</h1>
<p data-start="120" data-end="199">다양한 트리거(텍스트/아이콘)를 통해 옵션 리스트를 노출하고,<br data-start="154" data-end="157">
선택 시 <strong data-start="162" data-end="181">액션 실행 또는 라우팅 이동</strong>을 처리하는 공통 컴포넌트입니다.</p>
<p data-start="201" data-end="253">프리셋 옵션(<code data-start="208" data-end="222">DEFAULT_LIST</code>)과 커스텀 옵션(<code data-start="232" data-end="241">options</code>)을 모두 지원합니다.</p>
<hr data-start="255" data-end="258">
<h2 data-start="260" data-end="271">📦 Types</h2>
<h3 data-start="273" data-end="283">Option</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Field | Type | Required | Description
-- | -- | -- | --
label | string | ✅ | 화면에 표시될 텍스트
value | string | ✅ | 옵션을 식별하는 값 (React key 및 선택 상태 관리)
link | string | ❌ | 선택 시 이동할 라우트 경로
action | () => void | ❌ | 선택 시 실행할 커스텀 함수

</div></div>
<blockquote data-start="2441" data-end="2483">
<p data-start="2443" data-end="2483"><code data-start="2443" data-end="2449">icon</code> prop이 전달되면 기본 아이콘보다 <strong data-start="2470" data-end="2479">우선 적용</strong>됩니다.</p>
</blockquote>
<hr data-start="2485" data-end="2488">
<h3 data-start="2490" data-end="2519">반응형 레이아웃 (Responsive)</h3>
<ul data-start="2521" data-end="2589">
<li data-start="2521" data-end="2555">
<p data-start="2523" data-end="2531">기본 사이즈</p>
<ul data-start="2534" data-end="2555">
<li data-start="2534" data-end="2555">
<p data-start="2536" data-end="2555">h-[40px], w-[120px]</p>
</li>
</ul>
</li>
<li data-start="2556" data-end="2589">
<p data-start="2558" data-end="2565">md 이상</p>
<ul data-start="2568" data-end="2589">
<li data-start="2568" data-end="2589">
<p data-start="2570" data-end="2589">h-[44px], w-[130px]</p>
</li>
</ul>
</li>
</ul>
<p data-start="2591" data-end="2599">리스트 아이템:</p>
<ul data-start="2600" data-end="2627">
<li data-start="2600" data-end="2613">
<p data-start="2602" data-end="2613">기본 h-[40px]</p>
</li>
<li data-start="2614" data-end="2627">
<p data-start="2616" data-end="2627">md h-[47px]</p>
</li>
</ul>
<hr data-start="2629" data-end="2632">
<h3 data-start="2634" data-end="2660">디자인 시스템 반영 (Style)</h3>
<p data-start="2662" data-end="2676">프로젝트 전역 토큰 사용:</p>
<ul data-start="2678" data-end="2816">
<li data-start="2678" data-end="2698">
<p data-start="2680" data-end="2698"><code data-start="2680" data-end="2698">bg-color-inverse</code></p>
</li>
<li data-start="2699" data-end="2721">
<p data-start="2701" data-end="2721"><code data-start="2701" data-end="2721">text-color-default</code></p>
</li>
<li data-start="2722" data-end="2752">
<p data-start="2724" data-end="2752"><code data-start="2724" data-end="2752">border-background-tertiary</code></p>
</li>
<li data-start="2753" data-end="2784">
<p data-start="2755" data-end="2784">hover: <code data-start="2762" data-end="2784">background-secondary</code></p>
</li>
<li data-start="2785" data-end="2816">
<p data-start="2787" data-end="2816">active: <code data-start="2795" data-end="2816">background-tertiary</code></p>
</li>
</ul>
<hr data-start="2818" data-end="2821">
<h2 data-start="2823" data-end="2834">💻 사용 예시</h2>
<h3 data-start="2836" data-end="2862">1️⃣ 기본 사용 (프리셋 newest)</h3>

<pre class="overflow-visible! px-0!" data-start="2864" data-end="2948"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-tsx"><span><span>&lt;</span><span><span class="hljs-title class_">Dropdown</span></span><span>
  defaultLabel=</span><span><span class="hljs-string">"정렬"</span></span><span>
  onSelect={</span><span><span class="hljs-function">(<span class="hljs-params">item</span></span></span><span>) =&gt; </span><span><span class="hljs-variable language_">console</span></span><span>.</span><span><span class="hljs-title function_">log</span></span><span>(item)}
/&gt;
</span></span></code></div></div></pre>
<hr data-start="2950" data-end="2953">
<h3 data-start="2955" data-end="2979">2️⃣ 프리셋 변경 + 아이콘 트리거</h3>
<pre class="overflow-visible! px-0!" data-start="2981" data-end="3042"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-tsx"><span><span>&lt;</span><span><span class="hljs-title class_">Dropdown</span></span><span>
  optionsKey=</span><span><span class="hljs-string">"edit"</span></span><span>
  trigger=</span><span><span class="hljs-string">"kebab"</span></span><span>
/&gt;
</span></span></code></div></div></pre>
<hr data-start="3044" data-end="3047">
<h3 data-start="3049" data-end="3066">3️⃣ 커스텀 옵션 사용</h3>
<pre class="overflow-visible! px-0!" data-start="3068" data-end="3266"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-tsx"><span><span>&lt;</span><span><span class="hljs-title class_">Dropdown</span></span><span>
  trigger=</span><span><span class="hljs-string">"text"</span></span><span>
  defaultLabel=</span><span><span class="hljs-string">"메뉴"</span></span><span>
  options={[
    { </span><span><span class="hljs-attr">label</span></span><span>: </span><span><span class="hljs-string">"프로필"</span></span><span>, </span><span><span class="hljs-attr">value</span></span><span>: </span><span><span class="hljs-string">"profile"</span></span><span>, </span><span><span class="hljs-attr">link</span></span><span>: </span><span><span class="hljs-string">"/profile"</span></span><span> },
    { </span><span><span class="hljs-attr">label</span></span><span>: </span><span><span class="hljs-string">"로그아웃"</span></span><span>, </span><span><span class="hljs-attr">value</span></span><span>: </span><span><span class="hljs-string">"logout"</span></span><span>, </span><span><span class="hljs-attr">action</span></span><span>: handleLogout },
  ]}
/&gt;
</span></span></code></div></div></pre>
<hr data-start="3268" data-end="3271">
<h3 data-start="3273" data-end="3294">4️⃣ 선택 상태 유지 비활성화</h3>
<pre class="overflow-visible! px-0!" data-start="3296" data-end="3387"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-tsx"><span><span>&lt;</span><span><span class="hljs-title class_">Dropdown</span></span><span>
  keepSelected={</span><span><span class="hljs-literal">false</span></span><span>}
  defaultLabel=</span><span><span class="hljs-string">"반복 설정"</span></span><span>
  optionsKey=</span><span><span class="hljs-string">"repeat"</span></span><span>
/&gt;
</span></span></code></div></div></pre>
<hr data-start="3389" data-end="3392">
<h2 data-start="3394" data-end="3404"></h2>