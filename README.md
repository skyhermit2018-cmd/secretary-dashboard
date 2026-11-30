# secretary-dashboard

단일 HTML 페이지로 만든 개인 대시보드입니다.

## 보호 방식

- 페이지 내용은 배포 전에 **PBKDF2-HMAC-SHA256(200,000회, 랜덤 16바이트 salt) + AES-256-GCM(랜덤 12바이트 IV)** 으로 암호화되어, 저장소에는 암호문만 올라갑니다.
- `index.html` 은 잠금 화면이며, 브라우저에서 비밀번호를 입력하면 Web Crypto API(`crypto.subtle`)로 그 자리에서 복호화해 화면을 그립니다. 복호화는 서버로 아무것도 보내지 않습니다.
- 비밀번호는 저장소·파일·커밋 메시지 어디에도 기록하지 않습니다.
- 검색엔진 노출 방지: `robots.txt` + `<meta name="robots" content="noindex, nofollow, noarchive, nosnippet">`.

## 배포 (히스토리 1커밋 유지)

배포 도구는 저장소 밖(로컬 작업 폴더)에 있습니다. `bash deploy.sh` 를 실행하고 비밀번호를 입력하면,
암호문을 새로 만들어 `--orphan` 단일 커밋으로 `main`·`gh-pages` 두 브랜치에 force push 합니다.
평문이 커밋 히스토리에 남지 않도록 **항상 새 히스토리 1커밋으로만** 올립니다.

- 사이트: https://skyhermit2018-cmd.github.io/secretary-dashboard/
- Pages 게시 소스: `gh-pages` 브랜치 루트
