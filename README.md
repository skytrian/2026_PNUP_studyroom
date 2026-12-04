## 의약화학 기말 약물 도감 추가 (2026.12.04.1.0)
- 기존 기말 약물 구조명 연습 페이지에 108개 약물 전체를 한눈에 볼 수 있는 약물 도감 섹션을 추가했습니다.
- 각 카드에 2D 구조 이미지와 표준 일반명을 동시에 표시하고, 구조 분류를 함께 제공합니다.
- 약물명·구조 특징·용도·표적·MOA 통합 검색 및 약물 계열 필터를 지원합니다.
- 카드에서 용도·약물표적·작용양식을 펼쳐 확인할 수 있고, 구조 이미지를 누르면 기존 확대 창으로 볼 수 있습니다.
- 이미지는 화면에 가까워질 때 지연 로딩하고, PubChem 구조 요청 실패 시 NCI/CADD 및 PubChem 대체 경로를 시도합니다.
- 원본 PDF 철자와 표준 일반명이 다른 항목은 카드 상세에 원본 표기와 표준 정답을 함께 표시합니다. 기존 무작위 구조명 연습, 채점, 해설 및 점수 기능은 유지했습니다.
- 페이지: https://skytrian.github.io/2026_PNUP_studyroom/medchem-final-drug-practice.html

## 2025 면역학 기말 복원문제 연습 페이지 추가 (2026.12.02.1.9)
- 업로드된 「2025 면역학 기말고사 복원.docx」에서 구체적으로 확인되는 객관식 주제 10개, T/F 원문 3개, 단답형 원문 3개를 연습 페이지로 구성했습니다.
- 객관식은 복원본에 주제만 기록되어 있어 영문 질문과 4개 보기를 연습용으로 새로 작성했습니다. 실제 시험의 원문·보기라고 오인하지 않도록 페이지에 출처 범위와 재구성 사실을 표시했습니다.
- 답 입력·선택, 문항별 채점, 정답 공개, 해설, 전체 해설 보기, 점수 집계 및 초기화 기능을 구현했습니다.
- 원문에 적힌 MHC class I 문항의 “MHC I 분자를 세포질에서 ER로 운반” 표현은 과학적으로 부정확하므로, TAP이 세포질 유래 항원 펩타이드를 ER로 운반한다는 정확한 질문으로 바로잡고 원문 표현에 대한 주의사항을 함께 표시했습니다.
- 단답형의 MZ B-2 표지자는 원문에 정답이 없어 CD1d를 우선 답으로, CD9을 관련 표지자로 허용하고 종·발현강도 차이에 관한 주의를 덧붙였습니다.
- 면역학 기말 허브, 과목 선택 페이지, Study Hub 유지보수 주석, README 및 버전 정보를 갱신했습니다.
- 연습 페이지: https://skytrian.github.io/2026_PNUP_studyroom/immunology-2025-final-practice.html

## 의약화학 기말 약물 해설 필드 추가 (2026.11.30.1.1)
- 108개 약물의 정답 확인·정답 보기 해설에 2D 구조 이미지, 구조 분류, 표준 일반명, 대표 용도, 약물표적, 작용양식(MOA)을 간단히 표시합니다.
- Chapter 27은 기존 「의약화학-27장-항히스타민제 PPI-S.pdf」의 설명을 우선 반영했습니다. Chapter 28–33의 개별 강의 PDF는 확인되지 않아 표준 약리학 지식에 근거한 요약을 보충하고, 표적·기전이 불명확한 약물은 해설에 그 점을 표시했습니다.
- 정답 철자 대조, 약물 구조 확대, 계열별 필터, 무작위 출제와 점수 집계 기능은 유지했습니다.
- 해설은 시험 직전 복습용으로 짧게 작성했습니다.
- 연습 페이지: https://skytrian.github.io/2026_PNUP_studyroom/medchem-final-drug-practice.html

