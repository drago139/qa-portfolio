# BUG-002: Google One — Storage buttons highlight on click, but price and storage text do not update

## Metadata

- **ID:** BUG-002
- **Product / URL:** Google One — Plans page (`https://one.google.com/plans`)
- **Type:** UI Bug
- **Severity:** Major
- **Priority:** High
- **Reproducibility:** Does not happen on every account/session, but confirmed on 2 separate accounts (Ukrainian and Russian UI): seen twice in the recording on the first account (including after reopening the page) and confirmed again on a second account while checking DevTools. On other accounts, price and description update normally.
- **Retest (05.12.2026):** On the first affected account, prices and storage text now update on click (`30 GB → 200 GB` and `400 GB → 2 TB`).

## Environment

- **OS:** Windows 10 Pro 22H2 (Build 19045.6456)
- **Browser:** Google Chrome 158.0.8127.108 (Desktop)
- **Screen Resolution:** 1920x1080
- **Region / Currency:** Ukraine (UAH)
- **Billing Cycle:** Monthly

## Preconditions

1. User is signed in to an affected Google account that has a Google One promo offer.
2. Account currency is UAH.

## Steps to Reproduce

1. Open `https://one.google.com/plans` and make sure **Monthly** billing is selected.
2. On the **Storage** card, click **100 GB**, **200 GB**, then **30 GB** again.
3. On the **Google AI Plus** card, click **2 TB**, then **400 GB** again.
4. After each click, check the price and the storage line under the blue button.

## Actual Result

The clicked button turns blue (selected), but the price and storage text do not change on either card:

| Card | Selected button | Price shown | Storage text shown |
|---|---|---|---|
| Storage | 200 GB | UAH 2/mo for 1 month, then UAH 20/mo | `30 GB` of total storage |
| Storage | 30 GB | UAH 2/mo for 1 month, then UAH 20/mo | `30 GB` of total storage |
| Google AI Plus | 2 TB | UAH 114.99/mo for 2 months, then UAH 224.99/mo | `400 GB` of total storage |
| Google AI Plus | 400 GB | UAH 114.99/mo for 2 months, then UAH 224.99/mo | `400 GB` of total storage |

Every option on the card shows the same price and storage text — stuck on the smallest option (`30 GB` and `400 GB`).

Seen twice on this account (at 0:35–0:45 and 1:54–1:57 in the recording), including after reopening the page.

## Expected Result

When another storage option is clicked, both the price (promo price, period, regular price) and the storage line under the button should update to match the selected option.

## Control (account where the page works)

On another account, clicking another option updates both the price and the storage line:

| Selected options | Storage card | Google AI Plus card |
|---|---|---|
| Before: `30 GB` / `400 GB` | UAH 3.99/mo, then UAH 20/mo; `30 GB total storage` | UAH 22.99/mo, then UAH 224.99/mo; `400 GB total storage` |
| After: `200 GB` / `2 TB` | UAH 11.99/mo, then UAH 80/mo; `200 GB total storage` | UAH 33.99/mo, then UAH 229/mo; `2 TB total storage` |

## DevTools Check

Checked `Console`, `Network`, and page elements on a second session where the bug happened (`ru` UI, `UAH 3.99/mo` and `UAH 22.99/mo` cards stuck on `30 GB` / `400 GB`):

- **Console:** no JavaScript errors on click.
- **Network:** no failed requests (`4xx`/`5xx`). Clicking only sends normal log requests (`200 OK`), so switching prices happens on the page itself without loading new data from the server.
- **Elements:** clicking `200 GB` or `2 TB` changes the button state to selected (`aria-checked="true"`), but the price and storage text on the card do not update.

## Attachments

### Both cards on the affected account: `200 GB` and `2 TB` selected, but `30 GB` and `400 GB` shown

![BUG-002 - both cards, first occurrence](screenshots/bug-002-both-cards-stale.png)

### Second check on the same account (after reopening the page)

| `200 GB` and `2 TB` selected | `30 GB` and `400 GB` selected |
|---|---|
| ![BUG-002 - 200 GB and 2 TB selected](screenshots/bug-002-repro2-200gb-2tb-selected.png) | ![BUG-002 - 30 GB and 400 GB selected](screenshots/bug-002-repro2-30gb-400gb-selected.png) |

*Same price and same storage text in both screenshots.*

### Google AI Plus card, first check

| `400 GB` selected | `2 TB` selected |
|---|---|
| ![BUG-002 - 400 GB selected](screenshots/bug-002-400gb-selected.png) | ![BUG-002 - 2 TB selected](screenshots/bug-002-2tb-selected-stale.png) |

### Control account (works as expected)

| Before | After |
|---|---|
| ![Control - 30 GB and 400 GB](screenshots/bug-002-control-before-30gb-400gb.png) | ![Control - 200 GB and 2 TB](screenshots/bug-002-control-after-200gb-2tb.png) |

---

<details>
<summary>Українська версія (BUG-002)</summary>

**Назва:** Google One — кнопки обсягу підсвічуються при натисканні, але ціна й текст обсягу не оновлюються

**Середовище:** Windows 10 Pro 22H2 (Build 19045.6456), Google Chrome 158.0.8127.108, 1920x1080, Україна (UAH), оплата щомісяця.

**Відтворюваність:** не на кожному акаунті, але підтверджено на 2 різних акаунтах (український і російський інтерфейс): двічі в записі на першому акаунті (включно з повторним відкриттям сторінки) і ще раз на другому під час перевірки DevTools. На інших акаунтах усе оновлюється правильно.
**Повторна перевірка (05.12.2026):** на першому проблемному акаунті ціна й текст обсягу вже оновлюються при натисканні (`30 ГБ → 200 ГБ` і `400 ГБ → 2 ТБ`).

**Перевірка в DevTools:**
- **Console:** помилок JavaScript при натисканні немає.
- **Network:** збоїв і помилок `4xx`/`5xx` немає; при кліку йде лише звичайне логування (`200 OK`), тобто ціна має мінятися прямо на сторінці без нового запиту на сервер.
- **Елементи сторінки:** при кліку на `200 ГБ` або `2 ТБ` кнопка позначається як вибрана (`aria-checked="true"`), але текст ціни й рядок обсягу на картці не змінюються.

**Кроки відтворення:**
1. Відкрити `https://one.google.com/plans`, обрати оплату «Щомісяця».
2. У картці «Сховище» натиснути **100 ГБ**, **200 ГБ**, потім знову **30 ГБ**.
3. У картці «Google AI Plus» натиснути **2 ТБ**, потім знову **400 ГБ**.
4. Після кожного кліку порівняти ціну й рядок про обсяг під синьою кнопкою.

**Фактичний результат:**
Натиснута кнопка підсвічується, але більше нічого не змінюється:
- «Сховище»: при `200 ГБ` і при `30 ГБ` ціна однакова — `2 грн/міс` на 1 місяць, далі `20 грн/міс`; у рядку під кнопкою завжди `30 ГБ`.
- «Google AI Plus»: при `2 ТБ` і при `400 ГБ` ціна однакова — `114,99 грн/міс` на 2 місяці, далі `224,99 грн/міс`; у рядку під кнопкою завжди `400 ГБ`.

**Очікуваний результат:**
Після вибору іншого обсягу мають змінитися і ціна, і рядок про обсяг сховища.

**Контроль (акаунт, де все працює):**
`30 ГБ` → `200 ГБ`: 3,99 грн → 11,99 грн, рядок «30 ГБ» → «200 ГБ». `400 ГБ` → `2 ТБ`: 22,99 грн → 33,99 грн, рядок «400 ГБ» → «2 ТБ».

</details>
