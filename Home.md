Welcome to the react-blog wiki!

1. Icon 공통 컴포넌트 ✅
2. 게시글 생성 시 img 추가 ✅
3. 이미지 최적화(webp 및 용량 압축/resize)
4. form input 디바운스 추가




이슈
1. 로그인 후 새로고침 시 login page가 보였다가 main으로 가지는 이슈 발생 <br>
  a. init이라는 state를 생성 후 상태에 따라 Loading 컴포넌트 보여주는 것으로 해결
2. post 생성 시 이미지도 같이 추가하고 싶은 상황 발생<br>
  a. firebase의 storage를 이용할까 고민했지만 단순히 url만 필요하기 때문에 cloudinary로 이미지를 업로드 한 후에 firestore에 imgUrl을 넣어 post 생성하는 방식으로 해결
3. 썸네일 이미지 한장이 아닌 여러 이미지를 넣고 싶었지만 cloudinary는 마지막 사진 한장만 업로드 하는 상황 발생 및 업로드 수가 많을 경우에 오랜 시간이 걸리는 이슈발생<br>
  a. (코드 첨부) 각각 하나씩 이미지를 업로드 후(직렬로) 값들을 responseUrls이라는 배열에 담아서 firestore에 등록시 값을 담아서 해결<br>
  b. 하나씩 이미지가 업로드 되고 나면 imgList의 총길이와, 반복문의 index를 이용해 progress를 구해 progressbar를 구현해 사용자가 이미지 업로드시 화면이 멈추는 UX를 개선

4. 캐러셀을 공통 컴포넌트로 구현해 메인에서 사용할 것과 등록시 사용할 미리보기 이슈 발생<br>
  a. File type과 fireStore에서 받아온 sting 타입 두가지를 지정해주고 img 태그의 src에는 type이 string이면 url을, file이면 URL.createObjectURL(img)를 이용해 file 객체를 미리보기 할 수 있게 구현.<br>
  b. 메인에서는 일정 시간이 지나면 다음 img로 넘어갈 수 있게 setInterval을 이용해 자동으로 넘기고 있지만, 등록시에는 오히려 UX를 망친다고 생각해 auto라는 props를 전달함으로써 분기처리.

