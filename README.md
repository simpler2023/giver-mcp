<p align="center"><img src="assets/icon.png" width="96" alt="기버"></p>

# 기버 화환 보내기 MCP · Giver wreath & flower delivery (Korea)

ChatGPT·Claude 같은 AI에게 **"화환 보내 줘"** 라고 말하면, 기버(giver.gift)의 상품·가격·도착 시간·식장 반입 규칙을 보고 **주문서 링크**까지 만들어 주는 MCP 서버예요.
결혼식 축하화환, 장례식장 근조화환·근조 꽃바구니, 쌀화환, 오브제형 화환, 개업·이전 축하 화분, 승진·기념일 꽃다발을 전국 기버 직영점이 만들어 배송해요.

- **서버 주소:** `https://giver.gift/api/mcp` (Streamable HTTP, 로그인 필요 없음)
- **MCP 공식 등록소:** [`gift.giver/wreath`](https://registry.modelcontextprotocol.io/v0/servers?search=gift.giver/wreath)
- **결제:** AI가 만든 링크를 열어 giver.gift에서 직접 해요. AI는 주문·결제를 하지 않아요.
- **고객센터:** 1688-7032 · help@giver.gift · [giver.gift](https://giver.gift)

## 이렇게 말해 보세요

- "내일 낮 12시 반 결혼식에 축하화환 보내고 싶어. 더채플앳청담이야"
- "서울아산병원 장례식장에 근조화환 보내 줘. 지금 주문하면 언제 도착해?"
- "거래처 15곳 개업 축하 화분을 한꺼번에 보내야 해. 합계가 얼마야?"
- "쌀화환만 받는 예식장이래. 맞는 상품 찾아 줘"
- "세금계산서나 견적서 받을 수 있어?"

## 연결하기

**Claude** (claude.ai, Claude 앱)
설정 › 커넥터 › 커스텀 커넥터 추가에서 이름 `기버`, 주소 `https://giver.gift/api/mcp`를 넣어요. (Claude 커넥터 목록 심사가 끝나면 목록에서 '기버'를 찾아 바로 연결할 수 있어요.)

**ChatGPT**
ChatGPT 앱 목록 심사가 끝나면 목록에서 '기버'를 찾아 연결해요. 지금은 기업용 요금제(Business·Enterprise)의 개발자 모드에서 주소로 연결할 수 있어요.

**Claude Code · Cursor 등 MCP를 쓰는 도구**

```bash
claude mcp add --transport http giver https://giver.gift/api/mcp
```

```json
{ "mcpServers": { "giver": { "type": "http", "url": "https://giver.gift/api/mcp" } } }
```

## 도구

| 도구 | 하는 일 |
|---|---|
| `search_products` | 화환·꽃 상품과 가격(배송비 포함) 찾기 |
| `check_delivery_time` | 지금 주문하면 언제 도착하는지, 원하는 시각에 되는지 |
| `find_venue` | 예식장·장례식장 찾기와 반입 규칙(오브제형만·쌀화환만·꽃바구니만) |
| `create_order_link` | 상품·식장·예식 시각·받는 분·리본 문구를 채운 주문서 링크 만들기 |
| `plan_bulk_order` | 여러 곳(최대 30곳)에 한꺼번에 보내는 대량 주문 링크와 합계 |
| `giver_faq` | 리본 문구, 결제, 영수증·견적서, 후불 결제 등 자주 묻는 질문 |

배송 시간: 아침 8시부터 저녁 7시까지 주문하시면 4시간 내에 도착해요. 저녁 7시부터 아침 8시까지 들어온 주문은 정오 12시 이전에 도착해요. 결혼식은 예식 30분~1시간 전에 설치해요.

## 대량 주문·기업 고객

`plan_bulk_order`로 여러 곳의 주문서 링크를 한 번에 만들고, 각 주문서에서 장바구니에 담아 한 번에 결제할 수 있어요.
회사에서 자주 보내면 건별 결제 없이 한 달에 한 번 정산하는 [기업 후불 결제](https://giver.gift/business)를 신청하세요.
부고·상조 서비스처럼 시스템으로 직접 주문을 넣으려면 [주문 연결 API](https://giver.gift/developers)를 봐 주세요.

## 개인정보

AI가 만든 주문서 링크에는 적어 주신 받는 분 성함·리본 문구·식장만 담기고 30일 뒤 지워져요. 연락처·결제 정보는 받지 않아요.
[개인정보처리방침](https://giver.gift/privacy) · [이용약관](https://giver.gift/service)

---

## English

**Giver** (giver.gift) delivers flower wreaths and flowers across South Korea: congratulatory wreaths for weddings, condolence wreaths and baskets for funeral homes, rice wreaths, and plants for shop openings.
This remote MCP server lets AI assistants search products and prices, check the earliest delivery time (KST), look up wedding halls and funeral homes with their wreath rules, and create a **prefilled order link**. The user reviews and pays on giver.gift; the server never places orders or takes payment.

- Endpoint: `https://giver.gift/api/mcp` (Streamable HTTP, no auth)
- MCP Registry: `gift.giver/wreath`
- Tools: `search_products`, `check_delivery_time`, `find_venue`, `create_order_link`, `plan_bulk_order` (up to 30 deliveries), `giver_faq`
- Contact: +82 1688-7032 · help@giver.gift

Keywords: 화환 보내기, 화환 주문, 화환 배달, 근조화환, 축하화환, 결혼식 화환, 장례식장 화환, 쌀화환, 개업 화분, 꽃배달, 대량 주문, wreath delivery Korea, funeral flowers Korea, wedding flowers Korea.
