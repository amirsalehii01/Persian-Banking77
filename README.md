# Persian Banking77 (Banking77-fa)

[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-salioneme%2Fpersian--banking77-ffcc00.svg)](https://huggingface.co/datasets/salioneme/persian-banking77)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Task](https://img.shields.io/badge/Task-Intent%20Detection-orange.svg)](#about-banking77)
[![Language](https://img.shields.io/badge/Language-Persian%20(fa)-green.svg)](#data-format)

A Persian (Farsi) translation of the [Banking77](https://huggingface.co/datasets/PolyAI/banking77) dataset — a fine-grained intent-classification dataset for the banking/fintech customer-support domain, containing **77 intents** across **13,083 samples**.

> 🌐 **Hugging Face Dataset:** [salioneme/persian-banking77](https://huggingface.co/datasets/salioneme/persian-banking77)  
> You can preview, explore, and load the dataset directly into Python using the Hugging Face `datasets` library.

This repository provides Persian translations of the original English utterances, produced via machine translation (DeepSeek LLM API) as a first pass, intended for human review and refinement in a subsequent phase.

## About Banking77

Banking77 is a single-domain intent-detection dataset composed of online banking customer service queries, annotated with one of 77 fine-grained intents (e.g. refunds, card issues, top-ups, transfers, exchange rates, ATM support). It was originally introduced in:

> Casanueva, I., Temčinas, T., Gerz, D., Henderson, M., & Vulić, I. (2020). *Efficient Intent Detection with Dual Sentence Encoders.* In Proceedings of the 2nd Workshop on Natural Language Processing for Conversational AI.

## Data splits

We follow the original train / validation (dev) / test splits used by [**TEXTOIR**](https://github.com/thuiar/TEXTOIR), the open intent recognition/discovery toolkit, so that results on this dataset remain directly comparable to prior work built on the same splits.

| Split | # Samples | # Intents |
|-------|-----------|-----------|
| train | 9,003     | 77        |
| dev   | 1,000     | 77        |
| test  | 3,080     | 77        |
| **Total** | **13,083** | **77** |

## Repository structure

```
.
├── train.json          # original English samples (TEXTOIR split)
├── dev.json             # original English samples (TEXTOIR split)
├── test.json             # original English samples (TEXTOIR split)
├── train_fa.json        # Persian translation of train split
├── dev_fa.json           # Persian translation of dev split
├── test_fa.json           # Persian translation of test split
└── README.md
```

## Data format

Each translated file (`*_fa.json`) is a JSON list of objects with the following schema:

```json
{
  "id": 1023,
  "intent": "card_arrival",
  "text_en": "How long will my card take to arrive?",
  "text_fa": "چقدر طول می‌کشد کارت من به دستم برسد؟"
}
```

| Field | Description |
|-------|-------------|
| `id` | Index of the sample within its original split |
| `intent` | Original English intent label (one of 77 classes) |
| `text_en` | Original English utterance |
| `text_fa` | Persian translation of the utterance |

### Intent labels

The 77 intent labels are kept in their original English form (`intent` field) for compatibility with the source dataset and existing tooling/benchmarks. A Persian gloss for each intent is also maintained separately for documentation and UI purposes:

<details>
<summary>Click to expand: English intent → Persian gloss</summary>

| English intent | Persian gloss |
|---|---|
| Refund_not_showing_up | بازپرداخت_نمایش_داده_نمی‌شود |
| request_refund | درخواست_بازپرداخت |
| order_physical_card | سفارش_کارت_فیزیکی |
| get_physical_card | دریافت_کارت_فیزیکی |
| getting_spare_card | دریافت_کارت_اضافی |
| getting_virtual_card | دریافت_کارت_مجازی |
| get_disposable_virtual_card | دریافت_کارت_مجازی_یکبارمصرف |
| card_arrival | رسیدن_کارت |
| card_delivery_estimate | تخمین_زمان_تحویل_کارت |
| activate_my_card | فعال‌سازی_کارت_من |
| card_about_to_expire | کارت_در_شانس_انقضا |
| card_not_working | کارت_کار_نمی‌کند |
| virtual_card_not_working | کارت_مجازی_کار_نمی‌کند |
| contactless_not_working | پرداخت_بدون_تماس_کار_نمی‌کند |
| card_swallowed | کارت_بلعیده_شد |
| compromised_card | کارت_به_مخاطره_افتاده |
| lost_or_stolen_card | گم‌شدن_یا_دزدیده_شدن_کارت |
| lost_or_stolen_phone | گم‌شدن_یا_دزدیده_شدن_تلفن |
| change_pin | تغییر_رمز_کارت |
| pin_blocked | رمز_کارت_مسدود_شد |
| passcode_forgotten | رمز_عبور_برنامه_فراموش_شد |
| verify_my_identity | تأیید_هویت_من |
| why_verify_identity | چرا_تأیید_هویت |
| unable_to_verify_identity | عدم_امکان_تأیید_هویت |
| verify_source_of_funds | تأیید_منبع_وجوه |
| verify_top_up | تأیید_شارژ_حساب |
| pending_top_up | شارژ_حساب_در_حال_انتظار |
| top_up_failed | شارژ_حساب_ناموفق |
| top_up_reverted | شارژ_حساب_برگشت_خورده |
| automatic_top_up | شارژ_خودکار_حساب |
| topping_up_by_card | شارژ_حساب_با_کارت |
| top_up_by_card_charge | کارمزد_شارژ_حساب_با_کارت |
| top_up_by_bank_transfer_charge | کارمزد_شارژ_حساب_با_انتقال_بانکی |
| top_up_by_cash_or_cheque | شارژ_حساب_با_پول_نقد_یا_چک |
| top_up_limits | محدودیت‌های_شارژ_حساب |
| balance_not_updated_after_bank_transfer | موجودی_به‌روز_نشده_پس_از_انتقال_بانکی |
| balance_not_updated_after_cheque_or_cash_deposit | موجودی_به‌روز_نشده_پس_از_واریز_نقدی_یا_چکی |
| transfer_into_account | انتقال_وجه_به_حساب |
| receiving_money | دریافت_پول |
| cancel_transfer | لغو_انتقال |
| failed_transfer | انتقال_ناموفق |
| declined_transfer | انتقال_رد_شد |
| pending_transfer | انتقال_در_حال_انتظار |
| transfer_not_received_by_recipient | انتقال_توسط_گیرنده_دریافت_نشده |
| transfer_timing | زمان‌بندی_انتقال |
| transfer_fee_charged | کارمزد_انتقال_گرفته_شد |
| beneficiary_not_allowed | ذی‌نفع_مجاز_نیست |
| exchange_rate | نرخ_تبدیل_ارز |
| exchange_charge | کارمزد_تبدیل_ارز |
| exchange_via_app | تبدیل_ارز_از_طریق_برنامه |
| card_payment_wrong_exchange_rate | نرخ_تبدیل_اشتباه_برای_پرداخت_کارتی |
| wrong_exchange_rate_for_cash_withdrawal | نرخ_تبدیل_اشتباه_برای_برداشت_نقدی |
| card_payment_fee_charged | کارمزد_پرداخت_کارتی_گرفته_شد |
| cash_withdrawal_charge | کارمزد_برداشت_نقدی |
| extra_charge_on_statement | شارژ_اضافی_در_صورتحساب |
| transaction_charged_twice | تراکنش_دوبار_شارژ_شد |
| card_payment_not_recognised | پرداخت_کارتی_شناخته_نشده |
| cash_withdrawal_not_recognised | برداشت_نقدی_شناخته_نشده |
| direct_debit_payment_not_recognised | پرداخت_حواله_مستقیم_شناخته_نشده |
| declined_card_payment | پرداخت_کارتی_رد_شد |
| declined_cash_withdrawal | برداشت_نقدی_رد_شد |
| pending_card_payment | پرداخت_کارتی_در_حال_انتظار |
| pending_cash_withdrawal | برداشت_نقدی_در_حال_انتظار |
| reverted_card_payment | پرداخت_کارتی_برگشت_خورده |
| wrong_amount_of_cash_received | مبلغ_نقد_دریافتی_اشتباه |
| apple_pay_or_google_pay | اپل_پی_یا_گوگل_پی |
| visa_or_mastercard | ویزا_یا_مسترکارت |
| card_acceptance | پذیرش_کارت |
| supported_cards_and_currencies | کارت‌ها_و_ارزهای_پشتیبانی‌شده |
| fiat_currency_support | پشتیبانی_از_ارزهای_فیات |
| country_support | پشتیبانی_کشوری |
| atm_support | پشتیبانی_از_خودپرداز |
| edit_personal_details | ویرایش_اطلاعات_شخصی |
| terminate_account | خاتمه_حساب |
| age_limit | محدودیت_سن |
| card_linking | اتصال_کارت |
| disposable_card_limits | محدودیت‌های_کارت_یکبارمصرف |

</details>

## Translation methodology

Persian translations were produced in two phases:

1. **Machine translation (current phase).** Every English utterance was translated to Persian via the DeepSeek LLM API (chat completion endpoint), with each request conditioned on the utterance's ground-truth intent label to keep translations consistent with the correct banking meaning for short or ambiguous queries. 
2. **Human review and refinement (in progress).** Machine-translated samples and their intent assignments are being manually reviewed and corrected for fluency, naturalness, and semantic fidelity to the original English/intent. This repository will be updated as the review pass progresses; see [Status](#status) below.

## Status

- [x] Machine translation of train / dev / test splits (DeepSeek API)
- [ ] Human review and correction pass
- [ ] Final quality validation / release tag

⚠️ **Note:** Until the review pass is complete, `text_fa` fields should be treated as raw machine-translation output and may contain translation errors, unnatural phrasing, or (rarely) failed/empty translations.

## Usage

```python
import json

with open("train_fa.json", encoding="utf-8") as f:
    train = json.load(f)

print(train[0])
# {'id': 0, 'intent': 'card_arrival', 'text_en': '...', 'text_fa': '...'}
```

## License

<!-- Match this to the license of the original Banking77 dataset (CC BY 4.0) plus your own terms for the Persian translations, or update as appropriate. -->
This dataset is derived from Banking77, released under CC BY 4.0. The Persian translations in this repository are released under the same license unless noted otherwise.

## Citation

If you use this dataset, please cite the original Banking77 paper and the TEXTOIR toolkit used for the data splits:

```bibtex
@inproceedings{casanueva2020banking77,
    title = {Efficient Intent Detection with Dual Sentence Encoders},
    author = {Casanueva, I{\~n}igo and Tem{\v{c}}inas, Tadas and Gerz, Daniela and Henderson, Matthew and Vuli{\'c}, Ivan},
    booktitle = {Proceedings of the 2nd Workshop on Natural Language Processing for Conversational AI},
    year = {2020}
}

@inproceedings{zhang2021textoir,
    title = {TEXTOIR: An Integrated and Visualized Platform for Text Open Intent Recognition},
    author = {Zhang, Hanlei and Li, Xiaoteng and Xu, Hua and Zhang, Panpan and Zhao, Kang and Gao, Kai},
    booktitle = {Proceedings of the 59th Annual Meeting of the Association for Computational Linguistics: System Demonstrations},
    year = {2021}
}
```

## Acknowledgements

- [PolyAI Banking77](https://huggingface.co/datasets/banking77) for the original English dataset.
- [TEXTOIR](https://github.com/thuiar/TEXTOIR) for the train/dev/test split methodology followed here.
