# QR2M (Quantum Random Rust Mnemonic)

![](https://github.com/control-owl/QR2M/blob/master/res/logo/logo.svg)

**QR2M** is a **cryptographic key generator** built with **Rust** and latest **GTK4**. 

It supports generating secure addresses for +250 crypto coins.

## Key Features

Designed with versatility in mind, QR2M allows entropy generation from multiple sources: 

- Random Number Generator (RNG)
- Quantum Random Number Generator (QRNG) from ANU(**)
- User-supplied files for custom entropy(***)

## Security Recommendations

To enhance security, use a mnemonic passphrase—up to 65,535 characters—which can strengthen low-entropy sources.

## Future Development

While it is not a cryptocurrency wallet yet, it lays the groundwork for potential RPC connection support in future updates.

## Localization
Application is translated to 

* English (EN)
* German (DE)
* Croatian (HR)

---

(**) ANU QRNG is disabled by default. It can be enabled in settings. I do not recommend that you use it for you wallet generation!!! or wait until I implement my new protocol. For now, you can just play with it. ANU gives you one request per 2 minutes. More about ANU in ANU wiki section (later).

(***) As file, you can input anything. No limit from my side, but if you try to input empty file, your entropy will not be high. Please chose you files carefully.