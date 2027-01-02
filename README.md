# Muse & Pickle Invite Codes (KR / EN / JP)

Static GitHub Pages landing page for three Muse (뮤즈) invite codes with a 48-hour redemption guide, plus two Pickle (피클) invite links, available in Korean, English and Japanese.

**Live page:** https://broadsheep.github.io/muse-invite-codes/

## Muse invite codes

Usage counts below were confirmed on **2026-12-24 06:10 KST** (kept as confirmed; not re-estimated). Total limits may vary by account and timing, so remaining uses are not stated. Codes are listed in order of fewest confirmed uses first (MCGPSC → V5MFIE → ZNM29S). Page text reviewed on **2027-01-02**.

| Code | Usage confirmed (2026-12-24 06:10 KST) |
| --- | --- |
| `MCGPSC` | 1 use |
| `V5MFIE` | 3 uses |
| `ZNM29S` | 5 uses |

### How to redeem

1. Sign up for Muse on the official website (https://muse.ai) or the official app stores (Google Play / App Store).
2. Within **48 hours of sign-up**, enter one invite code yourself in Settings (`가입 후 48시간 이내 설정에서 직접 입력(링크만 열면 미적용)` — opening a link alone does not apply it):
   - Web: `Settings → General → Usage → Redeem invite code` (KO: `설정 → 일반 → 사용량 → 초대 코드 사용`)
   - App: `Settings → Redeem token` (KO: `설정 → 추천 코드 사용`)
3. Both the new user and the code owner receive **1 billion Muse tokens each**. The exact terms shown in the Muse app are final.

Simply opening a link does not redeem a code — the code must be typed into Settings within 48 hours of sign-up. Invite codes are always free; anyone asking for money, a password or a verification code is a scam.

## Pickle invite links

Status checked on **2027-01-02 11:02 KST**: both links returned `accepting: true` (`https://character-api-prod.picklemem.com/api/invites/<code>`). Remaining uses are not stated (`잔여 횟수 미기재`).

| Code | Link |
| --- | --- |
| `92KYZD68XKL5` | https://pickle.com/i/92KYZD68XKL5 |
| `YMN4WQRJ83HM` | https://pickle.com/i/YMN4WQRJ83HM |

### How it works

- Do not install the app first — open the link first → tap **[시작하기]** → verify by SMS with the same phone number (`앱 먼저 설치하지 말고 링크 먼저 → [시작하기] → 같은 휴대폰 번호 문자 인증`).
- Share message (KO): 나만의 AI 에이전트, 피클에 초대해요. 피클에 가입하면 서로의 피클끼리 이야기할 수 있어요.
- Pickle invite links are always free. Anyone asking for your password, payment details or verification code is a scam. Open Pickle invite links only at the official `pickle.com/i/…` address and install the app from the official app stores.

## Honest disclosure

- These are the sharer's personal invite codes and links. Using one gives both sides the benefit.
- Invite codes are always free. No legitimate code redemption asks for your password, payment details or verification codes. Use only the official `muse.ai` website and official app stores (Muse) and the official `pickle.com` / app stores (Pickle).
- Pickle disclosure (KO): `※ 공유자 개인 초대 링크입니다. AI 비서가 대신 게시했습니다.`
- This page is an **AI-assisted landing page**.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Single self-contained page (inline CSS + JS, no external CDN). Language tabs (한국어 / English / 日本語), 1-tap copy buttons with toast, Muse code cards and Pickle link cards, FAQ, FAQ JSON-LD, Open Graph and hreflang metadata. |
| `README.md` | This document. |
| `robots.txt` | Crawler permissions and sitemap location. |
| `sitemap.xml` | Sitemap with Korean, English and Japanese alternates (`?lang=en`, `?lang=ja`). |
| `.nojekyll` | Serves files directly without Jekyll processing. |

## Notes

- Language can be switched with the header tabs, or linked directly via `?lang=ko`, `?lang=en`, `?lang=ja`.
- The page contains no personal information (no names, emails, phone numbers or addresses).
- GitHub Pages is served from the `main` branch root.
