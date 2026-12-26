# Tajná zpráva

Čtečka zašifrovaných zpráv z aplikace **QR Pult** pro Flipper Zero.

**Stránka:** https://matkoknihkupectvosk-coder.github.io/TAJNA-ZPRAVA/

1. Naskenujte QR kód z displeje Flipperu, nebo k němu přiložte telefon (NFC).
2. Zadejte heslo, které Vám odesílatel řekl.

Zpráva se odemyká přímo v prohlížeči. Stránka nic neukládá a nic neodesílá, zašifrovaný text je jen v části odkazu za znakem `#`, kterou prohlížeč serveru neposílá.

Šifrování: PBKDF2-HMAC-SHA256 (20 000 kol), ChaCha20 a HMAC-SHA256. Čtení QR kódů z fotek: [jsQR](https://github.com/cozmo/jsQR), licence Apache 2.0.


## Vizitky, pozvánky a texty přes NFC

Stránka [`v/`](https://matkoknihkupectvosk-coder.github.io/TAJNA-ZPRAVA/v/) ukáže vizitku, pozvánku nebo text, který Flipper pošle přes NFC, a nabídne uložení do kontaktů či kalendáře. Údaje jsou také jen za znakem `#`, takže se na server neposílají. Nejsou ale šifrované: přečte je každý, kdo odkaz dostane.

## Pečeť

Stránka [`P/`](https://matkoknihkupectvosk-coder.github.io/TAJNA-ZPRAVA/P/) ověřuje digitální podpisy z aplikace **Pečeť** pro Flipper Zero (Ed25519, soubory přes SHA-256). Podpis i soubor kontroluje přímo prohlížeč, nic se neodesílá. QR kódy k tisku: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), licence MIT.

## Účtenky z Pokladny

Stránka [`K/`](https://matkoknihkupectvosk-coder.github.io/TAJNA-ZPRAVA/K/) ukáže účtenku nebo denní tržbu z aplikace **Pokladna** pro Flipper Zero. Údaje jsou jen za znakem `#`, server je nedostane. Účtenka je přehled nákupu, ne daňový doklad.
