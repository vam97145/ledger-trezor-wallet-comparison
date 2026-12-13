# Ledger vs Trezor: Which Wallet Should You Buy, Does Open Source Matter, and What Does Backup Really Cost? (Every Current Model, Priced and Compared)

Trezor is the cheaper way in. The Safe 3 is $59, and the Safe 5 with a color touchscreen is $129. Ledger's range starts at $69 for the Nano S Plus and runs to $399 for the Stax, with the model most people end up comparing, the Flex, at $249.

The split that matters: if you hold mostly Bitcoin and a couple of majors, and you want to be able to read the firmware yourself, buy Trezor. If you hold assets across many chains, manage them from your phone, and want a screen big enough to actually read a transaction before you approve it, Ledger's touchscreen models are the better fit.

The rest of this guide covers what most comparisons skip: how far each company's open-source claim really goes, what the backup model costs over three years, which models actually have Bluetooth, and where the two lineups are closer than either brand's marketing suggests.

> **Quick picks**
> - Bitcoin-heavy, wants to audit code, lowest price: **Trezor Safe 3 at $59**, or Safe 5 at $129 for the touchscreen.
> - Multi-chain and phone-first: **Ledger Nano X at $99** is the cheapest Bluetooth model in either lineup.
> - Wants a big readable screen: **Ledger Flex at $249**, or the Stax at $399 if the portfolio justifies it.
>
> 👉 [Compare every current Ledger model and its live price](https://shop.ledger.com/pages/hardware-wallets-comparison?r=0be2b547f76e)

## The Ledger lineup, model by model

Five models are listed in Ledger's shop. The security element is where the spec sheets get sloppy, so it's worth stating plainly: the Nano X uses an ST33J2M0 chip certified to CC EAL5+, and every other current model carries an EAL6+ chip.

| Model | Screen and connection | Secure element | Price | Buy |
| --- | --- | --- | --- | --- |
| Nano S Plus | 1.1" OLED, buttons. USB-C only, **no Bluetooth, no iOS support** | CC EAL6+ | $69 | [Check availability](https://shop.ledger.com/pages/hardware-wallets-comparison?r=0be2b547f76e) |
| Nano X | 1.1" OLED, buttons. USB-C + Bluetooth | CC EAL5+ (ST33J2M0) | $99 | [View the Nano X](https://shop.ledger.com/products/ledger-nano-x?r=0be2b547f76e) |
| Nano Gen5 | 2.8" monochrome E Ink touch. USB-C + Bluetooth + NFC | CC EAL6+ | $179 | [View the Nano Gen5](https://shop.ledger.com/products/ledger-nano-gen5?r=0be2b547f76e) |
| Flex | 2.8" E Ink touch, Gorilla Glass. USB-C + Bluetooth 5.2 + NFC | CC EAL6+ (ST33K1M5) | $249 | [View the Flex](https://shop.ledger.com/products/ledger-flex/graphite?r=0be2b547f76e) |
| Stax | 3.7" curved E Ink touch. USB-C + Bluetooth + NFC + wireless charging | CC EAL6+ | $399 | [See Stax pricing](https://shop.ledger.com/pages/hardware-wallets-comparison?r=0be2b547f76e) |

Two things to know before you pick from that table. The Nano S Plus is the only model that can't talk to a phone at all, and Ledger states it doesn't support iOS. And the shop runs bundle listings that include a bitcoin credit with purchase, so the number at checkout can differ from the headline figure. Confirm the line items on the product page before you pay.

Ledger was founded in 2014 and reports more than 8 million devices sold. Through the Ledger Wallet app it covers over 15,000 assets across 50+ blockchains, and the app connects to 50+ third-party services for buying, selling, staking and earning.

## Trezor's three models, side by side

Trezor's current range is simpler. SatoshiLabs incorporated in 2013 and shipped the Model One in July 2014; the company reports over 1 million units sold. Safe 3, Safe 5 and Safe 7 all use a certified secure element, and only the newest one has Bluetooth.

| Model | Price | Screen | Connection | Secure element | Backup |
| --- | --- | --- | --- | --- | --- |
| Safe 3 | $59 | 0.96" OLED, buttons | USB-C only | CC EAL6+ (OPTIGA Trust M) | 12/20/24-word, multi-share |
| Safe 5 | $129 | 1.54" color touch, haptic | USB-C only | CC EAL6+ (OPTIGA Trust M) | 12/20/24-word, multi-share |
| Safe 7 | $249 | 2.5" color touch | USB-C + Bluetooth | Dual: OPTIGA Trust M + TROPIC01 | 12/20/24-word, multi-share |

The lack of Bluetooth on the Safe 3 and Safe 5 is the detail that sends phone-first users to Ledger. If you want a Trezor that pairs with a phone, the Safe 7 is the only option, and it costs the same as a Ledger Flex.

## Open source: where the two companies genuinely diverge

Trezor publishes its firmware on GitHub under GPL-3.0, so the code running on the device can be read and audited by anyone. Trezor also says it uses its OPTIGA Trust M secure element without requiring non-disclosure agreements, which means the chip integration isn't hidden behind a vendor contract.

Ledger's position is narrower. The Ledger Wallet app is open source under MIT. The device OS is, in Ledger's own words, "partially reviewable and verifiable," and the company says its agreement with the chip maker "legally prevents us from exposing the low-level code that talks to the hardware blocks of the Secure Element." That's a contractual limit, not a marketing dodge, and it isn't going to change.

So the practical test is what you want to be able to verify. If your concern is that a vendor could ship firmware you have no way to inspect, Trezor is the only one of the two that answers it, and Ledger can't match that today. If your concern is a stolen device or malware swapping the address shown on your screen, a certified secure element plus on-device transaction decoding addresses it, and both companies now ship that.

## Backup is the cost that shows up later

Ledger's default is a standard 24-word Secret Recovery Phrase. Every new Ledger touchscreen device (Nano Gen5, Flex, Stax) also ships with a Ledger Recovery Key: a PIN-protected physical card with its own secure element that you tap against the device and unlock with a PIN to restore access. It's included, not an add-on.

Ledger Recover is the optional paid layer on top. It encrypts your seed, splits it into three fragments, and places them with three separate custodians: Coincover, Ledger and EscrowTech. Any two fragments restore the wallet, and recovery requires identity verification. When it launched in May 2023 at $9.99 a month, the ID requirement drew sharp criticism, and CoinDesk reported Ledger's response that the service is optional and not a backdoor. At that launch rate, three years of Recover would cost $359.64, more than a Flex. It is opt-in and off by default, so if you never subscribe, your backup cost is zero. Check the Recover page for the current rate before you factor it into a decision.

Trezor goes the other way by default. Its Advanced Multi-share Backup uses the SLIP-39 Shamir standard and, since June 2024, has been the default backup type on Safe devices. You split the backup into shares and need a threshold of them to recover, with Trezor Keep Metal available for a metal copy. There's no subscription attached.

One limitation to plan around: a 20-word Trezor backup restores only on Trezor and compatible wallets. If you think you might switch brands later, use a 12- or 24-word BIP-39 backup, which moves between manufacturers.

Both designs share a property worth understanding. Multi-share splits where the backup is stored, not how signing works: at signing time the full key is reassembled inside the device. Whoever finds enough of your backup owns the coins.

👉 [Read the current Ledger Recover price and terms](https://shop.ledger.com/pages/ledger-recover?r=0be2b547f76e)

## Screens, blind signing, and what the secure element is doing

On the Flex, the 2.8" E Ink touchscreen is driven directly by the EAL6+ secure element, the same chip that signs. Ledger's Transaction Check simulates the outcome of a transaction and flags known threat patterns before you confirm, and Clear Signing renders the details in plain language on that screen. When a transaction can't be decoded, the device shows a warning and only the raw hash, which is the blind-signing case you want to notice.

Ledger argues that because one chip both signs and drives the display, there's no layer between what you see and what you approve, and that Trezor's design places display and signing outside the security boundary. That's a vendor argument, not a neutral finding. Independent comparisons tend to call the security gap close to a draw now that both lineups ship certified elements, with the real differences sitting in openness and recovery.

Trezor's Safe 5 shows transaction details on a 1.54" color touchscreen with haptic feedback and supports clear signing on supported dApps, so you're still confirming on the device rather than on a computer. Ledger also describes Trezor's firmware as monolithic, with apps, interface, coin support and key management running in one shared trusted environment, which it says offers less structural isolation. Trezor's counter is that you can read all of it.

👉 [See the Flex's screen and secure element specs](https://shop.ledger.com/products/ledger-flex/graphite?r=0be2b547f76e)

## Which one should you buy?

**Mostly Bitcoin and a few majors, and you want to check the code.** Trezor Safe 3 at $59, or Safe 5 at $129 if you want the touchscreen. Accept that both are USB-C only; if you need phone pairing, the Safe 7 at $249 is the entry point.

**Assets spread across many chains, managed from a phone.** Ledger Nano X at $99 is the cheapest way to get Bluetooth in either lineup, with the caveat that it uses the older EAL5+ chip. If the screen matters more than the $150 difference, the Flex at $249 is the model to buy.

**A portfolio large enough that readability is a security feature.** Ledger Flex or Stax. The Stax's 3.7" curved display is the clearest in either range, and it adds wireless charging and a customizable lock screen.

**You want a physical offline backup in the box and no subscription.** Ledger's touchscreen models include the Recovery Key; Trezor's equivalent is metal backup hardware sold separately, and its multi-share backup is free.

## Three things to get right before you order

Buy from the official store or an authorized reseller. Never buy a used or pre-opened device, and never accept one that arrives with a recovery phrase already filled in. Ledger's 2020 customer data breach exposed contact details, not funds or keys, and it turned its customer list into a lasting phishing target. Neither company will ever ask for your 24 words by email, chat or phone.

Send a small test amount first, confirm it arrives, then move the rest.

## FAQ

**Has Ledger ever been hacked?**
No confirmed real-world attack has extracted private keys from Ledger or Trezor devices. Ledger's internal attack lab, Ledger Donjon, did find vulnerabilities that allowed key extraction from Trezor devices in controlled laboratory conditions requiring physical access. Those were disclosed to Trezor in November 2018 and fixed in Trezor One firmware 1.8.0 on 27 February 2019 and Model T firmware 2.1.0 on 6 March 2019.

**Can I restore a Trezor backup on a Ledger?**
A 12- or 24-word BIP-39 backup, yes. A 20-word Trezor backup or a SLIP-39 multi-share backup, no; those restore only on Trezor and compatible wallets. This is the strongest argument for sticking with one brand once you've set up a seed.

**Do I have to buy Ledger Recover?**
No. It's opt-in, off by default, and requires identity verification if you do subscribe. The Recovery Key card that ships with new touchscreen models is a separate, non-subscription offline backup.

**Can I use a Ledger Nano S Plus with an iPhone?**
No. It's cable-only and Ledger states it doesn't support iOS. For iPhone use, pick a Bluetooth model: Nano X, Nano Gen5, Flex or Stax.

**Can both brands update firmware?**
Yes. Both ship firmware updates that patch discovered issues, which is why the 2019 Trezor fixes reached existing devices rather than requiring new hardware.

## The rule I'd use

Buy Trezor if reading the firmware yourself is a requirement you won't compromise on, and pick the Safe 5 at $129 unless phone pairing is essential. Buy Ledger if you hold across many chains, want Bluetooth without paying $249, and value a screen you can read at a glance; the Flex at $249 is the sweet spot, and the Nano X at $99 covers phone-first users on a budget.

Before you pay, confirm two things on the product page: the current price after any bundle credit, and whether the model you chose connects to the phone you actually own.

👉 [Start at the Ledger shop and pick your model](https://shop.ledger.com/?r=0be2b547f76e)
