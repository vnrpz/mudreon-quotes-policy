# PROJECT_CONTEXT.md

> Контекст для нової Claude-сесії: що це, де працює, як зібрати, де болить.
> Дата останнього оновлення: 2026-05-03.

## 1. Що це

**Mudreon Privacy Policy** — публічна сторінка з політикою приватності iOS/Android-додатка «Мудреон» (читалка українських цитат). **PUBLIC GitHub repo** з одним статичним HTML-файлом. Хоститься через GitHub Pages.

Окремий repo (а не під-сторінка `vnrpz/mudreon-quotes`), бо App Store / Google Play вимагають **публічний URL** для privacy policy, а основний repo додатка — приватний.

## 2. Live URL і інфра

- **Production:** https://vnrpz.github.io/mudreon-quotes-policy/
- **Хост:** GitHub Pages (`gh-pages`-style, автоматичний static hosting з `main` branch).
- **TLS:** GitHub Pages auto.
- **Backend:** немає. Один статичний HTML.

## 3. Stack

- HTML5 (один файл `index.html`)
- Inline CSS з `prefers-color-scheme: light dark` (автоматично адаптується під темну/світлу тему OS)
- Cormorant Garamond + system fonts
- БЕЗ JS, БЕЗ build-step, БЕЗ залежностей.

## 4. Архітектура

```
.
├── README.md      — короткий опис repo
└── index.html     — politik, single-page
```

**Сторінки:** `/` (single-page).

**API endpoints:** немає.

## 5. Інтеграції

- Немає.

## 6. Бізнес-логіка

Сторінка чесно декларує: додаток **«Мудреон»** не збирає, не зберігає і не передає жодних особистих даних користувача. Не потребує реєстрації, інтернету, облікового запису. Не має вбудованої аналітики, трекерів, рекламної мережі.

**ВАЖЛИВО:** контент сторінки треба синхронізувати з реальним станом додатка `vnrpz/mudreon-quotes`. Якщо в Mudreon з'явиться:
- Аналітика → описати її в policy.
- AdMob (вже є банер!) → описати, що банер може використовувати idfa/aaid (відповідно до умов Google AdMob).
- Push (FCM) → описати, що FCM-токен передається на Firebase для доставки сповіщень.
- IAP (вже є!) → описати, що транзакції обробляються через Apple/Google StoreKit.

Поточний стан сторінки на 24 квітня 2026 — позиція «нічого не збираємо», що **не повністю відповідає** реальності (AdMob банер + FCM + IAP уже в продакшні). Це **TODO для оновлення**.

## 7. Deploy

- **GitHub Pages** автоматично з `main` branch.
- Жодного CI workflow не потрібно — push у main → live за <1 хв.
- **Local preview:** просто відкрий `index.html` у браузері.

## 8. Залежності і доступи

- **GitHub repo:** `vnrpz/mudreon-quotes-policy` (PUBLIC).
- Edit access — Account A (vnrpz). Див. `credentials_index.md` → GitHub Account A.

## 9. Білі плями / TODO

1. **Privacy policy не повністю відповідає реальному стану додатка.** Mudreon у v1.1.0+12 має AdMob банер production, FCM push, Apple/Google IAP — це не відображено в policy. Оновити при наступній версії або одразу.
2. **Опціонально:** додати custom-domain (privacy.eon.plus) через GitHub Pages CNAME, якщо хочеться брендованої URL.
3. **Опціонально:** додати англійську версію policy для App Store локалізованих store-listings.

## 10. Контакти / responsible

- **Owner / PM:** Vitalii (Telegram `@vtlik`, ID `153749412`)
- **Тематично пов'язаний repo:** `vnrpz/mudreon-quotes` (private, основний код додатка).

## 11. Історія значущих змін

| Дата       | Зміна                                                  | Commit/PR |
|------------|---------------------------------------------------------|-----------|
| 2026-04-24 | Initial publish — privacy policy для App Store submit  | —         |
| 2026-05-03 | PROJECT_CONTEXT.md initial baseline                    | (this)    |

---
**Принцип:** якщо ти читаєш це і не розумієш — секція погано написана. Доопрацюй.
