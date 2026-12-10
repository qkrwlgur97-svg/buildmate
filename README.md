# 건축적산 도우미 배포본

## 배포 구조
- `index.html`: 메인 서비스(계산기, 현장 업무 도구, 용어사전, 이용 안내)
- `company/`, `advertise/`, `contact/`: 별도 안내 페이지
- `calculator/`, `glossary/`: 메인 페이지의 계산기·용어사전 섹션으로 연결하는 경량 진입 페이지
- `wrangler.jsonc`: Cloudflare Workers 정적 자산 배포 설정

## Cloudflare 배포
이 저장소의 Worker 이름은 `buildmate`입니다. Cloudflare Workers Git 빌드 설정은 저장소 루트에서 다음 명령을 사용합니다.

```bash
npx wrangler deploy
```

`wrangler.jsonc`의 `assets.directory`는 저장소 루트입니다. HTML, 하위 경로, `robots.txt`, `404.html`을 정적 자산으로 배포합니다.

## 유지보수 참고
- 실제 계산 도구 수: 615개(현재 소스 기준)
- 실제 용어 데이터: 2,657개(현재 소스 기준)
- 현장 업무 도구: 16개
- 기업 등록은 현재 이메일 접수 후 운영자 수동 검토 방식입니다. 자동 회원가입·등록·관리자 기능은 구현되어 있지 않습니다.
- 광고는 가격·소재·기간을 이메일로 협의하는 방식이며 자동 결제·예약 기능은 없습니다.
- 계산식은 개략 산출 보조용입니다. 모든 수식이 전문가의 전수 검증이나 공식 품셈·표준시장단가 자동 적용을 거친 상태는 아닙니다.

## 배포 전후 남은 외부 설정
1. 가비아에서 구매한 실제 도메인을 Cloudflare Worker의 Custom Domains에 연결합니다.
2. 실제 도메인이 확정되면 `canonical`, Open Graph URL 및 `sitemap.xml`을 해당 도메인으로 설정합니다.
3. Cloudflare Web Analytics를 활성화하고 발급받은 토큰/스크립트를 추가합니다. 이 값은 계정별 값이므로 임의로 넣지 않았습니다.
4. 배포 후 모바일/PC에서 메인, 계산기, 용어사전, 기업홍보관, 광고, 문의 링크를 실제 브라우저로 확인합니다.

## 수정·배포
GitHub Desktop에서 변경 내용을 Commit한 뒤 `Push origin`을 누르면 연결된 Cloudflare Git 빌드가 새 버전을 배포합니다.


## 디자인 통일 업데이트
이번 배포본에는 Swiss Blueprint 디자인을 전체 서브페이지에 적용하고, 승인된 컴팩트 메인 히어로를 반영했습니다. 상세 규칙은 `DESIGN_SYSTEM.md`를 참고하세요.
