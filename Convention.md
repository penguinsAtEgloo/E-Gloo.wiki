## Git Convention🤙


- ### **commit**

  - **commit convention** : **(#이슈 번호) 상세설명**
    - 상세설명은 최대한 상세하게 설명을 적는것을 원칙으로 한다.
    - 상세설명은 영문, 한글 모두 가능하다.
  - **기능분류**
    - feature : 기능 추가
    - fix : 버그 수정
    - docs : 문서 편집
    - refactor : 리팩토링
    - test : 테스트
    - chore : 그 외

- ### **branch**

  - 기존의 git flow 방식을 유지

    - #### master 🌈

      - 프로젝트 진행상 변화가 있을 때 (단계별 기능 구현이 종료된 시점), **0.x버전으로 업데이트** 예정
      - 자율 프로젝트 종료시 1.0.0 버전으로 배포를 최종 목표로함.

    - #### hotfix 🚨

      - master branch 배포 이후, 긴급한 기능 수정에 있어서 작업 할 경우 사용.
      - 생성 : **hofix/타입/기능**

    - #### Release🔥

      - Develop branch에서 진행된 부분 중 master branch로 올라갈 기능을 정리하여 merge를 하기위한 도구.
      - QA를 진행하는 단계로 PM과 상의하는 branch입니다.

    - #### **develop**🔥

      - 개발 서버를 중심으로 개발이 진행되는 branch이다.
      - 상시로 개발서버에서 테스트를 진행할 수 있는 branch로 PR마다 개발서버로 배포된다.
      - 다양한 기능들을 추가하는 branch로 개발서버의 중심 역할을 한다.

    - #### feature branch ⭐

      - 생성 : **feature/타입/branch상세 기능 설명**

      - Ex) chore/BE/backend_configuration

        - 타입 : **FE or BE**
        - 기능 : FE는 Page 단위로, BE는 기능별로 영문로 작성
        - 상세 설명은 해당 branch에 commit을 기준으로 진행한다.
        - feature branch의 경우 해당 기능을 소멸하면 삭제를 원칙으로 한다.
        - feature branch는 **commit 단위**로 생성하고 관리한다.

        

- ## Develop Convention 🤙

  1. 최초 github의 issues로 이동하여 이슈를 등록한다.

     1. ![image](https://user-images.githubusercontent.com/70404643/125055770-8562af80-e0e2-11eb-805c-8e9cd668650f.png)
        - title 은 [타입] 대표설명
        - Assignees 는 담당자를 지정하여 진행
        - Labels는 backend, frontend를 기준으로 추가하며 필요에 따라 추가할 수 있다.
        - Project는 해당 이슈가 포함되는 Project를 추가한다.
        - Mileston은 해당 이슈가 포함되는 Milestone을 추가한다.
        - **이슈 등록은 Sprint가 시작되기 전 미리 등록하는것을 권장한다**.

  2. git pull --rebase upstream develop 을 입력하여 최신 파일을 local git으로 가져온다.

  3. 이슈등록 이후 해당 이슈와 관련된 feature branch를 생성한다. Feature branch의 convention은 위의 설명을 따른다.

  4. 해당 git branch로 이동하여 개발을 진행한다.

  5. 개발 진행 후 git commit message는 위의 convention에 따라 작성한다.

  6. Git commit  이후 git push를 진행하기 전, git 충돌을 방지하고 head를 최신으로 가져오기 위해

     - git pull --rebase upstream develop

     명령어를 수행한다.

     - [충돌 발생 시 대처 요령](./git_pull_--rebase_upstream_충돌시)

  7. 여러개의 commit이 있을 경우 squash한다.

     - git rebase -i HEAD~2 (2개일 경우) 참고(https://meetup.toast.com/posts/39)

  8. 이후 git push origin [feaure branch name] 을 입력한다.

  9. github web으로 이동한 후 , PR의 타겟을 확인(local feature branch에서 타겟 branch가 develop가 맞는지 확인 )

  10. 이후 상세한 설명을 마크다운 형식으로 작성한다.

     - 이슈에 대한 상세 설명을 작성할 시, **(#이슈번호)**를 설명에 적어준다.

  11. PR을 마무리하기 전,

      - ![image](https://user-images.githubusercontent.com/70404643/125057557-53eae380-e0e4-11eb-8c1e-2292d16174cd.png)
      - 위의 내용들을 확인하여 PR을 신청한다.