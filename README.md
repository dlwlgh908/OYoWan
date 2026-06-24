# OYoWan (오요완) - 오늘 요리 완료

냉장고 속 재료를 사진으로 찍으면 AI가 레시피를 추천하고, 단계별로 조리를 도와주는 앱.

## 기술 스택
- **Backend**: Spring Boot 3.3 + MariaDB + JWT
- **Frontend**: Flutter (iOS PWA 지원)
- **AI**: Google Gemini 1.5 Flash (재료 인식, 레시피 추천, 완성 사진 검증)
- **이미지**: Unsplash API (음식 대표 이미지 캐싱)

## 주요 기능
1. 냉장고 사진(1~6장) 업로드
2. Gemini Vision으로 재료 자동 인식
3. AI 레시피 최대 3개 추천
4. 단계별 조리 가이드
5. 완성 사진 촬영 및 AI 검증
6. "오요완!" 완료 애니메이션
7. Instagram 스토리 공유 (이미지 편집기 내장)

## 프로젝트 구조
```
OYoWan/
├── oyowan-backend/   # Spring Boot
└── oyowan-app/       # Flutter
```
