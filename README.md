# 도시판 MCP (DOSIPAN MCP)

한국 재개발·재건축 정비구역 정보를 AI 비서가 직접 찾아 답할 수 있게 해 주는 **원격 MCP 서버**입니다. 구역 이름으로 현재 단계, 날짜별 추진 경과, 단계별 걸린 기간, 고시·공고 문서를 조회합니다.

설치할 것이 없습니다. 아래 주소 하나만 AI 앱에 등록하면 됩니다.

```
https://dosipan.kr/mcp
```

- 방식: MCP Streamable HTTP (원격)
- 인증: 없음 · 무료
- 모든 도구는 **읽기 전용**입니다.
- 운영: 옥탑(Oktop) · 서비스 https://dosipan.kr/

> 이 저장소에는 연결 안내만 있습니다. 서버 소스 코드는 공개하지 않습니다.

## English

A remote MCP server for Korean redevelopment and reconstruction (재개발·재건축) zones: current stage, dated history, time spent per stage and official notices, looked up by zone or project name. No installation, no sign-in, free and read-only.

---

## 연결 방법 / How to connect

### Gemini CLI
```bash
gemini extensions install https://github.com/auction-radar/dosipan-mcp
```

### Claude (claude.ai · Claude Desktop)
설정 → 커넥터 → 사용자 지정 커넥터 추가 → URL `https://dosipan.kr/mcp` (Settings → Connectors → Add custom connector).

### Claude Code
```bash
claude mcp add --transport http dosipan https://dosipan.kr/mcp
```

### 그 밖의 MCP 클라이언트 / Other MCP clients
```json
{
  "mcpServers": {
    "dosipan": { "type": "http", "url": "https://dosipan.kr/mcp" }
  }
}
```

---

## 도구 / Tools

| 도구 | 하는 일 |
|---|---|
| `find_redev_zone` | 정비구역 찾기 |
| `get_zone_overview` | 정비구역 개요(단계·추진 경과·걸린 기간·준공 무렵) |
| `get_zone_notices` | 정비구역 고시·공고 |

## 범위와 한계 / Scope and limits

단계와 준공 무렵 추정은 공개 기록에 따른 참고 정보이며 입주일이 아니고, 조합원 자격이나 입주권을 보장하지 않습니다. 검색 결과가 없다는 것은 도시판 자료에 없다는 뜻이지 사업이 끝났거나 취소됐다는 뜻이 아닙니다. 도시판은 매물을 올리거나 중개하지 않습니다.

Stages and the completion estimate are reference information from public records; they are not a move-in date and do not guarantee union membership or an occupancy right. No match means the zone is not in DOSIPAN data. DOSIPAN does not list or broker properties.

## 문서 / Documents

- 안내 / Docs: https://dosipan.kr/legal/support_en.html
- 개인정보처리방침 / Privacy: https://dosipan.kr/legal/privacy_en.html
- 이용약관 / Terms: https://dosipan.kr/legal/terms_en.html
- 문의 / Support: auctioning@auction-radar.com
