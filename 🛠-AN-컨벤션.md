# 📝 안드로이드 개발 컨벤션
본 컨벤션 문서는 [PRNDcompany/android-style-guide](https://github.com/PRNDcompany/android-style-guide)의 [Kotlin.md](https://github.com/PRNDcompany/android-style-guide/blob/main/Kotlin.md) 및 [Resource.md](https://github.com/PRNDcompany/android-style-guide/blob/main/Resource.md)를 기반으로 작성되었습니다.

## 1. 일반 원칙

- **기존 컨벤션 유지**: 현재 문서에 명시된 모든 기존 컨벤션은 어떠한 경우에도 변경할 수 없습니다.
- **신규 컨벤션 추가**: 프로젝트 진행 중 필요한 경우 새로운 컨벤션을 논의하고 본 문서에 추가할 수 있습니다.

---

## 2. Kotlin 코드 컨벤션

### 2.1. Boolean 비교

- `if (a?.b?.isTraded ?: false)` 방식보다는 `if (a?.b?.isTraded == true)` 와 같은 방식으로 명시적인 비교를 선호합니다.

### 2.2. Custom Accessor vs Function

- *행동(Action)**을 나타내는 개념이라면 `function`으로 정의합니다.
- *상태나 값 등 정보(State/Value)**를 가져오는 개념이라면 `custom accessor`(속성)로 정의합니다.
    - 참조: [[Kotlin: should I define Function or Property?](https://www.google.com/search?q=https://kotlinlang.org/docs/coding-conventions.html%23functions-vs-properties)](https://www.google.com/search?q=https://kotlinlang.org/docs/coding-conventions.html%23functions-vs-properties)

### 2.4. Naming Rules

### 2.4.1. Package 이름

- package 이름은 **소문자**로 작성합니다.
    - 예시: `package kr.co.prnd.domain`
- **underscore(`_`)는 사용하지 않습니다.**
    - `//warning 
    package kr.co.prnd.domain_module`
- 예외적으로 불가피하게 연결된 단어를 붙여서 사용해야 하는 경우에는 **camelCase**로 처리합니다.
    - 예시: `package com.example.myProject`

### 2.4.2. LiveData 변수명

- XML에서 클릭 이벤트 시 사용되는 `LiveData`의 변수명은 `xxxEvent`로 선언합니다.
    - 참조: [[Google Android Jetpack Compose samples (Blueprint)](https://www.google.com/search?q=https://github.com/android/architecture-samples/blob/dev-dagger/app/src/main/java/com/example/android/architecture.samples/tasks/TasksViewModel.kt%23L106)](https://www.google.com/search?q=https://github.com/android/architecture-samples/blob/dev-dagger/app/src/main/java/com/example/android/architecture.samples/tasks/TasksViewModel.kt%23L106)

### 2.4.3. 함수 이름

- **ViewModel을 `observe()`할 때 모아 놓는 함수 이름**:
    - `setupXXX()`
- **서버에서 데이터를 불러올 때 함수 이름**:
    - `fetchXXX()`
- **서버에 데이터를 저장할 때 함수 이름**:
    - `saveXXX()`
- **Return 값이 있는 데이터를 불러올 때 함수 이름**:
    - `getXXX()`
- **특정 객체를 찾는 함수 이름**:
    - `findXXX()`
- **복수형 데이터를 가져올 때는 뒤에 `s`를 붙입니다.**
    - `getBrands()` // O
    - `getBrandList()` // X
- **Raw 값으로부터 `enum`을 찾을 때 함수 이름은 `find()`로 합니다.**
    
    ```kotlin
    enum class Color {
        RED, BLUE, GREEN;
    
        fun find(rawColor: String): Color = when (rawColor) {
            "red" -> RED
            "blue" -> BLUE
            "green" -> GREEN
            else -> throw IllegalArgumentException("invalid color: $rawColor")
        }
    }
    ```
    

### 2.5. Listener Naming

### 2.5.1. Listener 인터페이스 이름

- `function`을 1개만 가진 경우: `fun interface OnXXXXListener`
- `function`을 2개 이상 가진 경우: `interface XXXListener`

### 2.5.2. `on[명사][동사]()` (현재형)

- **Publisher(이벤트 발생 주체)가 이벤트만 전달하고 Listener가 전적인 책임을 처리할 때 사용합니다.**
- 이벤트를 `handle`하는 주체가 `listen`하고 있는 곳일 때 사용합니다.
    - 예시: `fun onClick()`, `fun onFocusChange()`, `fun onScrollChange()`, `fun onAnimationStart()`, `fun onTextChange()`

### 2.5.3. `on[명사][동사 과거형]()`

- **Publisher가 무언가를 처리하고 Listener에게 해당 동작이 완료되었음을 알릴 때 사용합니다.**
- 어떤 동작을 하고 나서 이 동작이 일어났음을 Listener에게 알려줄 때 사용합니다.
- `onEach()`, `doOnXXX()` 개념처럼 특정 이벤트를 `intercept`해서 쓸 때 사용합니다.
- 동작을 한 뒤에 Listener를 호출해야 과거형의 이름과 일치합니다.
    - 예시: `fun onScrollStateChanged()`, `fun onTextChanged()`

### 2.5.4. 기타 Listener 규칙

- Listener를 구현하는 곳에서 과거형 여부에 따라, 해당 이벤트에 대한 처리를 해야 하는지 말아야 하는지를 판단할 수 있습니다.

### 2.6. Formatting

### 2.6.1. 개행

- 생성자, 함수에서 Parameter를 정의할 때 한 줄로 정의 가능하면 한 줄로 작성합니다.
- 한 줄로 정의하기 어렵다면 각 parameter별로 개행합니다.

### 2.6.2. `When` Statement

- 한 줄에 들어가는 `when` 분기는 중괄호(`{}`)를 사용하지 않습니다.
    
    ```kotlin
    when (value) {
        0 -> return
        // ...
    }
    ```
    
- 여러 개의 조건을 동시에 사용하는 경우 `>`를 포함한 블록은 다음 줄로 내려서 작성합니다.
    
    ```kotlin
    when (value) {
        foo -> // ...
        bar,
        baz     -> return
    }
    ```
<hr>
<h2>3. Android Resource 컨벤션</h2>
<h3>3.1. Layout</h3>
<h3>3.1.1. Layout 파일 이름 (<code>&lt;WHAT&gt;_&lt;WHERE&gt;</code>)</h3>

WHAT Prefix | 설명
-- | --
activity_ | Activity에서 쓰이는 layout
fragment_ | Fragment에서 쓰이는 layout
dialog_ | Dialog에서 쓰이는 layout
view_ | CustomView에서 쓰이는 layout
item_ | RecyclerView, GridView, ListView 등 ViewHolder에 쓰이는 layout
layout_ | <include/>로 재사용되는 공통의 layout


<h3>3.2.3. Background Drawable 이름</h3>
<ul>
<li>배경색이 pressed 상태에 따라 white -&gt; sky_blue로 변하는 경우: <code>bg_white_to_sky_blue.xml</code></li>
<li>배경이 white 색의 24dp로 테두리를 그리는 경우: <code>bg_white_radius_24dp.xml</code></li>
<li>배경이 투명하며 배경의 선만을 sky_blue 색의 8dp로 테두리를 그리는 경우: <code>bg_stroke_sky_blue_radius_8dp.xml</code></li>
</ul>
<h3>3.2.4. 기타 Drawable 규칙</h3>
<ul>
<li><code>img_xxx</code>의 경우 파일의 크기가 큰 경우가 많으므로 <code>tinypng</code>에서 파일 크기를 줄인 뒤에 추가해야 합니다. (GitHub <code>imgbot</code>을 사용한다면 생략 가능)</li>
<li>대부분 용량이 큰 파일이어서 <code>xxxhdpi</code>에만 넣습니다.</li>
<li><strong>예시</strong>:
<ul>
<li><code>btn_call_normal.png</code>: 전화 걸기 버튼 이미지</li>
<li><code>btn_call_pressed.png</code>: 전화 걸기 버튼 눌렸을 때의 이미지</li>
<li><code>btn_call.xml</code>: 전화 걸기 버튼 이미지의 selector xml</li>
<li><code>ic_dealer_gift.png</code>: 딜러가 보내준 기프티콘을 보여줄 때 표시되는 이미지</li>
<li><code>img_splash_chart.png</code>: 스플래시 화면에서 보여지는 차트 이미지</li>
</ul>
</li>
</ul>
<h3>3.3. Dimension</h3>
<p>3.3.1. Dimension 이름</p>
<ul>
<li>여러 군데에서 재사용되는 개념이라면 변수로 정의하여 <code>@dimen/xxx</code>와 같이 사용합니다.</li>
<li>그렇지 않다면 명시적으로 <code>16dp</code>와 같이 XML 코드에 직접 작성합니다.</li>
</ul>
<h3>3.3.2. Margin/Padding4</h3>
<ul>
<li>대부분의 margin/padding은 아래 정의된 <code>space_xxx</code>로만 사용되도록 합니다.
<ul>
<li><code>&lt;dimen name=&quot;space_small&quot;&gt;12dp&lt;/dimen&gt;</code></li>
<li><code>&lt;dimen name=&quot;space_median&quot;&gt;16dp&lt;/dimen&gt;</code></li>
<li><code>&lt;dimen name=&quot;space_s_large&quot;&gt;18dp&lt;/dimen&gt;</code></li>
<li><code>&lt;dimen name=&quot;space_large&quot;&gt;20dp&lt;/dimen&gt;</code></li>
<li><code>&lt;dimen name=&quot;space_x_large&quot;&gt;24dp&lt;/dimen&gt;</code></li>
</ul>
</li>
<li>그 외에 특정 화면에서 위의 값을 따르지 않는 경우, <code>&lt;WHERE&gt;_&lt;DESCRIPTION&gt;_&lt;WHAT&gt;</code>의 규칙으로 만듭니다.
<ul>
<li>예시:
<ul>
<li><code>&lt;dimen name=&quot;register_car_item_car_model_start_padding&quot;&gt;40dp&lt;/dimen&gt;</code></li>
<li><code>&lt;dimen name=&quot;register_car_item_grade_start_padding&quot;&gt;56dp&lt;/dimen&gt;</code></li>
<li><code>&lt;dimen name=&quot;register_car_item_car_detail_start_padding&quot;&gt;72dp&lt;/dimen&gt;</code></li>
</ul>
</li>
</ul>
</li>
<li>2번 이상 쓰이는 경우는 <code>dimen</code>에 정의하는 것을 강제하고, 1번만 쓰이는 경우에는 XML 코드에 직접 넣어도 괜찮습니다.</li>
</ul>
<h3>3.3.3. Height/Size</h3>
<ul>
<li>높이만 지정할 때는 <code>height</code>, 1:1 비율로 같은 값이 들어갈 때는 <code>size</code>로 합니다.
<ul>
<li>예시:
<ul>
<li><code>&lt;dimen name=&quot;toolbar_height&quot;&gt;56dp&lt;/dimen&gt;</code></li>
<li><code>&lt;dimen name=&quot;register_input_view_default_height&quot;&gt;280dp&lt;/dimen&gt;</code></li>
<li><code>&lt;dimen name=&quot;register_input_view_collapse_height&quot;&gt;200dp&lt;/dimen&gt;</code></li>
<li><code>&lt;dimen name=&quot;dealer_profile_image_size&quot;&gt;48dp&lt;/dimen&gt;</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>3.4. String</h3>
<h3>3.4.1. String 이름 (<code>&lt;WHERE&gt;_&lt;DESCRIPTION&gt;</code>)</h3>
<ul>
<li>특정 화면에서 쓰이는 텍스트가 아니라 여러 군데에서 공통으로 재사용될 텍스트라면 <code>all_&lt;DESCRIPTION&gt;</code>으로 이름을 짓습니다.</li>
<li><strong>예시</strong>:
<ul>
<li><code>permission_dialog_camera_title</code>: 카메라 권한을 요구하는 Dialog의 제목</li>
<li><code>permission_dialog_camera_description</code>: 카메라 권한을 요구하는 Dialog의 설명 내용</li>
<li><code>all_yes</code>: 네</li>
<li><code>all_ok_understand</code>: 여러 Dialog에서 네, 알겠습니다로 쓰이는 공통의 텍스트</li>
</ul>
</li>
</ul>
<h3>3.4.2. 문단</h3>
<ul>
<li>
<p>문단 형태의 긴 문자열로 개행(<code>\\n</code>)이 필요한 경우, <code>\\n</code>을 다음 줄의 앞에 씁니다.</p>
<pre><code class="language-kotlin">&lt;string name=&quot;sample&quot;&gt;문단 첫번째줄
    \\\\n문단 두번째줄
    \\\\n문단 세번째줄&lt;/string&gt;
</code></pre>
</li>
</ul>
<h3>3.5. Theme/Style</h3>
<h3>3.5.1. 파일 위치 및 사용 규칙</h3>
<ul>
<li><code>Theme</code>는 <code>themes.xml</code>, <code>Style</code>은 <code>styles.xml</code>에 추가합니다.</li>
<li>1번만 쓰이는 경우에는 <code>style</code>을 만들지 않습니다. (단, 앞으로 재사용될 가능성이 높은 경우에는 가능)</li>
<li>모든 <code>style</code>은 <code>parent</code>를 갖습니다.</li>
</ul>
<h3>3.5.2. Naming</h3>
<ul>
<li>
<p><code>style</code>의 이름은 <code>parent</code>의 이름 패턴과 맞춥니다.</p>
<pre><code class="language-kotlin">&lt;style name=&quot;Widget.HeyDealer.Button&quot; parent=&quot;@style/Widget.AppCompat.Button&quot;&gt;
&lt;/style&gt;
</code></pre>
</li>
<li>
<p><code>parent</code>에서 일부 내용만 수정하고자 하는 경우, <code>parent</code> 이름 뒤에 달라진 내용의 내용을 추가해줍니다.</p>
<pre><code class="language-kotlin">&lt;style name=&quot;Theme.HeyDealer.Transparent&quot; parent=&quot;Theme.HeyDealer&quot;&gt;
&lt;/style&gt;
</code></pre>
</li>
<li>
<p><code>Base Style</code>과 <code>Theme</code>의 경우는 앞에 <code>Base</code>를 붙입니다.XML</p>
<pre><code class="language-kotlin">&lt;style name=&quot;Base.Theme&quot; parent=&quot;...&quot; /&gt;
&lt;style name=&quot;Base.Theme.Transparent&quot;&gt;...&lt;/style&gt;

&lt;style name=&quot;HeyDealerTheme&quot; parent=&quot;Base.Theme&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;HeyDealerTheme.Transparent&quot; parent=&quot;Base.Theme.Transparent&quot; /&gt;

&lt;style name=&quot;Base.TextAppearance.HeyDealer&quot; parent=&quot;...&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;Base.TextAppearance.HeyDealer.Headline&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;TextAppearance.HeyDealer.Headline1&quot; parent=&quot;Base.TextAppearance.HeyDealer.Headline&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;TextAppearance.HeyDealer.Headline2&quot; parent=&quot;Base.TextAppearance.HeyDealer.Headline&quot;&gt;...&lt;/style&gt;
</code></pre>
</li>
</ul>
<h3>3.5.3. Attribute</h3>
<ul>
<li>
<p>Attribute 이름은 <strong>camelCase</strong>로 합니다.XML</p>
<pre><code class="language-kotlin">&lt;attr name=&quot;numStars&quot; format=&quot;integer&quot; /&gt;
</code></pre>
</li>
<li>
<p>기존에 정의되어 있는 <code>android:xxx</code>와 같은 동작을 유도하는 경우, 이 태그를 재사용합니다.XML</p>
<pre><code class="language-kotlin">&lt;declare-styleable name=&quot;SpannedGridLayoutManager&quot;&gt;
    &lt;attr name=&quot;android:orientation&quot; /&gt;
    &lt;/declare-styleable&gt;
</code></pre>
</li>
</ul>
<h3>3.6. 기타 Resource 규칙</h3>
<ul>
<li><code>android:xxxLeft</code>/<code>android:xxxRight</code> 대신 **<code>android:xxxStart</code>/<code>android:xxxEnd</code>*를 사용합니다. (모든 Left/Right 사용 부분에 적용)</li>
</ul>
<!-- notionvc: 2cb13884-7648-4212-91e7-21c402e0df6a -->