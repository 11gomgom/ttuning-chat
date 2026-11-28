# 뚜닝 채팅 CSS

주아체 · 뾰용 등장 · 빼꼼 고양이 · 살랑살랑 꼬리

| 파일 | 용도 |
| --- | --- |
| [weflab.css](https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat/weflab.css) | 위플랩 채팅창 (테마: 기본, 후원 표시: 이미지, 커스텀 스타일 CSS에 붙여넣기) |
| [weflab-white.css](https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat@main/weflab-white.css) | 위플랩 · 채팅 글자 흰색 버전 |
| [soop.css](https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat/soop.css) | SOOP 채팅 (OBS 브라우저 소스 사용자 지정 CSS에 붙여넣기) |

맨 위 `:root`에서 글자 크기(`--tn-size`), 닉네임 표시(`--tn-nick`), 후원 문구, 색상을 바꿀 수 있어요.

## 이미지
- cat-outline.png: https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat/img/cat-outline.png
- peek-cat.png: https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat/img/peek-cat.png
- bat.png: https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat/img/bat.png
- wing-left.png: https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat/img/wing-left.png
- wing-right.png: https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat/img/wing-right.png
- tail.svg: https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat/img/tail.svg
- small-cat.svg: https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat/img/small-cat.svg
- heart-red-r.svg: https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat/img/heart-red-r.svg
- heart-red-l.svg: https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat/img/heart-red-l.svg
- heart-gray-r.svg: https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat/img/heart-gray-r.svg
- heart-gray-l.svg: https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat/img/heart-gray-l.svg

## SOOP: 링크 한 줄로 적용
OBS 브라우저 소스(SOOP 채팅창 URL) → 사용자 지정 CSS에 아래 한 줄만 붙여넣기

```css
@import url("https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat@main/soop.css");
```

크기·닉네임·색을 바꾸고 싶으면 그 아래에 덮어쓰기

```css
@import url("https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat@main/soop.css");
:root { --tn-size: 30px; --tn-nick: block; }
```

## 채팅 글자 흰색 버전

```css
@import url("https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat@main/soop-white.css");
```

위플랩은 [weflab-white.css](https://cdn.jsdelivr.net/gh/11gomgom/ttuning-chat@main/weflab-white.css) 내용을 붙여넣기
