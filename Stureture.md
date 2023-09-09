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

