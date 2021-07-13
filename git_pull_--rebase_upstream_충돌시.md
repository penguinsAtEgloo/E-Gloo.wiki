- #### 만약 오류가 발생하게 되면 🚨

     - 예시 사진입니다.
       ![image](https://user-images.githubusercontent.com/70404643/114736727-4e9a2900-9d81-11eb-98d5-f2c255c33649.png)

       이런 모습의 오류를 볼 수 있습니다.
       해석해보면 feature-71 branch에서 commit 을 3개를 날렸는데 그 중 2개가 다른 사람과 충돌이 발생했다.

     - 이때 해결할 방법은 이 상태를 그대로 두고, 작업하던 파일로 이동합니다.

     - 이후 작업파일에 보면 충돌날 지점에 오류메세지가 뜨면서 

       - 다른 사람이 작업한 내용
       - 내가 작업한 내용

       이렇게 두개의 코드가 나타날 것입니다.

       이때 두 코드를 참고해서 해당 로직을 수정한 후 작업을 진행하면 됩니다.

     - 작업 수행이 끝난 다음 모든 충돌 오류를 해결하고 나면

     - ```bash
       git add *
       ```

     - ```bash
       // 다시 다른 사람과 코드가 중복 되었는지 확인합니다. 
       git rebase --continue
       ```

5. ![image](https://user-images.githubusercontent.com/70404643/114737526-134c2a00-9d82-11eb-92c4-0e6542af74a5.png)

   - 이후 해당 feature branch를 타겟으로 push를 날립니다.