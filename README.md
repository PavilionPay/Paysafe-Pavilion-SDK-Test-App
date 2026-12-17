# Paysafe Checkout handing off to the Pavilion SDK on iOS

A test app for Paysafe merchant accounts where Paysafe has turned on the **Pavilion SDK hand-off**. With that option
on, Paysafe Checkout doesn't run the VIP Preferred screens itself. It shows **Pay by Bank** and, when the patron taps
**Proceed To Pay**, opens Pavilion's own page, where the patron completes the deposit.

The app and backend are the same as in the reference implementation,
[Paysafe-Pavilion-Test-App](https://github.com/PavilionPay/Paysafe-Pavilion-Test-App), which explains how they work.
Only the account's keys differ, plus a few names so both apps can be installed side by side.

> [!WARNING]
> **TEST environment only.** Never use real SSNs, real bank credentials or production keys with this sample.

> [!NOTE]
> **Partly tested.** In TEST, Checkout opens with Pay by Bank and hands off to Pavilion's page. Completing a deposit
> on Pavilion's page, and the return from there to Checkout and to the app, have not been tested with this sample yet.

## How it differs from the reference app

**No code is different.** Paysafe enables the hand-off per merchant account, so the same
`paysafe.checkout.setup()` call with `displayPaymentMethods: ['vippreferred']` produces the new flow when you use the
API keys of an account that has it enabled.

| | Reference app | This app |
|---|---|---|
| Paysafe account | VIP Preferred runs inside Checkout | Pavilion SDK hand-off enabled |
| App name | Cashier Demo | Cashier SDK |
| Bundle ID | `com.pavilionpay.cashierdemo` | `com.pavilionpay.cashiersdk` |
| Return URL scheme | `cashierdemo://` | `cashiersdk://` |
| Backend port | 8080 | 8081 |

## Run it

### What you need before you start

| From | What | Goes in |
|---|---|---|
| Paysafe | A TEST merchant account with VIP Preferred enabled for USD **and the Pavilion SDK hand-off turned on** | — |
| Paysafe | That account's public (single-use token) API key | `PAYSAFE_PUBLIC_API_KEY` |
| Paysafe | That account's private (server-to-server) API key | `PAYSAFE_PRIVATE_API_KEY` |
| Paysafe | The VIP Preferred account ID, only if the merchant has more than one | `PAYSAFE_VIPP_ACCOUNT_ID` |
| Pavilion | A VIP Preferred test consumer ID (or test patrons already enrolled) | `PAYSAFE_VIPP_CONSUMER_ID` |

You also need a Mac with Xcode 15.3 or later, [XcodeGen](https://github.com/yonaskolb/XcodeGen)
(`brew install xcodegen`) and Python 3.10 or later.

### Steps

```sh
git clone https://github.com/PavilionPay/Paysafe-Pavilion-SDK-Test-App.git
cd Paysafe-Pavilion-SDK-Test-App
cp server/.env.example server/.env   # gitignored; never commit it
```

Fill in `server/.env` with the values above and leave `PAYSAFE_ENVIRONMENT=TEST`. Then:

```sh
python3 -u server/server.py          # serves the cashier on port 8081; leave it running
xcodegen generate
open CashierApp.xcodeproj
```

Run the **CashierApp** target on an iPhone simulator with iOS 17.0 or later. It installs as **Cashier SDK** and
reaches the backend at `http://localhost:8081`. For a physical iPhone, set `DEVELOPMENT_TEAM` in `project.yml` and
point `cashierBaseURL` in `CashierApp/AppConfig.swift` at your Mac's LAN address (for example
`http://192.168.1.20:8081`).

## What you should see

1. Tap the balance → **eCheck/ACH - Bank Account** → pick an amount → **DEPOSIT**.
2. Checkout opens with **Pay by Bank** as the payment method.
3. Tap **Proceed To Pay**. Checkout opens Pavilion's page in a new window, where the patron completes the deposit.

## Known issue: "Pop up blocker enabled"

On iOS, after the patron taps **Proceed To Pay**, Checkout shows **Pop up blocker enabled** with a **Confirm** button.
Checkout opens Pavilion's page in a new window, and iOS blocks that window because it isn't opened directly by the
tap. Tapping **Confirm** opens it. The same happens in mobile Safari, so it isn't specific to
`ASWebAuthenticationSession`, and the app can't turn it off.

## Returning to the app

The cashier page navigates to the return URL when Checkout finishes, which closes the session and hands the result to
the app. See [docs/returning-to-the-app.md](docs/returning-to-the-app.md).
