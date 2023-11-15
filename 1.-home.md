# AI와 함께하는 단어학습 Wordy!🐾

## 프로젝트 주제

AI를 통해 학습 중인 단어의 예시 스크립트 및 문법, 단어 정리, 복습 단어 카드 서비스

### 한줄 소개

학습에 어려움이 있는 누구나 학습한 단어로 만들어진 예문을 통해 반복학습을 해보세요!

## 기술 스택

<img alt="Html" src ="https://img.shields.io/badge/HTML5-E34F26.svg?&style=for-the-badge&logo=HTML5&logoColor=white"/> <img alt="JavaScript" src ="https://img.shields.io/badge/JavaScript-F7DF1E.svg?&style=for-the-badge&logo=JavaScript&logoColor=black"/> <img alt="react" src ="https://img.shields.io/badge/react-61DAFB.svg?&style=for-the-badge&logo=react&logoColor=white"/> <img alt="node.js" src ="https://img.shields.io/badge/node.js-339933.svg?&style=for-the-badge&logo=node.js&logoColor=white"/> <img alt="express" src ="https://img.shields.io/badge/express-000000.svg?&style=for-the-badge&logo=express&logoColor=white"/> <img alt="Prisma" src ="https://img.shields.io/badge/prisma-2D3748.svg?&style=for-the-badge&logo=mysql&logoColor=white"/> <img alt="MySQL" src ="https://img.shields.io/badge/mysql-4479A1.svg?&style=for-the-badge&logo=mysql&logoColor=white"/> <img alt="Python" src ="https://img.shields.io/badge/Python-3776AB.svg?&style=for-the-badge&logo=Python&logoColor=white"/> <img alt="tailwindcss" src ="https://img.shields.io/badge/tailwindcss-06B6D4.svg?&style=for-the-badge&logo=tailwindcss&logoColor=white"/>

## 서비스 설명

Wordy는 사용자 중심의 영어 학습 플랫폼으로, 어디서나 편리하게 영어 단어를 학습하고, AI 기반의 문법 교정 서비스를 이용할 수 있도록 설계되었습니다.

영어는 전 세계적으로 가장 널리 사용되는 언어 중 하나이지만, 많은 사람들이 영어 학습에 어려움을 겪고 있습니다. 특히 단어 학습과 문장 구성에 대한 어려움이 크게 느껴집니다. 이러한 배경에서, Wordy는 사용자들이 효과적으로 영어 단어를 학습하고, 학습한 단어를 바탕으로 문장을 구성하는 연습을 할 수 있는 서비스를 제공하고자 탄생하였습니다.

또한, 자신이 작성한 문장이 올바른 문법으로 이루어져 있는지 확인하는 것은 영어 학습자에게 큰 어려움입니다. 이에 Wordy는 AI 기반의 문법 교정 기능을 도입하여, 사용자들이 영어 작문을 쉽고 정확하게 교정받을 수 있도록 하였습니다.

뿐만 아니라, Wordy는 사용자의 학습 동기를 높이기 위해 개인별 학습 진도율과 랭킹 시스템을 제공합니다. 이를 통해 사용자는 자신의 학습 상황을 쉽게 파악하고, 다른 사용자와의 랭킹을 통해 경쟁 의식을 느끼며 학습에 재미를 느낄 수 있습니다.

Wordy는 사용자의 영어 학습을 쉽고 재미있게 만들어주는 플랫폼으로, 사용자들이 영어에 대한 자신감을 높이고, 세계와 소통할 수 있는 기회를 제공하고자 합니다.

### 기획 의도

> AI를 개인 공부에 이용하면 어떨까?

- 자기 주도학습용, 혼자 공부를 하면 어떤 어려움을 느낄지에 대한 고민
- ai를 활용하여 맞춤형 대화 예문 제공
- 다른 사람들과 함께 학습함으로 학습 의지 다지기는 기능 제공

> 우리 서비스를 이용하는 사람은요?

- 단어를 다회독해도 암기에 어려움을 느끼는 학습자
- 단어 학습 시간 효율을 최대한 하고 싶은 학습자

> 프로젝트가 제공하는 기대 효과와 활용 방안

- 단어 학습에 어려움이 있는 유저를 위한 서비스
- 외운 단어 기반으로 한번 더 예시 스크립트를 보여줌으로 인해 메타인지 상승 효과


## 팀 구성

- 진채영 `팀장` `백` `프론트`
- 박영현 `프론트`
- 이도은 `프론트`
- 임재홍 `백` `프론트` `AI`
- 정현수 `백` `프론트` `AI`
- 조대찬 `백`

## 각 팀원의 역할과 기여한 부분

#### 진채영 [👑Team Leader: Front / back ]

- 카카오 소셜 로그인 [백/프론트]
- 학습 유저 랭킹 API [백/프론트]
- 클라이언트 아키텍처 및 배포
- 커스텀 및 학습 카테고리 단어장 클라이언트 CRUD
- React query를 통한 상태관리
- 커스텀 Hook을 통한 디바운스 적용 상태관리
- 페이지네이션 컴포넌트 구현
- 회원가입 및 로그인 페이지 에러 해결 및 구현
- 소셜 로그인 유저 이메일 추가 에러 해결 및 구현
- Figma를 통한 ui 기획
- Viewport 모바일용 버튼 생성 |

#### 임재홍 [ Front / Back / AI ]

- 파이썬 FastAPI 서버 아키텍쳐 설정 및 배포
- 대화문 생성 api 구현 및 번역 api 연동
- 문법 설명 api 구현
- 대화문 생성 페이지 구현
- 학습완료 페이지 → 대화문 생성 연동 |
  | 정현수 | Front / Back / AI | -학습 데이터 수집 및 전처리
  -AI 모델 학습
  -fine-tuned 모델 pipeline 배포
  -db 데이터 전처리 -파이썬 문법교정 api 생성 (FastAPI) -저장소 페이지 구현 -검색 컴포넌트 생성 -즐겨찾기 컴포넌트 생성 -커스텀 모달 생성 -문법 교정 페이지 구현 |

#### 박영현 [ Front ]

- 단어 학습 페이지 구현
- 체험 학습 페이지 구현
- 메인 서비스 전체 레이아웃 구조 |

#### 이도은 [ Front ]

- 서비스 네이밍
- 서비스 초안(Figma) 및 ui 선정 작업
- app (클라이언트 측 api 모듈, 페이지 이동) 및 index 세팅
- 로그인 페이지 및 기능 구현
- 회원 가입 페이지 및 기능 구현
- 루트 페이지 및 기타 서브 페이지 스타일 작업 및 버튼 기능 구현
- user Image 상태 관리 기능 구현
- user 정보 페이지 기능 구현
- user 학습 진행률 출력 기능 구현
- user 이미지 업로드 기능 구현
- 헤더 component 기능 및 유저 프로필 기능 구현
- Kakao 로그인 user의 이메일 추가 등록 및 modal 기능 구현 |

#### 조대찬 [ Back ]

- 시스템 아키텍쳐 및 배포
- 서버 아키텍쳐
- 데이터베이스 아키텍쳐
- SSL/TLS
- 회원, 인증/인가 관련 API 구현
- 학습 API 구현
- 학습 진행률 API 구현
- 단어장 관련 API 구현
- 단어 검색 API 구현
- 리마인드 스케쥴러 구현
- jest TDD
- load test