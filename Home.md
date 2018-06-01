# 학습내용

### JDK 관련
- JDK는 JER을 포함하며, 더 많은 기능을 가지고 있음 
- JDK EE는 웹 어플리케이션 개발과 관련된 기능을 가지고 있음(더 묵직)

### Github관련 (eclipse에서 github에 올라갈 저장소 만들고 github의 저장소와 연결하는과정)
- 참고로 github과 관련된 작업은 대부분 프로젝트를 우클릭 - Team 메뉴서 대부분 해결함

1. Github에 저장소 만들기

2. (eclipse) 프로젝트 위에 커서 올린 뒤 오른쪽 클릭 - Team - Share project - "Use or create repository in parent folder of project" 체크 - 원하는 프로젝트 클릭 - 아래의 "Create Repository" 클릭 - Finish

> 아래는 구현한 helloworld 소스코드를 eclipse 내에서 만든 저장소에 추가하는 과정

3. 프로젝트 우클릭 - Team - Add to Index

> commit : local pc의 저장소에 변경된 내용을 반영하는 과정 / local의 저장소에 소스코드를 저장하는 과정
4. 프로젝트 우클릭 - Team - Commit

5. 아래의 Master 창에서 오른쪽에 있는 "Commit Message"에 "initial commit"이라 입력 후  commit을 클릭한다.

> 아래의 과정은 Local에 저장해 놓은 소스코드를 Github에 올리겠다는 설정

> Push라는 명령어 -> eclipse에서 만든 저장소를 Github과 같은 외부 저장소에 올리겠다는 뜻
6. 프로젝트 우클릭 - Team - Push Branch 'master' - Remote name을 "origin" / URL에 내 GIthub 저장소 주소 넣기 (https://github.com/RalRal/hello-world) / Authentication 에 내 github 아이디와 비밀번호 넣기

7. 이후에 eclipse서 내용 변경한걸 Github에 반영하려면 프로젝트 우클릭 - Team - commit을 이용하는 방법이 있으나 다른 방법도 존재

8. 5번에서 나온 Master창이 떠있으면 Unstaged Changes에 있는 프로젝트를 마우스로 끌어서(드래그앤드랍) Staged Change로 넣고 / commit massage에 내용을 쓴 뒤 commit and push를 누르면 된다.

> commit -> local 저장소의 내용 반영하는 과정 / push -> 원격(remote) 저장소에 변경된 내용을 반영하는 과정


11분까지 봤음


