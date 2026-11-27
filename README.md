# 산업연관표 분석 웹앱

2023년 산업연관표(연장표) 생산자가격 자료를 이용한 원자료 탐색 및 최종수요 증가 시뮬레이터입니다.

## 반드시 추가할 원자료
저장소 최상위에 data 폴더를 만들고 다음 네 Excel 파일을 업로드해야 원자료 탐색과 계산 기능이 작동합니다.

- io-2023-기본부문.xlsx
- io-2023-통합소분류.xlsx
- io-2023-통합중분류.xlsx
- io-2023-통합대분류.xlsx

이 파일들은 제공한 산업연관표_분석_웹앱_GitHubPages.zip의 industry_io_site/data 폴더에 있습니다. ZIP을 풀어 4개 파일을 GitHub의 data 폴더에 올려주세요.

## GitHub Pages
Settings → Pages → Build and deployment에서 Source를 Deploy from a branch, Branch를 main, Folder를 /(root)로 설정하고 Save를 누르면 됩니다. 배포 주소는 https://sally040522.github.io/industry-input-output-analysis/ 입니다.

Excel 읽기는 SheetJS CDN을 사용하므로 인터넷 연결이 필요합니다. 계산은 브라우저에서 실행됩니다.
