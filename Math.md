> [Wiki](Home) ▸ [[API Reference]] ▸ [[Core]] ▸ **Math**

## Pseudorandom Number Generation

<a name="d3_random_normal" href="#wiki-d3_random_normal">#</a> d3.random.<b>normal</b>([<i>mean</i>, [<i>deviation</i>]])

정규분포에서 난수를 생성하는 함수를 반환한다. 생성될 유사난수(pseudorandom numbers) 값은 평균값 *mean* 에서 표준편차가 *deviation* 인 값이다. *deviation* 인자가 없으면 1.0이 기본값이고, *mean* 인자가 없으면 0.0이 기본값이다. 

## 2D Transforms

<a name="d3_transform" href="#wiki-d3_transform">#</a> d3.<b>transform</b>(<i>string</i>)

SVG의 [transform attribute](http://www.w3.org/TR/SVG/coords.html#TransformAttribute)에 정의된 것 처럼. 주어진 2D 아핀변환 문자열 *string* 을 파싱한다. 그리고 나서 그 변환은  translate, rotate, x-skew, scale의 표준형태로 분해된다. CSS에 이 과정이 표준화 되어있으니 [matrix decomposition for animation](http://www.w3.org/TR/css3-2d-transforms/#matrix-decomposition)를 참고하라. 


<a name="transform_rotate" href="#wiki-transform_rotate">#</a> transform.<b>rotate</b>

변환의 회전 각도 θ를 반환한다. 단위는 도(degrees)다. 

<a name="transform_translate" href="#wiki-transform_translate">#</a> transform.<b>translate</b>

변환의 이동 [dx, dy]을 반환한다. 지역 좌표로 원수가 두개인 배열이다. (보통은 단위가 픽셀이다.)

<a name="transform_skew" href="#wiki-transform_skew">#</a> transform.<b>skew</b>

변환의 x축 비틀림(x-skew) φ를 반환한다. 단위는 도(degrees)다. 

<a name="transform_scale" href="#wiki-transform_scale">#</a> transform.<b>scale</b>

변환의 척도(scale) [kx, ky]를 반환한다. 원소가 두개인 배열이다. 

<a name="transform_toString" href="#wiki-transform_toString">#</a> transform.<b>toString</b>

변환 표현 문자열을 "translate(dx,dy)rotate(θ)skewX(φ)scale(kx,ky)"같은 형태로 반환한다. 