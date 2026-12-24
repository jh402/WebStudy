[WebStudy](../README.md)

# HTML
HyperText Markup Language의 약자

## 용어
- 요소: 페이지를 구성하는 각 부품(자바스크립트에서 객체라고도 함)
- 태그: 요소의 시작과 끝을 알리는 문법 기호

- 속성: 태그에 추가 정보를 부여할 때 사용하는 것
```html
<h1 class="title">Hello HTML</h1>
```

## 주석
```html
<!-- 주석 사용 -->
```

## HTML5 페이지 구조
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Hello HTML5</title>
</head>
<body>

</body>
</html>
```
`<!DOCTYPE html>` : 웹 브라우저에 HTML5 문서라는 것을 알리기 위해 첫 행에 사용

`<html>` : 모든 태그는 html 태그 내부에 작성

`<head>` : body 태그에 필요한 스타일시트와 자바스크립트 제공

`<meta charset="UTF-8">` : UTF-8로 인코딩

`<title>` : 브라우저에 표시하는 제목

`<body>` : 사용자에게 실제로 보이는 부분을 작성하는 곳


**head 태그에 넣을 수 있는 태그**
|태그|설명|
|---|---|
|meta|웹 페이지에 추가 전달|
|title|페이지 제목 지정|
|script|스크립트 추가|
|link|다른 파일 추가|
|style|스타일시트 추가|
|base|기본 경로 지정|

## 오류와 검증
웹 브라우저의 검사 기능을 이용하여 디버그 가능

### 방법
- 마우스 우클릭 - 검사
- 키보드 F12 버튼 누르기
- 키보드 Ctrl+Shift+I 버튼 누르기

### 검사 탭
- Elements 탭에서 HTML 페이지의 계층 구조와 각 태그에 적용된 스타일 확인 가능
- Consol 탭에서 오류를 확인하거나 자바스크립트 코드를 추가로 입려할 때 사용
