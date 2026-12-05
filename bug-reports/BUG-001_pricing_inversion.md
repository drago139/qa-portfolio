# BUG-001: Google One — On some accounts with a promo offer, Google AI Plus 2 TB is cheaper than 400 GB

## Metadata

- **ID:** BUG-001
- **Product / URL:** Google One — Plans page (`https://one.google.com/plans`)
- **Type:** Pricing
- **Severity:** Major
- **Priority:** High
- **Reproducibility:** Depends on the account and promo offer (checked on 10+ Google accounts: seen on 4 promo variants; normal prices on other accounts)

## Environment

- **OS:** Windows 10 Pro 22H2 (Build 19045.6456)
- **Browser:** Google Chrome 158.0.8127.108 (Desktop)
- **Screen Resolution:** 1920x1080
- **Region / Currency:** Ukraine (UAH)
- **Billing Cycle:** Monthly

## Preconditions

1. User is signed in to a Google account that has a Google One promo offer.
2. Account currency is UAH (Ukraine).

## Steps to Reproduce

1. Open `https://one.google.com/plans`.
2. Make sure **Monthly** billing is selected at the top of the page.
3. Find the **Google AI Plus** card and check the price for **400 GB**.
4. Click **2 TB** on the same **Google AI Plus** card and compare the price and promo period.

## Actual Result

On several accounts with promo offers, the **2 TB** option (5x more storage) is much cheaper than **400 GB**:

| Promo Variant | Google AI Plus — 400 GB | Google AI Plus — 2 TB | Difference |
|---|---|---|---|
| **Case 1** (1-month promo) | UAH 22.99/mo for 1 mo (UAH 224.99 after) | **UAH 10.99/mo** for 1 mo (UAH 229 after) | 2 TB is >2x cheaper |
| **Case 2** (2–3 month promo) | UAH 114.99/mo for 2 mo (UAH 224.99 after) | **UAH 33.99/mo** for 3 mo (UAH 229 after) | 2 TB is >3x cheaper and lasts 1 month longer |
| **Case 3** (3-month promo) | UAH 54.99/mo for 3 mo (UAH 224.99 after) | **UAH 33.99/mo** for 3 mo (UAH 229 after) | 2 TB is UAH 21/mo cheaper for the same period |
| **Case 4** (2-mo vs 1-mo promo) | UAH 114.99/mo for 2 mo (UAH 224.99 after) | **UAH 10.99/mo** for 1 mo (UAH 229 after) | 2 TB is >10x cheaper |

*Other checks:*
- On other tested accounts with promos, prices grow normally (`400 GB` = UAH 22.99/mo → `2 TB` = UAH 33.99/mo or UAH 57/mo).
- On accounts without promos, regular prices grow normally (`400 GB` = UAH 224.99/mo → `2 TB` = UAH 229/mo).
- On the **Storage** card next to it, promo prices always grow normally (`30 GB` → `100 GB` → `200 GB`).

## Expected Result

In the **Google AI Plus** plan, **2 TB** should not be cheaper than **400 GB**.

## Note

This may be caused by separate A/B promo tests for 400 GB and 2 TB. Needs confirmation with the Product Manager to check if this pricing is intentional or a bug.

## Attachments

### Case 1: UAH 22.99/mo (400 GB) vs UAH 10.99/mo (2 TB)

| 400 GB | 2 TB |
|---|---|
| ![Case 1 - 400 GB](screenshots/bug-001-case1-400gb.png) | ![Case 1 - 2 TB](screenshots/bug-001-case1-2tb.png) |

### Case 2: UAH 114.99/mo for 2 mo (400 GB) vs UAH 33.99/mo for 3 mo (2 TB)

| 400 GB | 2 TB |
|---|---|
| ![Case 2 - 400 GB](screenshots/bug-001-case2-400gb.png) | ![Case 2 - 2 TB](screenshots/bug-001-case2-2tb.png) |

### Case 3: UAH 54.99/mo for 3 mo (400 GB) vs UAH 33.99/mo for 3 mo (2 TB)

| 400 GB | 2 TB |
|---|---|
| ![Case 3 - 400 GB](screenshots/bug-001-case3-400gb.png) | ![Case 3 - 2 TB](screenshots/bug-001-case3-2tb.png) |

### Case 4: UAH 114.99/mo for 2 mo (400 GB) vs UAH 10.99/mo for 1 mo (2 TB)

| 400 GB | 2 TB |
|---|---|
| ![Case 4 - 400 GB](screenshots/bug-001-case4-400gb.png) | ![Case 4 - 2 TB](screenshots/bug-001-case4-2tb.png) |

---

<details>
<summary>Українська версія (BUG-001)</summary>

**Назва:** Google One — на частині акаунтів з акцією тариф Google AI Plus на 2 ТБ дешевший за 400 ГБ

**Середовище:** Windows 10 Pro 22H2 (Build 19045.6456), Google Chrome 158.0.8127.108, 1920x1080, Україна (UAH), оплата щомісяця.

**Кроки відтворення:**
1. Відкрити `https://one.google.com/plans` під акаунтом Google з акційною знижкою.
2. Переконатися, що обрано оплату «Щомісяця».
3. У картці **Google AI Plus** перевірити ціну для **400 ГБ**.
4. Перемкнути обсяг на тій самій картці з **400 ГБ** на **2 ТБ**.

**Фактичний результат:**
- Варіант 1: 400 ГБ = 22,99 грн/міс (1 міс., далі 224,99) → 2 ТБ = **10,99 грн/міс** (1 міс., далі 229).
- Варіант 2: 400 ГБ = 114,99 грн/міс (2 міс., далі 224,99) → 2 ТБ = **33,99 грн/міс** (3 міс., далі 229).
- Варіант 3: 400 ГБ = 54,99 грн/міс (3 міс., далі 224,99) → 2 ТБ = **33,99 грн/міс** (3 міс., далі 229).
- Варіант 4: 400 ГБ = 114,99 грн/міс (2 міс., далі 224,99) → 2 ТБ = **10,99 грн/міс** (1 міс., далі 229) — більш ніж у 10 разів дешевше.
- На інших перевірених акаунтах і в сусідній картці «Сховище» ціна росте правильно.

**Очікуваний результат:**
У плані Google AI Plus тариф на 2 ТБ не має коштувати дешевше за 400 ГБ.

**Примітка:**
Можливо, це перетин окремих A/B-тестів для 400 ГБ і 2 ТБ — варто уточнити у Product Manager, чи так задумано.

</details>
