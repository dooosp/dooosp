## Tae Ho Jang · 장태호

[![Mechanical engineering, design review and visual inspection](portfolio/TaeHo_Banner.png)](https://dooosp.github.io/)

기계 설계가 바뀌면 다시 측정할 치수를 찾고, 검사 영상의 자동 판정이 어려운 경우를 구분하는 도구를 만듭니다.

[한국어 포트폴리오](https://dooosp.github.io/) · [English portfolio](https://dooosp.github.io/en.html) · [한국어 PDF](https://dooosp.github.io/TaeHo_Portfolio_KO.pdf) · [English PDF](https://dooosp.github.io/TaeHo_Portfolio_EN.pdf) · [LinkedIn](https://www.linkedin.com/in/taeho-jang/)

### 01 · [FreeCAD Automation](https://github.com/dooosp/freecad-automation)

**Which dimensions need rechecking after a design change?** I compare STEP solids, identify hole axes and check machining clearance. In a gear housing, the shaft spacing moved from **60 to 62 mm**. The drawing supplied a separate tolerance change. The drain still fails a clearance check.

**14 of 17 external STEP models** met all scored criteria. Three matched partly, including a missed eight-hole pattern.

[Design review](https://dooosp.github.io/en.html#cad) · [검사표](https://dooosp.github.io/evidence/inspection_checksheet.csv) · [Reproduction files](https://dooosp.github.io/evidence/gear/ks-gh-001.zip)

### 02 · [Manufacturing Vision Studio](https://github.com/dooosp/manufacturing-vision-studio)

**When should a photo go to a reviewer?** I added geometric alignment and illumination correction. On a controlled synthetic plate, pixel recall for a 3 px scratch rose from 0% to 98.81%.

I compared crest shape and groove contrast on the same 353 [MVTec AD](https://www.mvtec.com/research-teaching/datasets/mvtec-ad) images. v2.5 and v2.6 both made **334 automatic decisions**. Thread detections rose from **38 to 43 of 46** and correct inspection points from **29 to 38**. Both versions flagged the same one of 41 good screws. I revised the location rule after reviewing mistakes. A second camera exposed a limit. All 1,000 upright images went to review with the original models.

[검사 시연](https://dooosp.github.io/#vision) · [Results and limits](https://dooosp.github.io/en.html#benchmark) · [Aggregates](https://dooosp.github.io/evidence/vision-relief.json)

MVTec AD © 2019 MVTec Software GmbH · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Camera check on [M2 V2](https://doi.org/10.17632/2y6mcsyrpy.2), Prastio & Indrawan, 2026 · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### Production note · [WONHWA STUDIO](https://dooosp.github.io/en.html#wonhwa)

I deliberately delayed a tile in a copy of a Blender scene. A first-contact check caught the shift from frame 73 to 79 at 24 fps, exactly **0.25 seconds**. [QA record](https://dooosp.github.io/evidence/wonhwa-excerpt.json)

**Other side projects** · [b2b-lead-agent](https://github.com/dooosp/b2b-lead-agent) · [MALMO](https://taeho-malmo.netlify.app/)
