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

On the same 353 [MVTec AD](https://www.mvtec.com/research-teaching/datasets/mvtec-ad) images, v2.3 and v2.4 both made **334 automatic decisions**. I checked alignment under changing light and compared each region with normal surfaces. Screw detections rose from **76 to 96 of 119** with the same false alarm in 41 good screws. Only 15 of the 20 new alerts peaked inside the defect. Dimming the images by 10% reduced v2.3 detections to 68. On the same dimmed images v2.4 found 94. Independent captures are still needed.

[검사 시연](https://dooosp.github.io/#vision) · [Results and limits](https://dooosp.github.io/en.html#benchmark) · [Aggregates](https://dooosp.github.io/evidence/vision-lighting.json)

MVTec AD © 2019 MVTec Software GmbH · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

### Production note · [WONHWA STUDIO](https://dooosp.github.io/en.html#wonhwa)

I deliberately delayed a tile in a copy of a Blender scene. A first-contact check caught the shift from frame 73 to 79 at 24 fps, exactly **0.25 seconds**. [QA record](https://dooosp.github.io/evidence/wonhwa-excerpt.json)

**Other side projects** · [b2b-lead-agent](https://github.com/dooosp/b2b-lead-agent) · [MALMO](https://taeho-malmo.netlify.app/)
