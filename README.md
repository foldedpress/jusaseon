# 주사선체 Jusaseon 1.000

![주사선체](images/og.png)

브라운관 텔레비전의 주사선으로 글자를 그은 듯한 글꼴입니다. 글자를 가로줄로만 짜고, 줄마다 오른쪽 끝에 가늘게 꺼지는 꼬리를 달았습니다. 빛이 지나가고 잠깐 남은 흔적처럼 보이도록 했습니다.

획이 적은 글자는 줄을 조금 굵게, 빽빽한 글자는 조금 가늘게 했습니다. 긴 글에서 어느 글자만 밝거나 어둡게 튀지 않도록 하려는 뜻입니다.

소개와 써 보기: https://notjust.co.kr/jusaseon/

## 내려받기

[Jusaseon.zip](https://github.com/foldedpress/jusaseon/releases/latest/download/Jusaseon.zip): TTF, 웹용 WOFF2, 라이선스 전문

1.000은 0.600을 처음 공개한 뒤 획 굵기를 고르게 맞추고(0.700) 이어 세 차례(0.800, 0.900, 1.000) 더 고친 판입니다. 그래도 지금까지는 맥의 크롬 브라우저에서만 확인했습니다. 종이에 찍어 보거나 인디자인, 일러스트레이터, 윈도에서 써 보지는 못했습니다.

## 1.000에서 바뀐 내용

- 성긴 글자를 굵게 하는 단계를 늘렸고, ㅜ, ㅠ의 밑보를 세 줄로 했습니다.
- 글자 안쪽이 넓게 열린 자리에서는 잔상 꼬리를 4.5칸까지 끌게 했습니다.
- 글자 사이 짙기 편차 11.9%에서 8.7%로

폭비는 완성형 2,350자에서 잰 획 굵기의 5%와 95% 사이 비율이고, 짙기 편차는 글자마다 먹이 차지하는 넓이의 편차입니다. 둘 다 작을수록 고릅니다. 전체 기록은 [FONTLOG](FONTLOG.txt)에 있습니다.

## 견본

![Regular](images/styles.png)

![이어 쓴 글](images/text.png)

## 규칙

- 가로줄로만 짰습니다. 기둥도 점처럼 짧은 줄을 쌓아 세웠습니다. 줄은 36마다 하나씩 놓입니다(글자 크기 1,008 기준).
- 줄 끝을 꺼지게 했습니다. 오른쪽으로 긴 꼬리를 달아 빛이 남은 듯 보이게 했습니다.
- 부호 앞을 한 칸 띄웠습니다. 느낌표나 쉼표가 앞 글자의 기둥에 붙지 않게 했습니다.

## 글자

한글 11,172자를 모두 넣었습니다. 여기에 한글 낱자 93자, 로마자와 유럽 글자, 그리스 글자, 숫자, 문장부호와 기호를 더해 모두 12,322자입니다. 한자와 가나, 키릴 글자는 넣지 않았습니다.

## 쓰는 법

36pt 이상. 화면에서는 84의 배수 크기에서 줄이 화소에 맞음. 한글과 로마자에 커닝을 넣었으니, 쓰는 프로그램에서 커닝을 '메트릭'으로 두세요.

## 라이선스

[SIL 오픈 폰트 라이선스 1.1](OFL.txt)을 따릅니다. 인쇄, 웹, 영상, 로고에 무료로 쓸 수 있고, 고치거나 다시 나눠도 됩니다. 글꼴 파일만 따로 팔 수는 없습니다. 고친 글꼴을 나눌 때는 같은 라이선스를 붙여야 합니다.

## AI 활용

이 글꼴은 AI(Claude)를 써서 만들었습니다. 글자를 그리는 스크립트와 글꼴 파일, 검사, 소개 페이지와 이 문서를 Claude와 함께 작업했습니다. 글꼴의 방향을 잡고 시안을 고르고 고칠 곳을 짚은 사람은 한하람입니다.

이미지 생성 AI는 쓰지 않았습니다. 글자의 윤곽은 모두 [build](build/BUILD.md)의 스크립트로 계산했습니다.

## 함께 만든 여덟 벌

- [세모꼴](https://github.com/foldedpress/semokkol): 곁줄기를 세모로 바꾼 글꼴
- [모깎기체](https://github.com/foldedpress/mokkakgi): 꺾이는 곳마다 45도 틈을 낸 글꼴
- [질주체](https://github.com/foldedpress/jilju): 획의 왼쪽 끝을 칼날로 깎은 기운 글꼴
- [굽은관체](https://github.com/foldedpress/gubeungwan): 둥글게 휜 관에 구슬을 꿴 글꼴
- [기운모꼴](https://github.com/foldedpress/kiunmo): 두 줄에 한 칸씩 기운 픽셀 이탤릭
- [방울모꼴](https://github.com/foldedpress/bangulmo): 픽셀 칸마다 방울을 놓아 이은 글꼴
- **주사선체**: 브라운관의 주사선으로 그은 글꼴
- [오락실체](https://github.com/foldedpress/oraksil): 아래로 갈수록 점이 작아지는 글꼴

## 만든 곳

접힌프레스, 한하람디자인스튜디오 (https://notjust.co.kr)

## English

Hangul written with the scanlines of a cathode-ray tube. Every line fades into a thin tail on the right, and the line weight shifts slightly to keep the text colour even.

- All 11,172 modern Hangul syllables, Latin with European accents, Greek, figures, punctuation and symbols: 12,322 characters
- Style: Regular
- 1.000 comes after three rounds of revision since the first release (0.600), but so far it has been checked only in Chrome on macOS, not in print, InDesign, Illustrator or Windows.
- Free for commercial use under the SIL Open Font License 1.1

This font was made with AI. Claude was used for the drawing scripts, font production, checks, web page and this document. Han Haram set the direction, chose between versions and pointed out what to fix. No image-generation AI was used.