## 의약화학 기말 Chapter 27–33 약물 구조명 연습으로 교체 (2026.11.30.1.0)
- 기존 의약화학 기말 Chapter 27 개념 정리 페이지를 제거하고, 「2026 2학기 약물/의약화학 기말고사」 PDF에 수록된 약물 구조 보고 일반명을 직접 입력하는 연습 페이지로 교체했습니다.
- 항히스타민제·위산분비 억제제, 항균·항원충·구충 약물, 항진균제, 항결핵·항산균 약물, 항바이러스제, 항암제 등 총 108개 약물을 수록했습니다.
- PubChem 2D 구조 이미지를 우선 표시하고, 불러오지 못하면 NCI/CADD 및 PubChem 대체 경로를 순서대로 시도합니다. 구조 클릭 확대, 무작위 순서, 계열별 필터, 정답 확인·정답 보기, 응답·정답 집계를 지원합니다.
- 입력 정답은 표준 일반명 철자와 대조합니다. 원본 PDF에서 철자 오류로 보이는 일부 표기는 정답 확인 후 원본 표기를 함께 보여주도록 구분했습니다.
- PDF에는 백금 항암제 4종이 교과서에 있다고만 기재되고 이름은 열거되지 않아, 임의의 약물을 추가하지 않았습니다.
- 기존 `medchem-final-drug-practice.html` 파일을 삭제하고 새 연습 페이지로 연결했습니다. 기존 면역학 기말 페이지는 변경하지 않았습니다.
- 연습 페이지: https://skytrian.github.io/2026_PNUP_studyroom/medchem-final-drug-practice.html

## 면역학 기말 Chapter 12·13 추가 (2026.11.27.1.8)
- 「12장 세포성 및 체액성 면역」을 바탕으로 세포성·체액성 면역의 차이, CTL의 항원특이적·접촉의존적 표적세포 살해(perforin–granzyme, Fas–FasL), Th1·Th2·Th17·Treg 분화, 기억 T세포(TCM·TEM)를 정리했습니다.
- TD·TI-1·TI-2 항원, 배중심·체세포 과돌연변이·친화력 성숙, AID의 C→U 탈아미노화, 동형전환, IgG·IgM·IgA·IgE·IgD의 기능과 분포, 항체 효과기전·Fc 수용체 및 NK/NKT 세포를 표·흐름도·확인문제로 구성했습니다.
- 「13장 미생물에 대한 면역」을 바탕으로 세포외·세포내 세균, 세균의 면역회피, 바이러스 방어·인터페론·면역회피, 인플루엔자 항원소변이·대변이, HSV 잠복·재발, LCMV 면역병리, 진균·원충·연충 면역을 정리했습니다.
- 병원체별 방어기전과 기생생물의 VSG 항원 변이, Th1·Th2·Th17·Treg 반응 균형을 비교했습니다. 제공 PDF의 표·도식을 학습용 표와 흐름도로 재구성했으며 PDF 캡처 이미지는 사용하지 않았습니다.
- Chapter 06–13 상호 이동, 기말고사 허브·Study Hub 범위, README 및 면역학 버전을 갱신했습니다.
- Chapter 12: https://skytrian.github.io/2026_PNUP_studyroom/immunology-final-ch12.html
- Chapter 13: https://skytrian.github.io/2026_PNUP_studyroom/immunology-final-ch13.html

## 면역학 기말 Chapter 10·11 추가 (2026.11.21.1.7)
- 「10장 B세포의 발달과 활성」을 바탕으로 골수 발달·Pre-BCR, 자기반응성 B세포의 운명, B-1/B-2 비교, BCR 신호와 공동수용체, 조력 T세포 도움, 배중심·체세포 과돌연변이·친화력 성숙, 동형전환과 1·2차 항체반응을 정리했습니다.
- 「11장 싸이토카인」을 바탕으로 사이토카인 작용 특성, 수용체 계열·공통 사슬, JAK–STAT와 조합표, 선천·적응면역 사이토카인, Th1·Th2·Th17·Tfh, M1/M2 대식세포 및 조혈작용 인자를 비교표로 구성했습니다.
- PDF 목차에는 11.6 사이토카인 관련 질환이 있으나 제공된 본문에는 상세 내용이 없어 질환별 연결은 임의로 추가하지 않았습니다.
- Chapter 06–13 상호 이동, 기말고사 과목 카드, Study Hub 범위, README 및 면역학 버전을 갱신했습니다. PDF 캡처 이미지는 페이지에 사용하지 않았습니다.
- Chapter 10: https://skytrian.github.io/2026_PNUP_studyroom/immunology-final-ch10.html
- Chapter 11: https://skytrian.github.io/2026_PNUP_studyroom/immunology-final-ch11.html

