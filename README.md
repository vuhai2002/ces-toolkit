# ces-toolkit

Bộ công cụ Claude Code của CES - skills + subagents tuyển chọn, adapt để chạy độc lập, sạch, dễ cập nhật.

Cài dưới dạng **plugin** (KHÔNG copy thẳng vào `~/.claude`) -> cô lập, bật/tắt 1 dòng, version hoá qua git.

## Nội dung

### Skills (14) - Claude tự nhận diện trong `skills/`

| Skill | Mô tả |
|---|---|
| `react-best-practices` | 45 rule hiệu năng React/Next (Vercel), mỗi rule kèm ví dụ đúng/sai |
| `frontend-design` | Protocol thiết kế UI chống "AI-slop" (bản đã chỉnh: ưu tiên font hỗ trợ tiếng Việt) |
| `scroll-and-scrollbar-architecture` | Chuẩn scroll/scrollbar production: window-scroll vs app-shell, custom scrollbar cross-browser (gotcha Chrome bỏ `::-webkit-scrollbar`), `scrollbar-gutter` chống layout shift |
| `payment-integration` | SePay/VietQR + Stripe/Polar/Paddle, webhook idempotency |
| `databases` | Postgres/Mongo: schema, index, hiệu năng, OLTP/OLAP |
| `backend-development` | API Node/Python/Go, OWASP, auth, microservices |
| `mermaidjs-v11` | Cú pháp Mermaid v11, 24+ loại diagram |
| `web-frameworks` | Next.js App Router, RSC, ISR, Turborepo |
| `better-auth` | OAuth/2FA/passkey/RBAC/session |
| `tanstack` | TanStack Start/Form/AI |
| `deploy` | Deploy đa nền tảng, auto-detect |
| `mobile-development` | RN/Flutter/SwiftUI/Compose |
| `remotion` | Tạo video bằng React |
| `google-adk-python` | Build agent với Google ADK Python |

### Agents (12) - Claude tự nhận diện trong `agents/`

| Agent | Vai trò |
|---|---|
| `code-reviewer` | Review code, lens săn lỗi do AI sinh (test ma, reimplement trùng, nuốt lỗi, scope creep) |
| `code-simplifier` | Đơn giản hoá diff mà không đổi behavior |
| `debugger` | Debug evidence-first (kiểu Senior SRE) |
| `brainstormer` | Cố vấn, hỏi vặn, đưa nhiều hướng + trade-off |
| `fullstack-developer` | Implementer production-grade (kèm checklist Definition-of-Done 8 điểm) |
| `software-architect` | Thiết kế/kiến trúc: DDD, chọn pattern, API contract, migration an toàn, reliability |
| `database-optimizer` | Postgres/Drizzle: query plan, index, N+1, migration |
| `appsec-engineer` | Security: threat-model STRIDE, secure review, dep/secret scan |
| `mcp-builder` | Build MCP server/tool (FastMCP, TS SDK) |
| `prompt-engineer` | Thiết kế/test/version prompt LLM |
| `codebase-onboarding-engineer` | Hiểu repo lạ nhanh (read-only) |
| `persona-walkthrough` | Review CRO landing page theo persona (LIFT/Cialdini/Fogg, read-only) |

## Cài (mỗi máy 1 lần)

```
/plugin marketplace add ces-global/ces-toolkit
/plugin install ces-toolkit@ces-toolkit
```

Rồi bật trong `~/.claude/settings.json` -> `enabledPlugins`. Repo private vẫn add được, miễn máy đã đăng nhập `gh`/git.

## Cập nhật về sau

1. Sửa trong repo này.
2. Bump `version` trong `.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json`.
3. `git commit && git push`.
4. Trên mỗi máy: `/plugin marketplace update ces-toolkit` rồi reload session.

## KHÔNG nằm trong plugin (đặt thẳng `~/.claude`)

Plugin không nạp được context always-on kiểu CLAUDE.md/rules, nên 2 phần dưới để ngoài:

- **Hooks** (`~/.claude/hooks/` + `settings.json`): `privacy-block`, `descriptive-name`, `dev-rules-reminder`, `simplify-gate`. (Không có hook chặn commit/push - đó là quy ước hành vi: không tự commit, hỏi trước.)
- **Rule**: `review-audit-self-decision` -> append vào `~/.claude/rules/development-rules.md`.

Muốn đồng bộ 2 phần này đa máy thì đưa vào repo `claude-config` riêng.

## Nguồn

Skills + agents được tuyển chọn và adapt từ các bộ agent/skill cộng đồng, đã strip mọi coupling framework (Team Mode, lệnh riêng, session-state) để chạy độc lập trong Claude Code.
