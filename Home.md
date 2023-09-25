### Git-flow 전략
- main: 운영 서버 배포용
- develop: 개발 서버 배포용
- feat/#이슈번호- 작업 내용: 이슈 기반 작업을 위한 브랜치, develop에서 생성 및 merge

main대신 develop을 default 브랜치로 해놓고, 운영 서버 배포 시 main에 develop을 merge하면 될 것 같습니다.

---
### 커밋 메시지 컨벤션

prefix | 설명
-- | --
feat | 기능 구현
fix | 버그 수정
test | 테스트 코드 관련
refactor | 프로덕션 코드 리팩터링, 불필요한 코드 삭제 등
style | 코드 포맷 수정 - 기능에 영향을 주지 않는 경우
docs | 문서 관련
chore | 빌드 파일 관련
remove | 파일 삭제
rename | 파일 혹은 폴더명 수정/이동 작업

prefix: 이런이런 기능 구현
ex) feat: 로그인 기능 구현

