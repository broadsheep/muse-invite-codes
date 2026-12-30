# Muse Invite Codes (KR / EN / JP)

Static GitHub Pages landing page for three Muse (뮤즈) invite codes and a 48-hour redemption guide, available in Korean, English and Japanese.

**Live page:** https://broadsheep.github.io/muse-invite-codes/

## Invite codes

Usage counts below were confirmed on **2026-12-24 06:10 KST** (kept as confirmed; not re-estimated). Total limits may vary by account and timing, so remaining uses are not stated. Codes are listed in order of fewest confirmed uses first. Page text reviewed on **2026-12-30**.

| Code | Usage confirmed (2026-12-24 06:10 KST) |
| --- | --- |
| `MCGPSC` | 1 use |
| `V5MFIE` | 3 uses |
| `ZNM29S` | 5 uses |

## How to redeem

1. Sign up for Muse on the official website (https://muse.ai) or the official app stores (Google Play / App Store).
2. Within **48 hours of sign-up**, enter one invite code yourself in Settings:
   - Web: `Settings → General → Usage → Redeem invite code` (KO: `설정 → 일반 → 사용량 → 초대 코드 사용`)
   - App: `Settings → Redeem token` (KO: `설정 → 추천 코드 사용`)
3. Both the new user and the code owner receive **1 billion Muse tokens each**. The exact terms shown in the Muse app are final.

Simply opening a link does not redeem a code — the code must be typed into Settings within 48 hours of sign-up. Invite codes are always free; anyone asking for money, a password or a verification code is a scam.

## Honest disclosure

- These are the sharer's personal invite codes. Using one gives both sides the token benefit.
- Invite codes are always free. No legitimate code redemption asks for your password, payment details or verification codes. Use only the official `muse.ai` website and official app stores.
- This page is an **AI-assisted landing page**.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Single self-contained page (inline CSS + JS, no external CDN). Language tabs (한국어 / English / 日本語), 1-tap copy buttons with toast, FAQ, FAQ JSON-LD, Open Graph and hreflang metadata. |
| `README.md` | This document. |
| `robots.txt` | Crawler permissions and sitemap location. |
| `sitemap.xml` | Sitemap with Korean, English and Japanese alternates (`?lang=en`, `?lang=ja`). |
| `.nojekyll` | Serves files directly without Jekyll processing. |

## Notes

- Language can be switched with the header tabs, or linked directly via `?lang=ko`, `?lang=en`, `?lang=ja`.
- The page contains no personal information (no names, emails, phone numbers or addresses).
- GitHub Pages is served from the `main` branch root.
