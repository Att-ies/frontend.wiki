- **하나의 Pull Request**는 **하나의 Issue**를 담당한다.
- Pull Request 등록 전 다음 항목을 **반드시** 체크한다.
  - Reviewers
  - Assignees
  - Development
- 제목은 담당하는 이슈와 동일하게 작성한다.
- 내용은 이슈와 동일하므로 생략한다.
- 한명 이상의 리뷰어가 확인하면, **Squash and Merge** 방식으로 병합한다.
  - 병합 커밋 메세지는 `type: 이슈명 (#이슈 번호)`이다.
  - [Commit Convention 참고](https://github.com/Att-ies/frontend/wiki/Commit-Convention)
- Pull Request 완료 후 관련 브랜치는 삭제한다.

Pull Request은 아래 Template 기반으로 작성한다.
```
## 🧑‍💻 PR 내용

수정/추가한 내용을 적어주세요.

## 📸 스크린샷

스크린샷을 첨부해주세요.
```