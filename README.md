# format-inspector-lite — 값 형식 검사기

## 한 줄 요약
이메일 주소, 인터넷 주소(URL), IP 주소, 날짜 같은 값이 형식에 맞는지 **인터넷 연결 없이 내 컴퓨터에서** 검사해 주는 Node.js 도구입니다.

## 핵심 기능
- 이메일 · 호스트명 · IPv4 · IPv6 · UUID · 날짜 · 시간 · HTTP(S) 주소, 8가지 형식을 검사하고 통과 여부와 이유 코드(`{ valid, code }`)를 돌려줍니다.
- 한 번에 최대 100개까지 묶어서 검사하고, CSV · JSONL 파일을 읽어 CSV · JSON 보고서로 저장할 수 있습니다.
- 검사한 값 자체는 결과에 남기지 않아, 고객 정보가 들어 있는 CSV도 밖으로 내보내지 않고 점검할 수 있습니다.
- `explainResult(result, 'ko')`로 한국어 오류 설명을 받을 수 있습니다.
- CSV 표에서는 규칙 파일(`format-rules.json`)로 지정한 열(예: `email`, `joined`)만 골라 검사합니다.

## 사용법
1. Node.js 18 이상을 준비합니다.
2. 설치합니다.

```sh
npm install format-inspector-lite
```

3. 코드에서 쓰거나 명령줄에서 씁니다.

```js
import { inspectFormat } from 'format-inspector-lite';
console.log(inspectFormat('email', 'user@example.com'));
```

```sh
format-inspector-lite --input values.json --format csv > report.csv
```

종료 코드는 모두 통과 0, 실패한 값 있음 1, 입력이 잘못되거나 너무 큼 2입니다.

## 현재 상태
- **공개·운영 중:** npm에 `format-inspector-lite` **0.1.1** 버전이 올라가 있습니다(2026-12-02 게시).
- 무료 오프라인 도구(MIT). 계정·서버·인터넷이 필요 없습니다. 자동 테스트는 저장소에서 `npm test`로 돌립니다.
- `hosted/` 폴더에 유료 호스팅 미리보기(API 키·사용량 제한) 코드가 있지만, 결제 버튼은 아직 꺼져 있는 실험 단계입니다.
- 주의: 이메일은 형식만 보고 실제로 메일을 받는 주소인지까지는 확인하지 않습니다. 전체 JSON Schema 검증기가 아닙니다.

## 더 보기
- [CHANGELOG.md](CHANGELOG.md) · [SECURITY.md](SECURITY.md) · [hosted/README.md](hosted/README.md)