## 면역학 기말 Chapter 09 T세포의 발달과 활성 추가 (2026.11.05.1.5)
- 업로드한 「9장 T세포의 발달과 활성 수정본」을 바탕으로 Chapter 09 독립 학습 페이지를 추가했습니다.
- DN·DP 단계와 αβ/γδ 계통 분기, Notch, 태아 발생 시기, 양성·음성선택 및 MHC 제한·H-Y 항원 실험을 정리했습니다.
- 결합력·감별신호 가설과 CD4/CD8 지시·확률 모델은 자료에서 확정되지 않은 상태를 그대로 표시했습니다.
- 3가지 활성화 신호, 작용·기억·조절 T세포, APC별 공동자극 능력, 유전자 발현 시점, TCR 신호전달, PLCγ1 하위 경로, 초항원, Fas·미토콘드리아 경로 및 AICD를 표·흐름도·확인문제로 구성했습니다.
- 사이클로스포린·타크로리무스는 강의자료가 교재 9장 본문 밖 보충 내용으로 표시한 점을 명시했습니다. PDF 캡처 이미지는 사용하지 않았습니다.
- Chapter 06–13 상호 이동, 기말고사 면역학 카드, Study Hub 범위 표기 및 버전 정보를 갱신했습니다.
- 페이지: https://skytrian.github.io/2026_PNUP_studyroom/immunology-final-ch09.html

## 면역학 기말 Chapter 08 항원수용체 발달 추가 (2026.11.04.1.3)
- 업로드한 「8장 항원수용체 수정본」을 바탕으로 Chapter 08 독립 학습 페이지를 추가했습니다.
- 림프구 발달, Ig·TCR 구조, V(D)J 재조합, RSS·12/23 규칙, RAG-1/2·Artemis·TdT, P/N nucleotide, 수용체 다양성, Pre-BCR·Pre-TCR, B 세포 성숙·수용체 편집, T 세포 흉선 선택, 중심·말초 관용, AIRE·FOXP3 및 면역결핍 질환을 정리했습니다.
- 원본 PDF의 B-1·B-2 세포, DN·DP·SP T 세포 발달, 흉선 양성·음성선택 그림의 핵심을 표와 흐름도로 재구성했습니다. PDF 캡처 이미지는 웹페이지에 사용하지 않았습니다.
- PDF에서 키워드 보충으로 표시한 X-SCID·RAG·Artemis 항목과 본문 내용인 AIRE·FOXP3를 구분했습니다. 자료에서 상세 설명이 없는 말초 관용의 분자 기전은 임의로 확장하지 않았습니다.
- Chapter 06·07·08·09 상호 이동, 기말고사 면역학 카드 및 Study Hub 챕터 범위 표기를 갱신했습니다.
- Chapter 08 페이지: https://skytrian.github.io/2026_PNUP_studyroom/immunology-final-ch08.html

## Chapter 27 약물 정리 카드·구조 확대 개편 (2026.11.03.3.0)
- 약물 정리 카드를 중간고사 의약화학 약물 도감과 유사한 카드형 레이아웃으로 재구성했습니다.
- 구조 이미지를 크게 배치하고 터치/클릭 시 확대 모달을 열도록 했습니다. ESC 또는 바깥 영역 터치로 닫을 수 있습니다.
- 이미지 소스를 PubChem 2D 구조 이미지 우선으로 변경하고, 실패 시 NCI/CADD 및 PubChem 대체 경로를 순차 재시도합니다.
- 개발 중간체·후보, 전구약물 및 활성 대사체 항목을 제외해 약물 정리와 구조 갤러리를 29개 항목으로 통일했습니다.

## Chapter 27 구조 이미지 소스 교체 (2026.11.03.2.9)
- 구조 이미지 82개(약물 정리 카드와 구조 전용 갤러리)를 NCI/CADD Chemical Identifier Resolver 우선 방식으로 변경했습니다.
- NCI 이미지 로딩이 실패하면 PubChem PUG REST 2D 이미지로 자동 재시도하며, 두 경로 모두 실패한 항목만 확인 필요로 표시합니다.
- 이미지 오류 처리 함수를 공통화하고 페이지 버전을 `2026.11.03.2.9`로 올렸습니다.

## 의약화학 기말 Chapter 27 구조 이미지·구조 전용 탭 추가 (2026.11.03.2.8)
- 약물 정리 카드 41개에 PubChem 공개 2D 구조 이미지를 연결했습니다.
- 별도의 ‘약물 구조만 보기’ 탭을 신설해 설명 없이 약물명과 구조 이미지만 집중해서 볼 수 있도록 했습니다. 검색과 계열 필터도 독립적으로 작동합니다.
- 향후 모든 신규 챕터에 약물 정리(구조+설명)와 구조 전용 갤러리를 모두 구현하도록 챕터 추가 가이드를 강화했습니다.

