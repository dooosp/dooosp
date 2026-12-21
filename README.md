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

On 353 [MVTec AD](https://www.mvtec.com/research-teaching/datasets/mvtec-ad) images I automated **334 decisions**, detected **43 of 46** damaged threads and placed a point inside **38** annotations. I revised the location rule on this benchmark.

A different camera required a separate M2 model. I measured the screw shoulders and corrected camera roll. On the same 1,000 photos, v2.7 detected **357 of 500 defects**, up from 295. False alarms fell from **24 to 8 of 500** good screws. One defect went to review and 142 were missed. M2 has image labels only. The [results and limits](https://dooosp.github.io/en.html#benchmark) include the two simulated conditions where a metric worsened.

[검사 시연](https://dooosp.github.io/#vision) · [MVTec results](https://dooosp.github.io/evidence/vision-relief.json) · [M2 results](https://dooosp.github.io/evidence/vision-m2.json)

MVTec AD © 2019 MVTec Software GmbH · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Camera check on [M2 V2](https://doi.org/10.17632/2y6mcsyrpy.2), Prastio & Indrawan, 2026 · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### Production note · [WONHWA STUDIO](https://dooosp.github.io/en.html#wonhwa)

I deliberately delayed a tile in a copy of a Blender scene. A first-contact check caught the shift from frame 73 to 79 at 24 fps, exactly **0.25 seconds**. [QA record](https://dooosp.github.io/evidence/wonhwa-excerpt.json)

**Other side projects** · [b2b-lead-agent](https://github.com/dooosp/b2b-lead-agent) · [MALMO](https://taeho-malmo.netlify.app/)
