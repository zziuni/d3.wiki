> [Wiki](Home) ▸ **API Reference**

D3의 모든 기능은 네임스페이스 `d3`에 물려있다. D3는 비표준 브라우저와의 호환을 위한 [[Date.now|https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Date/now]]와 [[Object.create|https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Object/create]]를 제외하고는 글로벌 네임스페이스에 아무것도 두지 않는다.

D3는 [[의미론적 버전 지정법|http://semver.org]]을 사용한다. D3의 버전은 `d3.version`으로 확인할 수 있다.



## [d3 (core)](Core)

### [[Selections]]
* [[d3.select|Selections#d3_select]] - 현재 문서에서 문서요소 하나를 선택한다.
* [[d3.selectAll|Selections#d3_selectAll]] - 현재 문서에서 문서요소 여러개를 선택한다.
* [[selection.attr|Selections#attr]] - 속성값을 지정하거나 가져온다.
* [[selection.classed|Selections#classed]] - CSS 클래스를 추가하거나 제거한다.
* [[selection.style|Selections#style]] - CSS 스타일 프로퍼티를 지정하거나 가져온다.
* [[selection.property|Selections#property]] - 프로퍼티의 원래 값을 지정하거나 가져온다.
* [[selection.text|Selections#text]] - 텍스트 컨텐츠를 지정하거나 가져온다.
* [[selection.html|Selections#html]] - HTML 컨텐츠를 지정하거나 가져온다.
* [[selection.append|Selections#append]] - 새로운 문서요소를 생성하고 추가한다.
* [[selection.insert|Selections#insert]] - 존재하는 문서요소 앞에 새로운 문서요소를 생성하고 추가한다.
* [[selection.remove|Selections#remove]] - 문서에서 문서요소를 제거한다.
* [[selection.data|Selections#data]] - 참조 연결 계산을 통해 데이터를 문서요소 그룹을 위해 지정하거나 가져온다.
* [[selection.enter|Selections#enter]] - 부족한 문서요소를 위한 플레이스홀더를 반환한다.
* [[selection.exit|Selections#exit]] - 더 이상 필요없는 문서요소를 반환한다.
* [[selection.filter|Selections#filter]] - 데이터 기반으로 선택물을 필터링한다.
* [[selection.datum|Selections#datum]] - 결합 연산없이 개별 문서요소에 대한 데이터를 지정하거나 가져온다.
* [[selection.sort|Selections#sort]] - 데이터 기반으로 문서의 문서요소를 정렬한다.
* [[selection.order|Selections#order]] - 선택물과 일치하기 위해서 문서에 문서요소를 랜더링한다.
* [[selection.on|Selections#on]] - 인터렉션을 위한 이벤트 리스너를 추가하거나 제거한다.
* [[selection.transition|Selections#transition]] - 선택한 문서요소에서 변환(transition)을 시작한다.
* [[selection.each|Selections#each]] - 선택한 문서요소 별로 함수를 호출한다.
* [[selection.call|Selections#call]] - 해당 선택물에서 함수를 호출한다.
* [[selection.empty|Selections#empty]] - 선택물이 비어있으면 true를 반환한다.
* [[selection.node|Selections#node]] - 선택물의 첫번째 노드에 접근한다.
* [[selection.select|Selections#select]] - 선택한 문서요소 별로 자손 문서요소 하나씩을 하위선택물로 선택한다.
* [[selection.selectAll|Selections#select]] - 선택한 문서요소 별로 여러개의 자손문서요소를 하위선택물로 선택한다.
* [[d3.selection|Selections#d3_selection]] - 선택물의 prototype를 추가하거나 인스턴스 타입를 체크한다.
* [[d3.event|Selections#d3_event]] - 인터렉션을 위한 해당 사용자 이벤트에 접근한다.
* [[d3.mouse|Selections#d3_mouse]] - 지정한 컨테이너 기준의 마우스 좌표를 반환한다.
* [[d3.touches|Selections#d3_touches]] - 지정한 컨테이너 기준으로 터치 좌표를 반환한다.

### [[Transitions]]

* [[d3.transition|Transitions#d3_transition]] - 애니메이션된 트랜지션을 시작한다.
* [[transition.delay|Transitions#delay]] - 문서요소당 지연시간(밀리초)를 지정한다.
* [[transition.duration|Transitions#duration]] - 문서요소당 지속시간(밀리초)를 지정한다.
* [[transition.ease|Transitions#ease]] - 트랜지션에 이징함수를 지정한다.
* [[transition.attr|Transitions#attr]] - 새로운 속성 값으로 부드럽게 트랜지션한다.
* [[transition.attrTween|Transitions#attrTween]] - 두 속성값 사이를 부드럽게 트랜지션 한다.
* [[transition.style|Transitions#style]] - 새로운 CSS 스타일 프로퍼티 값으로 부드럽게 트랜지션한다.
* [[transition.styleTween|Transitions#styleTween]] - 두개의 CSS 프로퍼티 값 사이를 부드럽게 트랜지션한다.
* [[transition.text|Transitions#text]] - 트랜지션이 시작할 때, 텍스트 컨텐츠를 지정한다.
* [[transition.tween|Transitions#tween]] - 트랜지션의 한 부분으로 실행하기 위한 사용자 지정 tween 연산자를 지정한다.
* [[transition.select|Transitions#select]] - 선택물의 각 문서요소의 자손 요소에서 트랜지션을 시작한다.
* [[transition.selectAll|Transitions#selectAll]] - 선택물의 각 문서요소의 자손요소들에서 트랜지션을 시작한다.
* [[transition.filter|Transitions#filter]] - 데이터를 기준으로 트랜지션을 필터링한다.
* [[transition.transition|Transitions#transition]] - 동일 문서요소에서 다른 트랜지션을 시작한다.
* [[transition.remove|Transitions#remove]] - 트랜지션 종료시점에 선택된 문서요소를 제거한다.
* [[transition.each|Transitions#each]] - 트랜지션 end 이벤트의 리스너를 추가한다.
* [[transition.call|Transitions#call]] - 전달된 함수를 해당 트랜지션에서 호출한다.
* [[d3.tween|Transitions#d3_tween]] - 트랜지션의 보간작업(interpolation)을 수정한다.
* [[d3.ease|Transitions#d3_ease]] - 트랜지션의 타이밍을 수정한다.
* [[ease|Transitions#_ease]] - 파마미터 이징 함수.
* [[d3.timer|Transitions#d3_timer]] - 사용자 정의 애니메이션 타이머를 시작한다.
* [[d3.timer.flush|Transitions#d3_timer_flush]] - 타이머를 지연없이 바로 실행한다.
* [[d3.interpolate|Transitions#d3_interpolate]] - 두 값사이를 보간한다.
* [[interpolate|Transitions#_interpolate]] - 파라미터 포간 작업 함수
* [[d3.interpolateNumber|Transitions#d3_interpolateNumber]] - 두 숫자 사이를 보간한다.
* [[d3.interpolateRound|Transitions#d3_interpolateRound]] - 두 정수 사이를 보간한다.
* [[d3.interpolateString|Transitions#d3_interpolateString]] - 두 문자열 사이를 보간한다.
* [[d3.interpolateRgb|Transitions#d3_interpolateRgb]] - 두 RGB 색상 사이를 보간한다.
* [[d3.interpolateHsl|Transitions#d3_interpolateHsl]] - 두 HSL 색상 사이를 보간한다.
* [[d3.interpolateLab|Transitions#d3_interpolateLab]] - 두 L\*a\*b\* 색상 사이를 보간한다.
* [[d3.interpolateHcl|Transitions#d3_interpolateHcl]] - 두 HCL 색상 사이를 보간한다.
* [[d3.interpolateArray|Transitions#d3_interpolateArray]] - 두 배열 사이를 보간한다.
* [[d3.interpolateObject|Transitions#d3_interpolateObject]] - 두 객체의 속성을 보간한다.
* [[d3.interpolateTransform|Transitions#d3_interpolateTransform]] - 두 개의 2D 행렬 변환를 보간한다.
* [[d3.interpolators|Transitions#d3_interpolators]] - 사용자 정의 인터폴레이터를 등록한다.


### [[Working with Arrays|Arrays]]

* [[d3.ascending|Arrays#d3_ascending]] - 정렬을 위해 두 값을 비교한다.
* [[d3.descending|Arrays#d3_descending]] - 정렬을 위해 두 값을 비교한다.
* [[d3.min|Arrays#d3_min]] - 배열에서 최소값을 찾는다.
* [[d3.max|Arrays#d3_max]] - 배열에서 최대값을 찾는다.
* [[d3.extent|Arrays#d3_extent]] - 배열체서 최대, 최소값을 찾는다.
* [[d3.sum|Arrays#d3_sum]] - 숫자 배열의 합을 계산한다.
* [[d3.mean|Arrays#d3_mean]] - 숫자 배열의 산술 평균을 계산한다.
* [[d3.median|Arrays#d3_median]] - 숫자 배열의 중간값을 계산한다. (0.5-quantile).
* [[d3.quantile|Arrays#d3_quantile]] - 정렬된 숫자 배열에서 quantile를 계산한다.
* [[d3.bisect|Arrays#d3_bisect]] -  정렬된 배열에서 값을 검색한다.
* [[d3.bisectRight|Arrays#d3_bisectRight]] - 정렬된 배열에서 값을 검색한다.
* [[d3.bisectLeft|Arrays#d3_bisectLeft]] - 정렬된 배열에서 값을 검색한다.
* [[d3.bisector|Arrays#d3_bisector]] - 접근자에서 사용하는 이등분 객체
* [[d3.shuffle|Arrays#d3_shuffle]] - 배열의 순서를 랜덤하게 만든다.
* [[d3.permute|Arrays#d3_permute]] - 색인 배열을 통해서 원소 배열을 재 정렬한다.
* [[d3.zip|Arrays#d3_zip]] - 배열들의 가변수를 변환한다.
* [[d3.transpose|Arrays#d3_transpose]] - 배열의 배열을 변환한다.
* [[d3.keys|Arrays#d3_keys]] - 연관배열의 key를 나열한다.
* [[d3.values|Arrays#d3_values]] - 연관배열의 값을 나열한다.
* [[d3.entries|Arrays#d3_entries]] - 연관배열의 key-value 항목을 나열한다.
* [[d3.split|Arrays#d3_split]] - 배열을 여러개로 분할한다.
* [[d3.merge|Arrays#d3_merge]] - 여러 배열을 하나로 합친다.
* [[d3.range|Arrays#d3_range]] - 숫자형 값의 범위를 생성한다.
* [[d3.nest|Arrays#d3_nest]] - 배열 원소를 계층구조로 그룹짓는다.
* [[nest.key|Arrays#nest_key]] - 중첩 계층구조 단계를 추가 더한다.
* [[nest.sortKeys|Arrays#nest_sortKeys]] - key로 해당 중첩 단계를 정렬한다.
* [[nest.sortValues|Arrays#nest_sortValues]] - 값으로 리프(leaf) 중첩 단계를 정렬한다.
* [[nest.rollup|Arrays#nest_rollup]] - 리프 값을 위한 rollup 함수를 지정한다.
* [[nest.map|Arrays#nest_map]] - nest 연산자를 평가해서 연관배열을 반환한다.
* [[nest.entries|Arrays#nest_entries]] - nest 연산자를 평가해서 정리된 key-values 배열을 반환한다.

### [[Math]]

* [[d3.random.normal|Math#random_normal]] - 정규분포의 난수 생성
* [[d3.transform|Math#transform]] - 2D 행렬 변환의 표준 형태를 연산한다.

### [[Loading External Resources|Requests]]
* [[d3.xhr|Requests#d3_xhr]] - XMLHttpRequest를 이용해서 리소스를 요청한다.
* [[d3.text|Requests#d3_text]] - 텍스트 파일을 요청한다.
* [[d3.json|Requests#d3_json]] - JSON blob을 요청한다.
* [[d3.html|Requests#d3_html]] - HTML 문서 조각을 요청한다.
* [[d3.xml|Requests#d3_xml]] - XML 문서 조각을 요청한다.
* [[d3.csv|CSV]] - 콤마로 값을 구분하는(CSV) 파일을 요청한다.
* [[d3.tsv|CSV#tsv]] - 탭으로 값을 구분하는(TSV) 파일을 요청한다.

### [[String Formatting|Formatting]]

* [[d3.format|Formatting#d3_format]] - 숫자를 문자열로 포맷팅한다.
* [[d3.requote|Formatting#d3_requote]] - 정규식에서 사용할 문자열을 전달한다.
* [[d3.round|Formatting#d3_round]] - 소수점 이하 특정 자리수에서 값을 반올림한다.

### [[CSV Formatting (d3.csv)|CSV]]

* [[d3.csv|CSV#csv]] - 콤마로 구분된 값(CSV) 파일을 요청한다.
* [[d3.csv.parse|CSV#parse]] - 해더를 사용한 객체로 CSV 문자열을 파싱한다.
* [[d3.csv.parseRows|CSV#parseRows]] - 해더가 없는 CSV 문자열을 배열로 파싱한다.
* [[d3.csv.format|CSV#format]] - 원소 배열을 CSV 문자열로 포매팅한다.
* [[d3.tsv|CSV#tsv]] - 탭으로 구분한 값(TSV) 파일을 요청한다.
* [[d3.tsv.parse|CSV#tsv_parse]] - 해더를 사용한 객체로 TSV 문자열을 파싱한다.
* [[d3.tsv.parseRows|CSV#tsv_parseRows]] - 해더가 없는 TSV 문자열을 배열로 파싱한다.
* [[d3.tsv.format|CSV#tsv_format]] - 원소 배열을 TSV 문자열로 포매팅한다.

### [[Colors]]

* [[d3.rgb|Colors#wiki-d3_rgb]] - RGB 색공간의 색상을 지정한다.
* [[rgb.brighter|Colors#wiki-rgb_brighter]] - 지수 인자(gamma)로 RGB 채널값을 늘린다.
* [[rgb.darker|Colors#wiki-rgb_darker]] - 지수 인자(gamma)로 RGB 채널값을 줄인다.
* [[rgb.hsl|Colors#wiki-rgb_hsl]] - RGB를 HSL로 변환한다.
* [[rgb.toString|Colors#wiki-rgb_toString]] - RGB 색상을 문자열로 변환한다.
* [[d3.hsl|Colors#wiki-d3_hsl]] - HSL 색공간의 색상을 지정한다.
* [[hsl.brighter|Colors#wiki-hsl_brighter]] - 지수 인자(gamma)로 명도를 늘린다.
* [[hsl.darker|Colors#wiki-hsl_darker]] - 지수 인자(gamma)로 명도를 줄인다.
* [[hsl.rgb|Colors#wiki-hsl_rgb]] - HSL를 RGB로 변환한다.
* [[hsl.toString|Colors#wiki-hsl_toString]] - HSL 색상을 문자열로 변환한다.
* [[d3.lab|Colors#wiki-d3_lab]] - specify  L\*a\*b\* 색공간의 색상을 지정한다.
* [[lab.brighter|Colors#wiki-lab_brighter]] - 지수 인자(gamma)로 명도를 늘린다.
* [[lab.darker|Colors#wiki-lab_darker]] - 지수 인자(gamma)로 명도를 줄인다.
* [[lab.rgb|Colors#wiki-lab_rgb]] - L\*a\*b\*를 RGB로 변환한다.
* [[lab.toString|Colors#wiki-lab_toString]] - L\*a\*b\* 색상을 문자열로 변환한다.
* [[d3.hcl|Colors#wiki-d3_hcl]] - HCL 색공간의 색상을 지정한다.
* [[hcl.brighter|Colors#wiki-hcl_brighter]] - 지수 인자(gamma)로 명도를 늘린다.
* [[hcl.darker|Colors#wiki-hcl_darker]] - 지수 인자(gamma)로 명도를 줄인다.
* [[hcl.rgb|Colors#wiki-hcl_rgb]] - HCL을 RGB로 변환한다.
* [[hcl.toString|Colors#wiki-hcl_toString]] - HCL 색상을 문자열로 변환한다.

### [[Namespaces]]

* [[d3.ns.prefix|Namespaces#wiki-prefix]] - 알려진 XML 네임스페이스를 접근하거나 확장한다.
* [[d3.ns.qualify|Namespaces#wiki-qualify]] - "xlink:href"같은 접두사 명을 승인한다.

### [[Internals]]

* [[d3.functor|Internals#wiki-functor]] - 상수를 반환하는 함수를 생성한다.
* [[d3.rebind|Internals#wiki-rebind]] - 상속된 getter/setter 메서드를 하위클래스로 다시 엮는다.
* [[d3.dispatch|Internals#wiki-d3_dispatch]] - 사용자 정의 이벤트 디스패처를 생성한다.
* [[dispatch.on|Internals#wiki-dispatch_on]] - 이벤트 리스너를 등록한다.
* [[dispatch|Internals#wiki-_dispatch]] - 등록된 리스너로 이벤트를 전달한다.


## [d3.scale (Scales)](Scales)

### [[Quantitative|Quantitative-Scales#quantitative]]
* [[d3.scale.linear|Quantitative-Scales#wiki-linear]] - 정량적 선형 스케일(축척)을 생성한다.
* [[linear|Quantitative-Scales#wiki-_linear]] - 주어진 정의역 값에 해당하는 치역 값을 반환한다.
* [[linear.invert|Quantitative-Scales#wiki-linear_invert]] - 주어진 치역 값에 해당하는 정의역 값을 반환한다.
* [[linear.domain|Quantitative-Scales#wiki-linear_domain]] - 스케일의 정의역을 지정하거나 가져온다.
* [[linear.range|Quantitative-Scales#wiki-linear_range]] - 스케일의 치역을 지정하거나 가져온다.
* [[linear.rangeRound|Quantitative-Scales#wiki-linear_rangeRound]] - 스케일의 치역을 지정하면서 가능할 경우 반올림한다.
* [[linear.interpolate|Quantitative-Scales#wiki-linear_interpolate]] - 스케일의 출력 인터폴레이터를 지정하거나 가져온다.
* [[linear.clamp|Quantitative-Scales#wiki-linear_clamp]] - 치역 범위을 한정하거나 하지 않는다.
* [[linear.nice|Quantitative-Scales#wiki-linear_nice]] - 스케일의 정의역을 보기좋은 숫자로 반올림 해서 확장한다.
* [[linear.ticks|Quantitative-Scales#wiki-linear_ticks]] - 도메인에서 대표적인 구분값들을 가져온다.
* [[linear.tickFormat|Quantitative-Scales#wiki-linear_tickFormat]] - 출력용 구분값을 위한 포매터를 가져온다.
* [[linear.copy|Quantitative-Scales#wiki-linear_copy]] - 존재하는 스케일에서 신규 스케일을 생성한다.
* [[d3.scale.sqrt|Quantitative-Scales#wiki-sqrt]] - construct a quantitative scale with a square root transform.
* [[d3.scale.pow|Quantitative-Scales#wiki-pow]] - construct a quantitative scale with an exponential transform.
* [[pow|Quantitative-Scales#wiki-_pow]] - get the range value corresponding to a given domain value.
* [[pow.invert|Quantitative-Scales#wiki-pow_invert]] - get the domain value corresponding to a given range value.
* [[pow.domain|Quantitative-Scales#wiki-pow_domain]] - get or set the scale's input domain.
* [[pow.range|Quantitative-Scales#wiki-pow_range]] - get or set the scale's output range.
* [[pow.rangeRound|Quantitative-Scales#wiki-pow_rangeRound]] - set the scale's output range, and enable rounding.
* [[pow.interpolate|Quantitative-Scales#wiki-pow_interpolate]] - get or set the scale's output interpolator.
* [[pow.clamp|Quantitative-Scales#wiki-pow_clamp]] - enable or disable clamping of the output range.
* [[pow.nice|Quantitative-Scales#wiki-pow_nice]] - extend the scale domain to nice round numbers.
* [[pow.ticks|Quantitative-Scales#wiki-pow_ticks]] - get representative values from the input domain.
* [[pow.tickFormat|Quantitative-Scales#wiki-pow_tickFormat]] - get a formatter for displaying tick values.
* [[pow.exponent|Quantitative-Scales#wiki-pow_exponent]] - get or set the exponent power.
* [[pow.copy|Quantitative-Scales#wiki-pow_copy]] - create a new scale from an existing scale.
* [[d3.scale.log|Quantitative-Scales#wiki-log]] - construct a quantitative scale with an logarithmic transform.
* [[log|Quantitative-Scales#wiki-_log]] - get the range value corresponding to a given domain value.
* [[log.invert|Quantitative-Scales#wiki-log_invert]] - get the domain value corresponding to a given range value.
* [[log.domain|Quantitative-Scales#wiki-log_domain]] - get or set the scale's input domain.
* [[log.range|Quantitative-Scales#wiki-log_range]] - get or set the scale's output range.
* [[log.rangeRound|Quantitative-Scales#wiki-log_rangeRound]] - set the scale's output range, and enable rounding.
* [[log.interpolate|Quantitative-Scales#wiki-log_interpolate]] - get or set the scale's output interpolator.
* [[log.clamp|Quantitative-Scales#wiki-log_clamp]] - enable or disable clamping of the output range.
* [[log.nice|Quantitative-Scales#wiki-log_nice]] - extend the scale domain to nice powers of ten.
* [[log.ticks|Quantitative-Scales#wiki-log_ticks]] - get representative values from the input domain.
* [[log.tickFormat|Quantitative-Scales#wiki-log_tickFormat]] - get a formatter for displaying tick values.
* [[log.copy|Quantitative-Scales#wiki-log_copy]] - create a new scale from an existing scale.
* [[d3.scale.quantize|Quantitative-Scales#wiki-quantize]] - construct a linear quantitative scale with a discrete output range.
* [[quantize|Quantitative-Scales#wiki-_quantize]] - get the range value corresponding to a given domain value.
* [[quantize.domain|Quantitative-Scales#wiki-quantize_domain]] - get or set the scale's input domain.
* [[quantize.range|Quantitative-Scales#wiki-quantize_range]] - get or set the scale's output range (as discrete values).
* [[quantize.copy|Quantitative-Scales#wiki-quantize_copy]] - create a new scale from an existing scale.
* [[d3.scale.threshold|Quantitative-Scales#wiki-threshold]] - construct a threshold scale with a discrete output range.
* [[threshold|Quantitative-Scales#wiki-_threshold]] - get the range value corresponding to a given domain value.
* [[threshold.domain|Quantitative-Scales#wiki-threshold_domain]] - get or set the scale's input domain.
* [[threshold.range|Quantitative-Scales#wiki-threshold_range]] - get or set the scale's output range (as discrete values).
* [[threshold.copy|Quantitative-Scales#wiki-threshold_copy]] - create a new scale from an existing scale.
* [[d3.scale.quantile|Quantitative-Scales#wiki-quantile]] - construct a quantitative scale mapping to quantiles.
* [[quantile|Quantitative-Scales#wiki-_quantile]] - get the range value corresponding to a given domain value.
* [[quantile.domain|Quantitative-Scales#wiki-quantile_domain]] - get or set the scale's input domain (as discrete values).
* [[quantile.range|Quantitative-Scales#wiki-quantile_range]] - get or set the scale's output range (as discrete values).
* [[quantile.quantiles|Quantitative-Scales#wiki-quantile_quantiles]] - get the scale's quantile bin thresholds.
* [[quantile.copy|Quantitative-Scales#wiki-quantile_copy]] - create a new scale from an existing scale.
* [[d3.scale.identity|Quantitative-Scales#wiki-identity]] - construct a linear identity scale.
* [[identity|Quantitative-Scales#wiki-_identity]] - the identity function.
* [[identity.invert|Quantitative-Scales#wiki-_identity]] - equivalent to identity; the identity function.
* [[identity.domain|Quantitative-Scales#wiki-identity_domain]] - get or set the scale's domain and range.
* [[identity.range|Quantitative-Scales#wiki-identity_domain]] - equivalent to identity.domain.
* [[identity.ticks|Quantitative-Scales#wiki-identity_ticks]] - get representative values from the domain.
* [[identity.tickFormat|Quantitative-Scales#wiki-identity_tickFormat]] - get a formatter for displaying tick values.
* [[identity.copy|Quantitative-Scales#wiki-identity_copy]] - create a new scale from an existing scale.

### [[Ordinal|Ordinal-Scales#ordinal]]
* [[d3.scale.category10|Ordinal-Scales#category10]] - 10개의 색상 카테고리로 순차 스케일 생성.
* [[d3.scale.category20|Ordinal-Scales#category20]] - 20개의 색상 카테고리로 순차 스케일 생성.
* [[d3.scale.category20b|Ordinal-Scales#category20b]] - 20개의 색상 카테고리로 순차 스케일 생성.
* [[d3.scale.category20c|Ordinal-Scales#category20c]] - 20개의 색상 카테고리로 순차 스케일 생성.

## [d3.svg (SVG)](SVG)

### [[Shapes|SVG-Shapes]]
* [[d3.svg.line|SVG-Shapes#line]] - 라인 제네레이터를 새로 생성.
* [[line|SVG-Shapes#_line]] - 라인 차트 같은 구분된 선형 곡선(꺾은선. piecewise linear curve)을 생성한다.
* [[line.x|SVG-Shapes#line_x]] - x-좌표 접근자 get or set
* [[line.y|SVG-Shapes#line_y]] - y-좌표 접근자 get or set
* [[d3.svg.area|SVG-Shapes#area]] - 영역(area) 제네레이터를 새로 생성한다.
* [[area|SVG-Shapes#_area]] - 영역 차트 같은 꺽은선 영역(piecewise linear area)을 생성한다.
* [[area.x|SVG-Shapes#area_x]] -  x 좌표 접근자 get or set
* [[area.x0|SVG-Shapes#area_x0]] - x0 좌표 (기준선) 접근자  get or set
* [[area.x1|SVG-Shapes#area_x1]] - x1 좌표 (탑라인) 접근자 get or set
* [[area.y|SVG-Shapes#area_y]] - y 좌표 접근자  get or set
* [[area.y0|SVG-Shapes#area_y0]] - y0 좌표 (기준선) 접근자  get or set
* [[area.y1|SVG-Shapes#area_y1]] - y1 좌표 (탑라인) 접근자 get or set
* d3.svg.arc - create a new arc generator.
* [[arc.innerRadius|SVG-Shapes#arc_innerRadius]] - 도너츠 모양을 만들 때 안쪽의 반지름. get or set the inner radius accessor.
* [[arc.outerRadius|SVG-Shapes#arc_outerRadius]] - 호의 크기를 결정함. get or set the outer radius accessor.
* [[arc.startAngle|SVG-Shapes#arc_startAngle]] - 호의 시작 각도. get or set the start angle accessor.
* [[arc.endAngle|SVG-Shapes#arc_endAngle]] - 호의 끝점 각도. get or set the end angle accessor.
* [[arc.centroid|SVG-Shapes#arc_centroid]] - 호의 중심을 계산한다.

### [[Axes|SVG-Axes]]
* [[d3.svg.axis|SVG-Axes#axis]] - 축(axis) 제네레이터를 새로 만든다.
* [[axis|SVG-Axes#_axis]] - 주어진 selection이나 transition을 위해서 축을 갱신하거나 생성한다.
* [[axis.scale|SVG-Axes#scale]] - 축 스케일을 get or set.
* [[axis.orient|SVG-Axes#orient]] - 축 위치 get or set.
* [[axis.tickSubdivide|SVG-Axes#tickSubdivide]] - 균등한 세부 구분자(옵션)
* [[axis.tickSize|SVG-Axes#tickSize]] - 주 구분자, 하위 구분자, 종료 구분자 크기 지정.

### [[Controls|SVG-Controls]]


## [d3.time (Time)](Time)

### [[Time Formatting]]

### [[Time Scales]]

### [[Time Intervals]]


## [d3.layout (Layouts)](Layouts)

### [[Bundle|Bundle-Layout]]

### [[Chord|Chord-Layout]]

### [[Cluster|Cluster-Layout]]

### [[Force|Force-Layout]]

### [[Hierarchy|Hierarchy-Layout]]

### [[Histogram|Histogram-Layout]]

### [[Pack|Pack-Layout]]

### [[Partition|Partition-Layout]]

### [[Pie|Pie-Layout]]
* [[d3.layout.pie|Pie-Layout#pie]] - construct a new default pie layout.

### [[Stack|Stack-Layout]]

### [[Tree|Tree-Layout]]

### [[Treemap|Treemap-Layout]]


## [d3.geo (Geography)](Geo)

### [[Paths|Geo-Paths]]
* [[d3.geo.path|Geo-Paths#path]] - 지도 경로 제네레이터를 새로 생성한다.
* [[path.projection|Geo-Paths#projection]] - 지도 투영법을 get or set.

### [[Projections|Geo-Projections]]
* [[d3.geo.albers|Geo-Projections#albers]] - Albers 등적 원추 투영(Albers equal-area conic projection)을 새로 생성한다.
* [[albers.origin|Geo-Projections#albers_origin]] - 투영법의 origin get or set
* [[albers.parallels|Geo-Projections#albers_parallels]] - 투영법의 두개의 기준 paralles를 get or set
* [[albers.scale|Geo-Projections#albers_scale]] - 투영도 스케일 값을 get or set
* [[d3.geo.albersUsa|Geo-Projections#albersUsa]] - construct a new composite Albers projection for the United States.


## [d3.geom (Geometry)](Geometry)

### [[Voronoi|Voronoi-Geom]]

### [[Quadtree|Quadtree-Geom]]

### [[Polygon|Polygon-Geom]]

### [[Hull|Hull-Geom]]

### [[Contour|Contour-Geom]]


## [[d3.behavior (Behaviors)|Behaviors]]

### [[Drag|Drag-Behavior]]

### [[Zoom|Zoom-Behavior]]