## 의약화학 기말 Chapter 27 기능 보수 및 향후 챕터 표준화 (2026.11.03.2.7)
- Chapter 27의 JavaScript 구문 오류를 수정했습니다. 오류로 중단되던 Chapter Map 스크롤, 퀴즈 정답 확인, 모범 답안 표시 기능을 다시 연결했습니다.
- PDF 「의약화학-27장-항히스타민제 PPI-S.pdf」 46쪽을 기준으로, 실제 문서에 이름이 등장하는 약물·개발 중간체·연구 후보 41개 항목을 약물 정리 탭에 수록했습니다.
- 약물명 검색, H1/H2/PPI/위장관/염증 매개물질/개발 중간체/Mast cell 안정화 분류 필터를 추가했습니다. PDF에서 별도 설명이 없는 약물은 설명을 임의로 확장하지 않고 해당 사실을 표시했습니다.
- 앞으로 챕터를 독립 페이지로 추가할 때 사용할 공통 디자인·콘텐츠·기능·검수 규칙을 `MEDCHEM_FINAL_CHAPTER_GUIDE.md`에 정리했습니다.
- 페이지: https://skytrian.github.io/2026_PNUP_studyroom/medchem-final-drug-practice.html
- 향후 챕터 작성 가이드: [MEDCHEM_FINAL_CHAPTER_GUIDE.md](MEDCHEM_FINAL_CHAPTER_GUIDE.md)

## 기말고사 의약화학 Chapter 27 추가 (2026.11.03.1.0)\n- 의약화학 기말고사에 Chapter 27 「항히스타민제·항알러지제·항궤양제」 학습 페이지를 추가했습니다.\n- 전체 치료 전략 → Histamine 수용체 → H1 항히스타민제 → H2 항히스타민제 → PPI → Prostaglandins → 기타 치료제 순서의 Top-Down 구조로 구성했습니다.\n- H1 SAR·1/2세대 차이·대표 계열, Histamine에서 Cimetidine까지의 합리적 약물 설계, PPI의 산성 활성화·Cys 공유결합, Misoprostol 구조 변형, Sucralfate·Metoclopramide·Zileuton·FLAP을 강의자료 기반으로 정리했습니다.\n- 중간고사 페이지의 기존 학습 흐름을 참고해 객관식·단답형·서술형 확인 문제를 구성했습니다.\n- 향후 AI 유지보수를 위해 새 페이지와 메인 허브에 파일 구조·수정 범위·자료 우선순위·내비게이션 연결 규칙을 HTML 주석으로 기록했습니다.\n- 페이지: https://skytrian.github.io/2026_PNUP_studyroom/medchem-final-drug-practice.html\n\n## 면역학 기말고사 업데이트 (2026.11.03.1.2)
- Chapter 07 「주조직적합성 항원과 항원 제시」를 별도 학습 페이지로 추가했습니다. MHC class I/II/III, MHC restriction, APC와 DC subsets, MHC I·II 항원 처리 경로, Ii·CLIP·HLA-DM, 교차항원제시 및 MHC 관련 질환을 강의자료 기반으로 정리했습니다.
- 기존 강의 PDF 캡처 이미지(assets/ch06_all.jpg, assets/ch07_all.jpg)를 페이지에서 제거하고 저장소에서도 삭제했습니다.
- Chapter 06은 Frontiers in Immunology의 보체 원본 도식으로, Chapter 07은 MHC class I·II 경로를 다룬 학술 도식으로 교체했습니다. 각 이미지 아래 논문·DOI 출처와 CC BY 라이선스를 표시했습니다.
- PDF는 개념과 학습 범위를 확인하는 참고자료로만 사용하며, PDF 캡처를 페이지 이미지로 재사용하지 않습니다.
- 기말고사 면역학 페이지의 챕터 선택 메뉴에서 Chapter 06과 Chapter 07을 오갈 수 있습니다.
- Chapter 07 페이지: https://skytrian.github.io/2026_PNUP_studyroom/immunology-final-ch07.html

# MedChem Study - PNUP / PNUP Study Hub

