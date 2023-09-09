# 🏕️ Campers

## 🔍 서비스 설명

Campers는 캠핑에 대한 사용자들의 기록(캠핑장 위치, 글, 사진)을 보면서 후기를 한눈에 볼 수 있습니다.

## 📝 기획 배경

캠핑에 대해서 자신의 경험을 공유할 수 있음과 동시에, 누구나 쉽게 이용 가능할 수 있는 심플한 앱을 구상하였습니다. 소셜 네트워크의 가장 중요한 니즈인 직관적이고 편의성 높은 공유 방식에 대해서 고민하였으며, 이로 인한 정보공유, 커뮤니티 형성으로 캠핑 문화의 증진을 목표로 하였습니다.

## 🚀 타겟층

- 캠핑에 관심이 많은 사람
- 캠핑에 대해 소통하고 싶은 사람

## 와이어 프레임

https://www.figma.com/embed?embed_host=notion&url=https%3A%2F%2Fwww.figma.com%2Ffile%2FbKmPAtvYoL7Sy2O8L8Trqi%2F%EC%BA%A0%ED%95%91%EC%BA%A0%ED%95%91%3Ftype%3Ddesign%26node-id%3D0-1%26mode%3Ddesign%26t%3D0f0uB6oGWnV8Adm3-0

## 라우터 구조

```jsx
/ -> homePage

/search -> searchPage
	/search?title=~
	/searcg?fullname=~

/join -> signUpPage
/create -> posterSignUpPage

/poster/:id -> posterDetailPage

/my -> myPage
	/my/:id -> myPage(특정유저)

/user -> userPage
	/user/followers -> 팔로우 목록
	/user/following -> 팔로잉 목록
	/user/chat -> 전체 채팅 목록

/chat/:id -> 특정 채팅 페이지
/map -> 맵 페이지
```

## 초기 파일 구조

```bash
src
│
├── pages
│   ├── MainPage
│   ├── LoginPage
│   ├── SignUpPage
│   ├── SearchPage
│   ├── CreatePostPage
│   ├── UserProfilePage
│   ├── UserListPage
│   ├── UserEditPage
│   ├── ChatListPage
│   └── ChatPage
├── components
|    │
|    ├── Common
|    │     ├─ Header
|    │     ├─ Nav
|    │     ├─ Text
|    │     ├─ Icon
|    │     ├─ Image
|    │     ├─ Bar
|    │     ├─ Space
|    │     ├─ Input
|    │     ├─ Form
|    |     └─ Box
|    |     └─ List
|    |
|    |-- Post
|    |    |-- PostList
|    |    |-- PostCard
|    |    |-- PostSearch
|    |    |-- PostDetail
|    |-- User
|    |    |-- UserList
|    |    |-- UserCard
|    |-- Chat
|         |-- ChatList
|         |-- ChatView
├── apis
├── constants
├── types
├── router
└-- hooks
```

## 기술 스택

- react
- react-router
- @tanstack-query
- react-hook-form
- typescript
- chakra ui
    - @chakra-ui/react
- emotion
    - @emotion/react
    - @emotion/styled
- framer-motion
- axios
- husky
- lint-staged
- commitlint
    - @commitlint/cli
    - @commitlint/config-conventional
- eslint
- prettier

