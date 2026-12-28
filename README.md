# GitHub 연말 리캡

GitHub 아이디를 넣으면 한 해를 돌아보는 연말 리캡입니다. 프로필 사진, 대표 저장소의 실제 화면, 올해 처음과 마지막으로 쓴 코드, 퀴즈, 가장 뜨거웠던 하루, 시상식, 개발자 유형을 카드로 보여주고 이미지로 저장할 수 있습니다.

- 공개 저장소 기록만 사용하고, 브라우저가 GitHub API와 저장소 README를 직접 읽습니다. 저장소 화면은 README에 넣은 첫 스크린샷을 씁니다. 따로 수집하는 정보는 없습니다.
- 주소 뒤에 `#아이디`를 붙이면 그 사람의 리캡이 바로 열립니다.
- `share/아이디`로 들어가면 마지막 카드만 볼 수 있습니다. 없는 주소를 받는 `404.html`이 `index.html`로 넘겨주는 방식입니다.
- 한국어와 영어를 지원합니다. 브라우저 언어를 따르고, 버튼이나 `?lang=ko`, `?lang=en`으로 바꿀 수 있습니다. 언어를 더하려면 `index.html`의 `I18N`에 한 벌을 추가하면 됩니다.
- 로그인 없는 검색 한도 때문에 같은 네트워크에서는 1분에 한 명 정도 볼 수 있습니다.
- 커밋이 약 800개를 넘으면 저장소별 커밋 목록까지 읽어 약 4,000개까지 한 해 전체를 봅니다. 이 조회는 같은 네트워크에서 1시간에 한 번 정도 가능하고, 한도를 넘거나 커밋이 더 많으면 최근 500개로 만듭니다. 읽은 결과는 그 브라우저에만 1시간 저장합니다.

빌드 없이 `index.html`과 `404.html`만으로 동작합니다.

## English

A calm year-in-review for GitHub. Enter a username to see your profile picture, a real screenshot of your main repository, your first and last code of the year, quizzes, the busiest day replayed, small awards and a developer type, then save it as an image.

- Uses public activity only. The browser reads the GitHub API and repository READMEs directly and nothing is collected.
- Add `#username` to the address to open that person's recap.
- `share/username` shows just the final card. `404.html` hands that address over to `index.html`.
- Unauthenticated search limits allow about one recap per minute on the same network.
- Above roughly 800 commits it also reads per-repository commit lists, covering about 4,000 commits. That works about once an hour per network; past the limit it uses the latest 500 commits. Results are kept in that browser only, for an hour.