부산대학교 약학대학 학습용 GitHub Pages입니다. 면역학과 의약화학 학습 페이지를 한 곳에서 제공합니다.

## 학습 페이지
- **Study Hub:** https://skytrian.github.io/2026_PNUP_studyroom/
- **면역학:** https://skytrian.github.io/2026_PNUP_studyroom/immunology.html
- **의약화학 중간고사:** https://skytrian.github.io/2026_PNUP_studyroom/chapters.html\n- **의약화학 기말고사 Chapter 27:** https://skytrian.github.io/2026_PNUP_studyroom/medchem-final-drug-practice.html
- **면역학 기말 Chapter 08:** https://skytrian.github.io/2026_PNUP_studyroom/immunology-final-ch08.html\n- **면역학 기말 Chapter 09:** https://skytrian.github.io/2026_PNUP_studyroom/immunology-final-ch09.html\n- **면역학 기말 Chapter 10:** https://skytrian.github.io/2026_PNUP_studyroom/immunology-final-ch10.html\n- **면역학 기말 Chapter 11:** https://skytrian.github.io/2026_PNUP_studyroom/immunology-final-ch11.html
- **면역학 기말 Chapter 12:** https://skytrian.github.io/2026_PNUP_studyroom/immunology-final-ch12.html
- **면역학 기말 Chapter 13:** https://skytrian.github.io/2026_PNUP_studyroom/immunology-final-ch13.html
- **VS 약물 비교:** https://skytrian.github.io/2026_PNUP_studyroom/vs.html

## 주요 기능
- 면역학: Chapter 요약, 단답형 암기 카드, 별표 저장, 복습
- 의약화학: Chapter 18–26 구조 기반 퀴즈, 단계별 학습, 약물 도감·SAR, 약물별 표적·MOA·용도·구조 암기 단서, 챕터별 비교 노트와 기출 핵심 포인트, VS 약물 비교 페이지(직접 선택·유사 약물 조합)
- 학습 기록은 브라우저의 localStorage에 저장되며 과목별로 분리됩니다.

면역학 키워드 정리 탭에는 첨부된 Word 키워드 목록의 Chapter 1–5 총 219개 용어를 챕터별로 정리하고, 용어·설명 검색과 챕터 필터를 추가했습니다. 면역학 버전은 `2026.10.17.1.7`입니다. 키워드 정리 탭은 첨부된 Word 목록의 Chapter 1–5 용어 219개를 원래 챕터별 개수(28·40·47·54·50개)로 표시하고, 영문 용어·한국어 설명 통합 검색과 챕터 필터를 제공합니다. 각 용어는 시험 복습에 맞춘 한국어 정의와 핵심 기능·구별점을 포함합니다.

## 버전 규칙
페이지 버전은 `YYYY.MM.DD.MAJOR.MINOR` 형식을 사용합니다.
- `YYYY.MM.DD`: 마지막 배포 날짜
- `MAJOR`: 호환성이 깨지는 변경 또는 큰 구조 개편
- `MINOR`: 기능 추가·오류 수정 등 일반 업데이트

현재 면역학 기말 버전은 `2026.11.27.1.8`이며 Chapter 12 세포성·체액성 면역, Chapter 13 미생물에 대한 면역 페이지를 추가했습니다. 현재 의약화학 버전은 `2026.11.03.2.9`입니다. Chapter 27 구조 이미지 소스를 NCI/CADD 우선으로 변경하고, 실패 시 PubChem으로 자동 재시도합니다. VS 약물 비교 페이지를 추가해 85개 약물에서 2~4개를 직접 선택하거나, 계열·표적·작용기전별 추천 조합을 비교할 수 있습니다. 강의자료 `약물리스트.pdf`의 용도·약물표적·작용 양식을 약물 도감과 학습 해설에 추가했고, 약물명에서 세 정보를 고르는 7단계 퀴즈도 강의자료 기준으로 출제하도록 맞췄습니다. Isosorbide dinitrate의 작용기전·구조-SAR·명명법·활성 대사체·nitrate tolerance 및 주요 안전성 포인트를 Chapter 18 도감과 기출 핵심 해설에 보강했습니다. 기출필수 문항 해설 및 관련 약물 카드를 보강했고, 7단계 학습에 `약물명 → 용도·약물표적·작용양식(MOA)` 선택 모드를 추가했습니다. 약물 구조 이미지가 기본 PubChem 주소에서 실패할 경우 PubChem 대체 주소와 NCI/CADD 구조 이미지로 순차 재시도하도록 보완했습니다. Chapter 18–26의 기출 핵심 포인트와 챕터별 비교 노트도 보강했으며, 최근 전체 스크립트 검수에서 메인 학습 스크립트의 중복 `const` 선언을 발견해 수정했고, 3개 인라인 스크립트 모두 문법 파싱 검사를 통과했습니다. 페이지 코드를 수정해 배포할 때마다 해당 페이지의 버전 상수와 버전 JSON 파일을 함께 갱신합니다. 의약화학은 `version.json`, 면역학은 `immunology-version.json`을 기준으로 버전을 확인합니다. 버전 확인 요청에는 캐시 방지 쿼리를 사용하고, 새 버전이 감지되면 버전이 포함된 URL로 페이지를 다시 엽니다.

