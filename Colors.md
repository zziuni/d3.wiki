> [Wiki](Home) ▸ [[API Reference]] ▸ [[Core]] ▸ **Colors**

시각화 작업에는 색상 작업이 동반되기도 한다. 물론 브라우저가 대부분의 색을 이해하기는 하지만 자바스크립트로 색상 조절을 하기에 이 것만으론 부족한다. D3는 색공간간의 보간(interpolation)이 가능하고 색의 밝기 조절(brigher, darker)이 가능한 RGP와 HSL 색상 표현을 지원한다. 색상 조절에 대한 더 자세한 내용은 위키피디아의 [[RGB|http://en.wikipedia.org/wiki/RGB_color_model]]의 [[HSL|http://en.wikipedia.org/wiki/HSL_and_HSV]]를 참고하라.

참고: 직접 색상을 다루다 보면 D3에 내장된 [[interpolateRgb|Transitions#wiki-d3_interpolateRgb]], [[interpolateHsl|Transitions#wiki-d3_interpolateHsl]], [[scales|Scales]]를 참고해야 할 수도 있다. 

색상 팔레트를 찾고 있다면 [ordinal scales](Ordinal-Scales)를 참고하라. 

## RGB

<a name="d3_rgb" href="Colors#wiki-d3_rgb">#</a> d3.<b>rgb</b>(<i>r</i>, <i>g</i>, <i>b</i>)

주어진  *r*, *g*, *b* 채널값으로 신규 RGB 색상을 생성한다. 각 채널에서는 [0,255] 범위내의 정수값을 사용해야 한다. 반환 객체의 `r`, `g`, `b` 속성이 각 채널이다. 

<a href="Colors#wiki-d3_rgb">#</a> d3.<b>rgb</b>(<i>color</i>)

*color* 문자열을 파싱해서 신규 RGB 색상을 생성한다. *color* 가 문자열이 아니면, 문자열로 강제한다. 그러므로 생성자는 이미 존재하는 색상의 사본을 생성하거나 [d3.hsl](Colors#wiki-d3_hsl) 색상을 RBG로 전환하는데 사용할 수 있다. 색상 문자열 형태는 다음과 같다. 

* 10진수 rgb - "rgb(255,255,255)"
* 10진수 hsl - "hsl(120,50%,20%)"
* 16진수 rgb - "#ffeeaa"
* 단축 16진수 rgb - "#fea"
* 색상명 - "red", "white", "blue"

결과 색상은 [0,255] 범위의 빨강, 녹색, 파랑 정수값으로 저장된다. 반환 객체의 `r`, `g`, `b` 속성이 각 채널이다. 색상명은 CSS 표준안의 [[색상명 |http://www.w3.org/TR/SVG/types.html#ColorKeywords]] 목록을 지원한다. HSL 색상이라면 [hsl.rgb](Colors#wiki-hsl_rgb)과 동일방식으로 RGB로 변환한다. 

<a name="rgb_brighter" href="Colors#wiki-rgb_brighter">#</a> rgb.<b>brighter</b>([<i>k</i>])

원래 색상보다 좀 더 밝은 색상 사본을 반환한다. 각 채널에 0.7 ^ *-k* 를 곱한다. 감마 값 *k* 를 생략하면 기본값은 1이다. 채널값의 유효범위는 최대 255, 최소 30이다.

<a name="rgb_darker" href="Colors#wiki-rgb_darker">#</a> rgb.<b>darker</b>([<i>k</i>])

원래 색상보다 좀 더 어두운 색상 사본을 반환한다. 각 채널에 0.7 ^ *k* 를 곱한다. 감마값 *k* 를 생략하면 기본값은 1이다. 

<a name="rgb_hsl" href="Colors#wiki-rgb_hsl">#</a> rgb.<b>hsl</b>()

HSL 색공간에서의 동일 색상을 반환한다. 반환객체에 대한 상세 내용은 [d3.hsl](Colors#wiki-d3_hsl)를 참고하라. [[CSS3 Color Module Level 3|http://www.w3.org/TR/css3-color/#hsl-color]]에서 HSL의 RGB 변환을 설명하고 있는데 이 연산자는 그 반대 역활의 연산자다. 

<a name="rgb_toString" href="Colors#wiki-rgb_toString">#</a> rgb.<b>toString</b>()

RGB 색상을 "#f7eaba"같은 16진수 문자열로 변환한다. 

## HSL

<a name="d3_hsl" href="Colors#wiki-d3_hsl">#</a> d3.<b>hsl</b>(<i>h</i>, <i>s</i>, <i>l</i>)

주어진 색조(hue) *h*, 채도(saturation) *s*, 명도(lightness) *l* 값으로 신규 HSL 색상을 생성한다. 색조은 [0,360] 범위내의 숫자여야만 하고, 채도와 명도는 [0,1] (백분률이 아님) 범위내 여야 한다. 반환 객체의 `h`, `s`, `l` 속성이 이들 값을 나타낸다. 

<a href="Colors#wiki-d3_hsl">#</a> d3.<b>hsl</b>(<i>color</i>)

*color* 문자열을 파싱해서 신규 RGB 색상을 생성한다. *color* 가 문자열이 아니면 문자열로 강제한다. 그러므로 생성자는 이미 존재하는 생상의 사본을 생성하거나 [d3.rgb](Colors#wiki-d3_rgb) 색상을 HSL로 전환하는데 사용할 수 있다. 색상 문자열 형태는 다음과 같다. 

* 10진수 rgb - "rgb(255,255,255)"
* 10진수 hsl - "hsl(120,50%,20%)"
* 16진수 rgb - "#ffeeaa"
* 단축 16진수 rgb - "#fea"
* 색상명 - "red", "white", "blue"

결과 색상은 [0,360] 범위의 색조과 [0,1] 범위의 채도, 명도로 저장된다. 반환 객체의 'h', 's', 'l' 속성이 각 해당 값이다. CSS 표준안의 [[색상명 |http://www.w3.org/TR/SVG/types.html#ColorKeywords]] 목록을 지원한다. RGB 색상이라면 [rgb.hsl](Colors#wiki-rgb_hsl)과 동일방식으로 HSL로 변환한다. 

<a name="hsl_brighter" href="Colors#wiki-hsl_brighter">#</a> hsl.<b>brighter</b>([<i>k</i>])

원래 색상보다 좀 더 밝은 색상 사본을 반환한다. 명도 채널에 0.7 ^ *-k* 를 곱한다. 감마 값 *k* 를 생략하면 기본값은 1이다. 

<a name="hsl_darker" href="Colors#wiki-hsl_darker">#</a> hsl.<b>darker</b>([<i>k</i>])

원래 색상보다 좀 더 어두운 색상 사본을 반환한다. 명도 채널에 0.7 ^ *k* 를 곱한다. 감마값 *k* 를 생략하면 기본값은 1이다. 

<a name="hsl_rgb" href="Colors#wiki-hsl_rgb">#</a> hsl.<b>rgb</b>()

RGB 색공간에서의 동일 색상을 반환한다. 반환객체에 대한 상세 내용은 [d3.rgb](Colors#wiki-d3_rgb)를 참고하라. [[CSS3 Color Module Level 3|http://www.w3.org/TR/css3-color/#hsl-color]]에서 HSL의 RGB 변환을 설명하고 있다.

<a name="hsl_toString" href="Colors#wiki-hsl_toString">#</a> hsl.<b>toString</b>()

HSL 색상을 "#f7eaba"같은 RGB 16진수 문자열로 변환한다. 

## HCL

<a name="d3_hcl" href="#wiki-d3_hcl">#</a> d3.<b>hcl</b>(<i>h</i>, <i>c</i>, <i>l</i>)

…

<a href="#wiki-d3_hcl">#</a> d3.<b>hcl</b>(<i>color</i>)

…

<a name="hcl_brighter" href="#wiki-hcl_brighter">#</a> hcl.<b>brighter</b>([<i>k</i>])

…

<a name="hcl_darker" href="#wiki-hcl_darker">#</a> hcl.<b>darker</b>([<i>k</i>])

…

<a name="hcl_rgb" href="#wiki-hcl_rgb">#</a> hcl.<b>rgb</b>()

…

<a name="hcl_toString" href="#wiki-hcl_toString">#</a> hcl.<b>toString</b>()

HCL 색상을 "#f7eaba"같은 RGB 16진수 문자열로 변환한다. 

## L\*a\*b\*

<a name="d3_lab" href="#wiki-d3_lab">#</a> d3.<b>lab</b>(<i>l</i>, <i>a</i>, <i>b</i>)

…

<a href="#wiki-d3_lab">#</a> d3.<b>lab</b>(<i>color</i>)

…

<a name="lab_brighter" href="#wiki-lab_brighter">#</a> lab.<b>brighter</b>([<i>k</i>])

…

<a name="lab_darker" href="#wiki-lab_darker">#</a> lab.<b>darker</b>([<i>k</i>])

…

<a name="lab_rgb" href="#wiki-lab_rgb">#</a> lab.<b>rgb</b>()

…

<a name="lab_toString" href="#wiki-lab_toString">#</a> lab.<b>toString</b>()

L\*a\*b\* 색상을 "#f7eaba"같은 RGB 16진수 문자열로 변환한다. 