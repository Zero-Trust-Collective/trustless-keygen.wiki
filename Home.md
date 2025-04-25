# Welcome to Trustless Key Generation!

This project was borne out of the need for an end-to-end trustless wallet experience. While hardware wallets claim to have secure key generation, there exists a myriad of steps between the hdl development & the physical device ending up in your hands. If even one of these steps can be compromised, the privacy of your keys is at risk before the hardware even touches your hands... The solution? Generate your keys from your own entropy, in a fully air-gapped setup (enter trustless-keygen). This project generates a mneumonic from user provided entropy, with direct support for D6 rolls as an entropy source. 

## Development Priorities

- Easy to verify
  - Minimal codebase with as few imports as possible. Ideally this can be run as no_std.
- Provable correctness
  - Thoroughly tested, all logic should be linked to its source of truth (bip-39)

## Contributing

This project is in its conception, we are very open to suggestions. Please open an issue or post a discussion with anything you would like to share or suggest.