## 배포
GitHub Pages는 저장소의 Pages 설정 및 workflow를 통해 배포됩니다. 배포 직후 CDN 반영까지 잠시 시간이 걸릴 수 있습니다.

## 주의
학습용 자료이며 실제 처방·투약 판단의 근거로 사용하지 마세요.


- v2026.10.17.2.4: 의약화학 85개 약물 전체의 ‘약물명 유례 / 암기 힌트’를 구조 기반 회상 중심으로 보강했습니다. 공식 어원으로 확인하기 어려운 이름 조각은 확정적 어원으로 단정하지 않도록 구분했습니다.


- v2026.10.20.2.5: VS 약물 비교 페이지 추가. 직접 비교(2~4개 선택), Chapter/검색 필터, 구조 이미지, 표적·MOA·용도 비교표, 유사 약물 추천 조합을 제공합니다.


- v2026.10.21.1.9: 면역학 페이지에 교수님 제공 「면역 중간 영어 요약본」 기반 Selection 요약 탭을 추가했습니다. PDF 8쪽의 핵심 내용을 한국어로 재구성하고 주요 면역학 용어는 영어를 병기했으며, PDF 페이지 필터와 용어 검색을 제공합니다.

- v2026.10.21.1.10: Selection 요약 스크립트의 배열 구문 오류를 수정해 탭 내용이 정상 렌더링되도록 보완했습니다.

- v2026.11.03.1.0: 기말고사 학습 허브를 12월 겨울 테마로 개편하고 면역학 기말 페이지를 Top-down 구조로 신설했습니다. Chapter 06 「보체」 강의자료를 바탕으로 전체 흐름, 세 가지 활성화 경로, C3/C5 전환효소와 MAC, 보체 조절 인자, 보체 수용체·면역복합체 제거, 결핍증 및 핵심 확인 문제를 구성했습니다. 이후 챕터를 독립적으로 추가할 수 있도록 챕터 선택 영역과 섹션 내비게이션을 분리했습니다.


- v2026.11.03.1.2: 면역학 Chapter 06·07의 강의 PDF 캡처 이미지를 제거하고 학술 논문의 원본 도식으로 교체했습니다. 이미지별 논문 출처·DOI·CC BY 표시를 추가했습니다.
\n\n- v2026.11.03.1.0: 기말고사 의약화학 Chapter 27 추가. 강의자료 기반 Top-Down 요약, H1/H2/PPI의 표적·SAR·약물 설계, Prostaglandins 및 기타 치료제, 객관식·단답형·서술형 복습 문항을 구성했습니다. 메인 페이지의 TBU 문구를 실제 등록된 과목/챕터 정보로 교체하고, AI 유지보수용 HTML 주석을 추가했습니다.\n

## 기말고사 밝은 12월 테마 및 전환 버튼 (2026.11.04)
- 기말고사 과목 선택 페이지(`final.html`), 면역학 Chapter 06·07·08, 의약화학 Chapter 27에 밝은 12월 테마를 기본 적용했습니다.
- 각 페이지 우측 하단의 테마 변경 버튼으로 밝은 12월 테마와 어두운 테마를 전환할 수 있습니다.
- 테마 선택은 브라우저 `localStorage`의 `pnup-final-theme` 키에 저장되며 기말고사 페이지 사이에서 공유됩니다.
- 메인 페이지 `index.html`에 AI/개발 유지보수용 HTML 주석을 추가해 페이지별 수정 위치, 테마 변경 위치, 새 챕터 추가 시 갱신할 파일을 명시했습니다.
