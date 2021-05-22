- redux ducks 패턴 적용

```
├── src                                 # source files
│    ├── assets                           # 공통 css js configuration files
│    ├── components                       # presentation component files
│    │   ├── booking                        # 예약 컴포넌트
│    │   ├── common                         # 공통 컴포넌트
│    │   ├── main                           # 메인 컴포넌트
│    │   ├── modify                         # 수정 컴포넌트
│    │   ├── roomDetail                     # 상세보기 컴포넌트
│    │   ├── search                         # 검색 컴포넌트
│    │   ├── trip                           # 예약 내역 컴포넌트
│    │   └── wishlist                       # 저장 목록 컴포넌트
│    ├── containers                       # containers component files
│    ├── pages                            # pages files
│    └── redux                            # redux 상태관리 모음
│          ├── lib                          # api 모음
│          └── modules                      # 상태 관리에 필요한 ducks 구조의 redux action, reducer
├── .eslintignore, estlintrc.js         # lint에 필요한 파일
├── .prettierrc                         # Pritter 설정 파일
├── .nvmrc                              # node version 설정 파일
├── craco.config.js                     # cra 설정 파일
├── tailwind.config                     # tailwind 설정 파일
├── netlify.toml                        # netlify 설정 파일
├── setupProxy.js                       # proxy 설정 파일
└── package.json                        # npm setting 파일
```

<br>