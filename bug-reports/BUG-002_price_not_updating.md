# BUG-002: Google One — Storage tier toggles change highlight but not price or description (Storage and Google AI Plus cards)

## Metadata

- **ID:** BUG-002
- **Product / URL:** Google One — Plans page (`https://one.google.com/plans`)
- **Type:** Frontend / UI State Bug
- **Severity:** Major
- **Priority:** High
- **Reproducibility:** Account-specific. Seen on 1 of ~14 accounts checked in one recording; reproduced twice on that account (including after reopening the page). The other accounts update price and description correctly on every toggle.

## Environment

- **OS:** Windows 10 Pro 22H2 (Build 19045.6456)
- **Browser:** Google Chrome 158.0.8127.108 (Desktop)
- **Screen Resolution:** 1920x1080
- **Region / Currency:** Ukraine (UAH)
- **Billing Cycle:** Monthly

## Preconditions

1. User is signed in to the affected Google account (not named here for privacy) that has a Google One promotional offer.
2. Account currency is UAH, UI language is Ukrainian.

## Steps to Reproduce

1. Open `https://one.google.com/plans` and make sure **Monthly** billing is selected.
2. On the **Storage** card, click **100 GB**, **200 GB**, then **30 GB** again.
3. On the **Google AI Plus** card, click **2 TB**, then **400 GB** again.
4. After each click, compare the price block and the storage line under the blue button.

## Actual Result

The clicked button gets the blue "selected" highlight, but nothing else on the card changes:

| Card | Selected option | Price shown | Storage line shown |
|---|---|---|---|
| Storage | 200 GB | UAH 2/mo for 1 month, then UAH 20/mo | `30 GB` of total storage |
| Storage | 30 GB | UAH 2/mo for 1 month, then UAH 20/mo | `30 GB` of total storage |
| Google AI Plus | 2 TB | UAH 114.99/mo for 2 months, then UAH 224.99/mo | `400 GB` of total storage |
| Google AI Plus | 400 GB | UAH 114.99/mo for 2 months, then UAH 224.99/mo | `400 GB` of total storage |

The price and the storage line are identical for every option on a card. The displayed values are those of the smallest tier (`30 GB`, `400 GB`).

Observed in the recording at two separate moments (about 0:35–0:45 and 1:54–1:57). Between them the page was opened again from the Google One home screen; the behaviour was the same.

## Expected Result

When another storage option is selected on a card, the price block (promo price, duration, regular price) and the storage line must update to that option. This is what the control account below does.

## Control (account where the page works)

On another account, selecting a different option changes the price and the storage line:

| Option selected | Storage card | Google AI Plus card |
|---|---|---|
| Before: `30 GB` / `400 GB` | UAH 3.99/mo, then UAH 20/mo; `30 GB total storage` | UAH 22.99/mo, then UAH 224.99/mo; `400 GB total storage` |
| After: `200 GB` / `2 TB` | UAH 11.99/mo, then UAH 80/mo; `200 GB total storage` | UAH 33.99/mo, then UAH 229/mo; `2 TB total storage` |

## DevTools Check

- Not captured in the recording. To add if the issue reproduces again: Console (`F12 → Console`) and Network tab while clicking the toggles.

## Attachments

### Both cards on the affected account: wrong tier selected, tier-1 values shown

![BUG-002 - both cards, first occurrence](screenshots/bug-002-both-cards-stale.png)

### Second occurrence (after reopening the page)

| `200 GB` and `2 TB` selected | `30 GB` and `400 GB` selected |
|---|---|
| ![BUG-002 - 200 GB and 2 TB selected](screenshots/bug-002-repro2-200gb-2tb-selected.png) | ![BUG-002 - 30 GB and 400 GB selected](screenshots/bug-002-repro2-30gb-400gb-selected.png) |

*Same price and same storage line in both screenshots.*

### Google AI Plus card, first occurrence

| `400 GB` selected | `2 TB` selected |
|---|---|
| ![BUG-002 - 400 GB selected](screenshots/bug-002-400gb-selected.png) | ![BUG-002 - 2 TB selected](screenshots/bug-002-2tb-selected-stale.png) |

### Control account (works correctly)

| Before | After |
|---|---|
| ![Control - 30 GB and 400 GB](screenshots/bug-002-control-before-30gb-400gb.png) | ![Control - 200 GB and 2 TB](screenshots/bug-002-control-after-200gb-2tb.png) |

---

<details>
<summary>Українська версія (BUG-002)</summary>

**Назва:** Google One — перемикання обсягу змінює підсвічування кнопки, але не змінює ціну й опис (картки «Сховище» та «Google AI Plus»)

**Середовище:** Windows 10 Pro 22H2 (Build 19045.6456), Google Chrome 158.0.8127.108, 1920x1080, Україна (UAH), оплата щомісяця.

**Відтворюваність:** на одному акаунті з приблизно 14 перевірених у записі; відтворилось двічі, у тому числі після повторного відкриття сторінки. На інших акаунтах ціна й опис оновлюються правильно.

**Кроки відтворення:**
1. Відкрити `https://one.google.com/plans`, обрати оплату «Щомісяця».
2. У картці «Сховище» натиснути **100 ГБ**, **200 ГБ**, потім знову **30 ГБ**.
3. У картці «Google AI Plus» натиснути **2 ТБ**, потім знову **400 ГБ**.
4. Після кожного кліку порівняти ціну й рядок про обсяг сховища під синьою кнопкою.

**Фактичний результат:**
Натиснута кнопка підсвічується, але більше нічого не змінюється:
- «Сховище»: при `200 ГБ` і при `30 ГБ` ціна однакова: `2 грн/міс` на 1 місяць, далі `20 грн/міс`; у рядку під кнопкою завжди `30 ГБ`.
- «Google AI Plus»: при `2 ТБ` і при `400 ГБ` ціна однакова: `114,99 грн/міс` на 2 місяці, далі `224,99 грн/міс`; у рядку під кнопкою завжди `400 ГБ`.

**Очікуваний результат:**
Після вибору іншого обсягу мають змінитися ціна (акційна, термін, звичайна) і рядок про обсяг.

**Контроль (акаунт, де все працює):**
`30 ГБ` → `200 ГБ`: 3,99 грн → 11,99 грн, рядок «30 ГБ» → «200 ГБ». `400 ГБ` → `2 ТБ`: 22,99 грн → 33,99 грн, рядок «400 ГБ» → «2 ТБ».

</details>
