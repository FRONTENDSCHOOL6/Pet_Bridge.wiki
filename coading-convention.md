<br>
<img src= https://github.com/FRONTENDSCHOOL6/Pet_Bridge/assets/115642699/60ab68eb-81bd-4db6-838f-8991d266d952 >

# 🐶<span style="color: #F6B556">Pet_Bridge</span>  Coding Convention🐶
## 네이밍
- 기본적으로 모든 네이밍에는 줄임말을 사용하지 않고, 직관적으로 알아볼수 있도록 `Pascal Case`로 작성합니다. 그 외파일(html, css, js)는 `Camel Case`로 작성한다.
---
## 📁src 파일 네이밍📁
- 폴더의 이름은 모두 소문자로 작성합니다.
- `Component` 소스파일은 `Pascal Case`로 작성합니다.
---
## 🎨이미지 | 아이콘 네이밍🎨
- `이름_구역_상태`로 작성합니다. (상태가 존재하지 않는 경우에는 생략가능)
- `아이콘_icon`으로 작성합니다. (파일 형식은 `.svg`로 통일)
---
## 💾내보내기💾
- `Export default`는 최하단에 작성합니다.
- 하나의 파일에서 하나만 내보내지는 경우에만 `기본 내보내기(export default)`를 사용합니다.

---

## Function ༼ つ ◕_◕ ༽つ
- `Event Handler`의 이름은 `handle~`로 시작합니다.
- `check~` 확인하고 불린값을 반환할 경우
- `show~` 출력할때 
---
## 🥊Hook🥊
- `useState` `Hook`을 사용할 때는, `set함수`의 이름은 `set~`으로 시작합니다.
```
[상태, set상태] = useState(초깃값);
```

