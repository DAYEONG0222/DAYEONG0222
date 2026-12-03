<h1 align="center">김다영 · Kim Da Yeong</h1>

<p align="center">
  <b>Backend · Data · Optimization</b>
</p>

<p align="center">
  <a href="mailto:02dayeong22@gmail.com"><img src="https://img.shields.io/badge/Email-02dayeong22@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
  <img src="https://img.shields.io/badge/명지대학교_정보통신공학전공-2026.08_졸업-003876?style=flat-square">
</p>

---

### About

데이터를 받아 결과를 내기까지의 흐름을 처음부터 끝까지 만들어 왔습니다. 뉴스 텍스트 분석, 연주 영상 악보 생성, 물류 경로·적재 최적화까지 다룬 분야는 매번 달랐지만, 기준을 먼저 세우고 결과를 숫자로 확인하는 방식은 같았습니다.

그럴듯해 보이는 결과와 검증된 결과를 구분하려고 합니다. 기준이 모호하면 근거 자료를 찾아 다시 세웁니다.

완료된 팀 프로젝트도 다시 열어 개선했습니다. 결과를 잴 기준이 없으면 평가 데이터와 채점 스크립트부터 만들었고, 그렇게 재 보니 제출할 때는 보이지 않던 오류가 드러났습니다. 고친 뒤에는 같은 기준으로 전후를 다시 비교했고, 각 저장소에 팀 제출본과 개인 개선을 나눠 기록해 두었습니다.

### Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square&logo=ultralytics&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=mediapipe&logoColor=white)
![OR-Tools](https://img.shields.io/badge/Google_OR--Tools-4285F4?style=flat-square&logo=google&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### Projects

| 시기 | 프로젝트 | 담당 | 핵심 기술 | 성과 |
| --- | --- | --- | --- | --- |
| 2025.03 – 06<br/><sub>2026.10 개인 개선</sub> | **[NewsPeed](https://github.com/DAYEONG0222/newspeed)** - 실시간 뉴스 기반 다국어 학습 안드로이드 앱<br/><sub>캡스톤디자인 1 · 4인 팀</sub> | 기사 난이도 계산·등급 반환 Flask API, 앱 연동 | Kotlin, Flask, spaCy, fugashi | 개인 개선: 일본어 난이도 판별 **5.3% → 66.0%**, 기사 10개 처리 **10.84초 → 4.18초** |
| 2025.06 – 07<br/><sub>2026.11 개인 개선</sub> | **[2025 CJ대한통운 미래기술 챌린지 과제1](https://github.com/DAYEONG0222/cj-routing-optimization)** - AI 기반 배송 라우팅 및 적재 순서 최적화<br/><sub>3인 팀</sub> | 경로 최적화, 셔플링 비용 모델링, 3D 적재 휴리스틱 | Google OR-Tools, VRP, 3D Packing | 최종평가 라우팅 부문 **11위**<br/>개인 개선: 총비용 **1,419,002원 → 1,083,124원**, 셔플링 **600 → 0**, 처리 **315초 → 66초** |
| 2025.09 – 2026.03<br/><sub>2026.10 개인 개선</sub> | **[AutoTabStudio](https://github.com/DAYEONG0222/autotabstudio)** - 오디오·비전 기반 베이스 TAB 자동 생성 시스템<br/><sub>캡스톤디자인 2 · 4인 팀</sub> | 오디오 파이프라인(음원 분리·음 높이 추출), 오디오·비전 결과 병합 | librosa, Demucs, YOLO, MediaPipe | 개인 개선: 직접 만든 기준 악보(732음)로 평가해 정확도 **83.6%** |
| 2026.06 – 07 | **[2026 CJ대한통운 미래기술 챌린지 과제1](https://github.com/DAYEONG0222/cj-cctv-box-size-estimation)** - CCTV 영상 기반 화물 객체 분석<br/><sub>3인 팀</sub> | 레일 캘리브레이션, ONNX 추론(전처리·NMS·키포인트 디코딩 직접 구현) | ONNX Runtime, OpenCV, YOLO11-pose | 최종 **9위** / 39팀 |
| 2026.06 – 07<br/><sub>2026.12 개인 개선</sub> | **[2026 CJ대한통운 미래기술 챌린지 과제2](https://github.com/DAYEONG0222/cj-palletizing)** - 랜덤 팔레타이징 알고리즘<br/><sub>3인 팀</sub> | 최종 제출안 베이스 구현(적재 위치 탐색·플래너 설계) | Python, Isaac Sim | 중간 26위 → 최종 **24위**, 놓은 박스 345개 전부 무붕괴<br/>개인 개선: 같은 배치 결과로 처리 시간 **23.3초 → 13.6초** |

### Education

- **명지대학교** 정보통신공학전공 (2022.03 – 2026.08 졸업) — 차세대 통신·IoT 마이크로디그리

### Certifications

- ADsP 데이터분석 준전문가 (2024.11)
- SQLD SQL 개발자 (2025.09)
- OPIc 영어 IM2 (2026.03)

### Contact

- Email: 02dayeong22@gmail.com
- GitHub: [@DAYEONG0222](https://github.com/DAYEONG0222)
