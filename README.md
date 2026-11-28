# 🍳 Chef's Studio

HTML과 CSS를 활용하여 다양한 쿠킹 클래스를 소개하는 웹사이트를 제작한 웹 퍼블리싱 실습 프로젝트입니다.

요리 클래스의 이미지와 국가, 클래스 소개, 가격 정보를 카드 형태로 구성하고, Font Awesome 아이콘과 반응형 레이아웃을 활용해 쿠킹 클래스 플랫폼의 화면을 구현했습니다.

## 📌 Tech Stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Font Awesome](https://img.shields.io/badge/Font%20Awesome-528DD7?style=flat&logo=fontawesome&logoColor=white)

## 🖥️ Main Features

### 1. Header & Navigation

- 로고와 쿠킹 클래스, 소개, 로그인 메뉴 구성
- 검색 아이콘 및 햄버거 메뉴 UI
- Font Awesome을 활용한 아이콘 표시

### 2. Intro Section

- 쿠킹 클래스 소개 문구와 안내 영역
- 필터 아이콘과 버튼 구성

### 3. Cooking Class Cards

- 쿠킹 클래스 정보를 카드 형태로 구성
- 클래스 이미지와 국가 정보 표시
- 클래스 소개 및 가격 정보 제공
- 여러 개의 클래스를 목록 형태로 배치

### 4. Responsive Layout

- `main.css`와 `responsive.css`를 분리하여 스타일 관리
- 화면 크기에 따라 레이아웃을 조정할 수 있도록 구성

## 📁 Project Structure

```text
chef-s_studio/
├── css/
│   ├── main.css
│   └── responsive.css
├── images/
│   ├── 쿠킹 클래스 이미지
│   ├── 국가별 국기 이미지
│   └── 아이콘 및 파비콘
├── javascript/
│   └── main.js
├── index.html
└── README.md
```

## 🎯 Goal

HTML을 활용해 웹 페이지의 구조를 설계하고, CSS로 콘텐츠를 카드 형태로 배치하며 웹 퍼블리싱의 기초를 익히는 것을 목표로 합니다.

아이콘, 이미지, 반응형 스타일 등 다양한 요소를 활용해 실제 서비스와 유사한 화면을 구성하고, 파일을 기능별로 나누어 관리하는 방법도 함께 연습하고자 합니다.

## 📝 Notes

쿠킹 클래스 소개 페이지를 주제로 HTML 구조를 작성하고, CSS 파일을 분리하여 스타일을 적용했습니다.

현재 제공된 코드에서는 검색, 필터, 햄버거 메뉴의 화면 요소를 확인할 수 있으며, 실제 동작 여부는 JavaScript 구현을 확인해야 합니다.
