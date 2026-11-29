# 썸네일 갤러리 (최신순 자동 정렬)

## 처음 한 번만 하는 설정
1. GitHub에서 **New repository** → 이름 입력(예: portfolio) → **Public** → Create
2. **Add file → Upload files**로 `index.html`과 `thumbs` 폴더를 끌어다 놓고 Commit
3. **Add file → Create new file**에서 파일 이름칸에 `.github/workflows/gallery.yml`을 입력하고(슬래시를 치면 폴더가 만들어져요), 이 폴더의 `gallery.yml` 내용을 붙여넣어 Commit
4. **Settings → Pages**에서 Source를 *Deploy from a branch*, Branch를 `main` / `(root)`로 저장
5. **Settings → Actions → General → Workflow permissions**가 *Read and write*가 아니면 바꿔서 저장
6. 주소는 `https://내GitHub아이디.github.io/저장소이름/`

## 새 썸네일 올리는 방법
`thumbs/카테고리이름/` 폴더에 이미지를 Upload files로 올리고 Commit.
1~2분 뒤 갤러리 맨 앞에 나타나요. 카테고리 이름은 폴더 이름이에요(새 폴더 = 새 탭).
여러 장을 한 번에 올릴 땐 파일명 앞에 날짜(`20261128_게임.png`)를 붙이면 순서가 맞아요.
이미지는 WebP, 가로 1200px 정도로 줄여서 올리면 빨라요.

## 아트머그 상세설명에 넣기 (iframe)
```html
<iframe id="gal" src="https://내GitHub아이디.github.io/저장소이름/" allow="clipboard-write" style="width:100%;height:1200px;border:0" loading="lazy"></iframe>
<script>
addEventListener("message",function(e){
  var f=document.getElementById("gal");
  if(e.origin===new URL(f.src).origin&&e.data&&e.data.type==="gallery-height"){f.style.height=e.data.h+"px"}
});
</script>
```
스크립트가 막히면 height 값을 직접 정해두면 돼요. 아트머그 편집기가 iframe을 허용하는지는 직접 넣어서 확인해보세요.

## 가격과 일정 바꾸기 (config.json)
가격 계산기와 작업 일정 캘린더는 `config.json` 한 파일로 바뀌어요. GitHub에서 `config.json`을 열고 연필 아이콘(Edit)을 눌러 고친 뒤 Commit하면 1~2분 뒤 반영돼요.
- `artist`: 견적 문구 맨 위에 들어가는 이름
- `contactUrl`: 문의 링크(아트머그 문의 주소 등). 비워두면 "문의하기" 버튼이 숨겨져요
- `price.categories`: 카테고리별로 `base`(하나만 고르는 기본 구성)와 `add`(여러 개 고르는 추가 옵션). 금액은 숫자만 적어요
- `schedule.start`: 작업을 시작할 수 있는 첫 날(`"2026-12-03"` 형식). 이전 날짜는 "작업 중"으로 보여요
- `schedule.weekOff`: 쉬는 요일(0=일요일 ~ 6=토요일)
- `schedule.off`: 따로 쉬는 날짜 목록, `schedule.open`: 쉬는 요일이어도 여는 날짜 목록
쉼표와 따옴표를 빠뜨리면 목록을 읽지 못해서 두 섹션이 사라져요. 고친 뒤 안 보이면 쉼표와 따옴표부터 확인하세요.
견적 복사가 아트머그 안에서 되려면 위 iframe에 `allow="clipboard-write"`가 꼭 있어야 해요. 막히면 견적 글이 칸에 나타나서 직접 복사할 수 있어요.

## 디자인(색·배치) 바꾸기
세 가지 방법이 있고, 모두 같은 설정(`theme`)을 써요.

**1. 디자인 스튜디오 (가장 쉬움)**
압축을 푼 폴더에서 `studio.html`을 더블클릭하면 브라우저에서 열려요(인터넷 연결 필요 없음). 프리셋(클린 · 팝 · 쇼케이스)을 고르고 색, 모서리, 선 굵기, 카드 모양, 탭 모양, 배치(격자 · 가로 슬라이드 · 벽돌), 이미지 비율을 바꾸면 오른쪽 미리보기에 바로 반영돼요. 마음에 들면 아래 "설정 복사"를 눌러 `config.json`의 `"theme"` 자리에 붙여넣고 Commit하세요.

**2. config.json의 `theme`을 직접 고치기**
```json
"theme": { "preset": "pop", "accent": "#00AA66", "layout": "masonry" }
```
`preset`을 기준으로 두고 바꾸고 싶은 항목만 적으면 돼요. 쓸 수 있는 항목:
- 색: `bg`(배경) `panel`(카드·패널) `ink`(글자) `mute`(보조 글자) `line`(선) `accent`(포인트) `active`(선택된 탭·버튼) `onActive`(선택된 글자)
- 모양: `radius`(모서리 px) `border`(선 굵기 px) `cards`(`flat` | `sticker` | `shadow`) `tabs`(`underline` | `pill`)
- 배치: `layout`(`grid` | `strip` | `masonry`) `ratio`(`16/9` | `4/3` | `1/1` | `3/4` | `auto`)
- 작품 뒤 상자: `stage`(색 또는 `transparent`) `stagePad`(안쪽 여백 px)
- 글꼴: `font`(예: `"Gowun Dodum", sans-serif`)와 `fontUrl`(글꼴 CSS 주소, https만)
- 문구: `title`, `sub`(맨 위 제목과 설명)

**3. 코드로 새 프리셋 만들기**
`index.html`의 `PRESETS` 안에 한 줄을 복사해서 이름과 값을 바꾸면 새 프리셋이 돼요. 스튜디오에도 자동으로 버튼이 생겨요. 크롬에서 `F12`를 눌러 `:root`의 색 변수를 바꿔보며 실시간으로 확인한 뒤 그 값을 옮겨 적는 방법도 편해요.

**AI에게 맡길 때 쓰는 문구 예시**
"이 config.json의 theme을 파스텔 보라 계열 + 둥근 알약 탭 + 가로 슬라이드 배치로 바꿔줘. 글자 대비는 4.5 이상으로."

색이 잘 안 어울리거나 글자가 안 읽히면 스튜디오 아래쪽의 "글자 대비" 수치를 보세요. 4.5 이상이 읽기 편해요.

## 문제 해결
- 목록은 갱신됐는데 페이지가 그대로: 저장소의 **Actions** 탭에서 `pages-build-deployment`가 돌았는지 확인하고, 안 돌았다면 알려주세요.
- 작업이 안 보임: **Actions** 탭에서 `build-gallery`가 초록색(성공)인지 확인하세요.
