# Changelog

## [2.5.0](https://github.com/gengjiawen/os-init/compare/v2.4.0...v2.5.0) (2026-12-09)


### Features

* restrict Clash sniffer to TLS and HTTP ports ([#61](https://github.com/gengjiawen/os-init/issues/61)) ([1b0a943](https://github.com/gengjiawen/os-init/commit/1b0a943a88b21aaf10eb60a34049e2807f734c27))

## [2.4.0](https://github.com/gengjiawen/os-init/compare/v2.3.0...v2.4.0) (2026-11-27)


### Features

* migrate OpenCode config to v2 and install @opencode/cli ([0e1c9e6](https://github.com/gengjiawen/os-init/commit/0e1c9e635017891e20c247af1cedc06a7eed6b7c))

## [2.3.0](https://github.com/gengjiawen/os-init/compare/v2.2.0...v2.3.0) (2026-11-18)


### Features

* point Codex at the gateway model catalog and default to gpt-6.2-sol ([3098c21](https://github.com/gengjiawen/os-init/commit/3098c2140f5974bc74b3f686d8ceedf301ab5af1))

## [2.2.0](https://github.com/gengjiawen/os-init/compare/v2.1.1...v2.2.0) (2026-11-17)


### Features

* keep Claude sessions for 370 days and compact at 178k ([#57](https://github.com/gengjiawen/os-init/issues/57)) ([757f75b](https://github.com/gengjiawen/os-init/commit/757f75bf02063dc43ee7c0565e6e620820532ece))

## [2.1.1](https://github.com/gengjiawen/os-init/compare/v2.1.0...v2.1.1) (2026-10-08)


### Bug Fixes

* stop Claude Code auto-mode classifier warning on the gateway ([#55](https://github.com/gengjiawen/os-init/issues/55)) ([8f2470f](https://github.com/gengjiawen/os-init/commit/8f2470fbbfeb5d0e369b491285d2f97d70294dc6))

## [2.1.0](https://github.com/gengjiawen/os-init/compare/v2.0.0...v2.1.0) (2026-09-30)


### Features

* raise Codex auto-compact limit to 156k ([#54](https://github.com/gengjiawen/os-init/issues/54)) ([0656770](https://github.com/gengjiawen/os-init/commit/06567700c397a6161801a50f007c5cadc888b852))
* switch Codex default model to gpt-6.1-sol ([#52](https://github.com/gengjiawen/os-init/issues/52)) ([befd1a8](https://github.com/gengjiawen/os-init/commit/befd1a8ab1f1c9ced7aa7e6315357f81ed20f7d0))

## [2.0.0](https://github.com/gengjiawen/os-init/compare/v1.28.1...v2.0.0) (2026-09-29)


### ⚠ BREAKING CHANGES

* replace set-raycast-ai with set-tinycast ([#48](https://github.com/gengjiawen/os-init/issues/48))

### Features

* enable Claude 1M context and stop forcing max effort level ([#50](https://github.com/gengjiawen/os-init/issues/50)) ([123f044](https://github.com/gengjiawen/os-init/commit/123f0446abff37f0b38b629159011b66d9847910))
* replace set-raycast-ai with set-tinycast ([#48](https://github.com/gengjiawen/os-init/issues/48)) ([2c4bc52](https://github.com/gengjiawen/os-init/commit/2c4bc52983dfbe3035721da5bdb62b01ec536a85))

## [1.28.1](https://github.com/gengjiawen/os-init/compare/v1.28.0...v1.28.1) (2026-09-15)


### Bug Fixes

* add pnpm global bin dir to PATH ([#45](https://github.com/gengjiawen/os-init/issues/45)) ([cfc175a](https://github.com/gengjiawen/os-init/commit/cfc175ac1559ccfe1d00ce136378e0139c531802))
* assert pnpm bin PATH entry with forward slash in tests ([#47](https://github.com/gengjiawen/os-init/issues/47)) ([1b10b41](https://github.com/gengjiawen/os-init/commit/1b10b419025fc1b7f5d7c1249b75653e013e37f6))

## [1.28.0](https://github.com/gengjiawen/os-init/compare/v1.27.0...v1.28.0) (2026-07-16)


### Features

* add actor authorization header to Codex config ([81d4bd1](https://github.com/gengjiawen/os-init/commit/81d4bd1aa621a6dd426772c11d3cb0a38e937e7e))

## [1.27.0](https://github.com/gengjiawen/os-init/compare/v1.26.3...v1.27.0) (2026-07-13)


### Features

* bump default Codex model to gpt-5.6-sol ([710f188](https://github.com/gengjiawen/os-init/commit/710f1887607b50027d653d2b910ed48d45d7353e))

## [1.26.3](https://github.com/gengjiawen/os-init/compare/v1.26.2...v1.26.3) (2026-06-18)


### Bug Fixes

* disable codex update check on startup ([43a4c68](https://github.com/gengjiawen/os-init/commit/43a4c68eede37d2b5d73ee199d8dded86f6a61b9))
* use codex bearer token config ([38a49de](https://github.com/gengjiawen/os-init/commit/38a49de58af44040507ee87205f326a5fa5eeacb))

## [1.26.2](https://github.com/gengjiawen/os-init/compare/v1.26.1...v1.26.2) (2026-06-11)


### Bug Fixes

* set codex reasoning effort to high ([0211fab](https://github.com/gengjiawen/os-init/commit/0211fab79a984ba7b12ead089ce80aa3cf1116d8))

## [1.26.1](https://github.com/gengjiawen/os-init/compare/v1.26.0...v1.26.1) (2026-06-05)


### Bug Fixes

* source bashrc from bash_profile on macOS ([8f5c9ae](https://github.com/gengjiawen/os-init/commit/8f5c9ae43e122766399d7a8584b91afabf5b9b7b))
* update vulnerable dependencies ([88eb62b](https://github.com/gengjiawen/os-init/commit/88eb62b2ce5706823c87f1dd1d827b10461a42c1))
* use dot nameservers for clash ([1b72d01](https://github.com/gengjiawen/os-init/commit/1b72d0138487173252d2b7ec295727317b4a8d34))

## [1.26.0](https://github.com/gengjiawen/os-init/compare/v1.25.0...v1.26.0) (2026-05-25)


### Features

* disable claude attribution header ([143f161](https://github.com/gengjiawen/os-init/commit/143f161d71f5b1b4984f3a6513081c8b66b6aa4b))


### Bug Fixes

* add system DNS to mihomo template ([37c844e](https://github.com/gengjiawen/os-init/commit/37c844e36837b191af00092c1538b10351b87a37))
* persist claude pnpm build approval ([dd10751](https://github.com/gengjiawen/os-init/commit/dd1075168f9e82a35b31049e2f61a64ba009812b))
* update mihomo sniffer config ([54df04d](https://github.com/gengjiawen/os-init/commit/54df04d48219041c0b4ab867cb80150f81639396))

## [1.25.0](https://github.com/gengjiawen/os-init/compare/v1.24.0...v1.25.0) (2026-05-19)


### Features

* add disable-ts-extension command ([26c8d38](https://github.com/gengjiawen/os-init/commit/26c8d389f5524eebf27fb0e16f92f1a800d53b73))


### Bug Fixes

* **codex:** Windows TOML parse failure in model_catalog_json merge ([#38](https://github.com/gengjiawen/os-init/issues/38)) ([86375a8](https://github.com/gengjiawen/os-init/commit/86375a89aff460d3b367a4f2af9a5205abc0570e))

## [1.24.0](https://github.com/gengjiawen/os-init/compare/v1.23.1...v1.24.0) (2026-04-29)


### Features

* add CLAUDE_CODE_EFFORT_LEVEL setting to user settings template ([a32c352](https://github.com/gengjiawen/os-init/commit/a32c3520236bb5511a33ddc586107861ea6dfabb))

## [1.23.1](https://github.com/gengjiawen/os-init/compare/v1.23.0...v1.23.1) (2026-04-24)


### Bug Fixes

* allow claude postinstall with pnpm ([f494b78](https://github.com/gengjiawen/os-init/commit/f494b78134025992863a2272432d64348fd4532e))

## [1.23.0](https://github.com/gengjiawen/os-init/compare/v1.22.0...v1.23.0) (2026-04-24)


### Features

* bump default Codex model to gpt-5.5 ([7104f50](https://github.com/gengjiawen/os-init/commit/7104f50d2e3af71e48aa0e88306b36d686fffb42))


### Bug Fixes

* combine set-agents dependency installs ([5edbad1](https://github.com/gengjiawen/os-init/commit/5edbad1689d834cb8ead4cfc8e05a15e015c2c2f))

## [1.22.0](https://github.com/gengjiawen/os-init/compare/v1.21.0...v1.22.0) (2026-04-17)


### Features

* **codex:** set model reasoning effort to xhigh ([41d1b75](https://github.com/gengjiawen/os-init/commit/41d1b75536646ccda8bb6b509de88cd2152be3b7))
* **set-agents:** include OpenCode only with --full ([92e01b4](https://github.com/gengjiawen/os-init/commit/92e01b4aea467bcd42cc6ae922147b383e1fc4ad))


### Bug Fixes

* remove service tier from codex config ([f618abd](https://github.com/gengjiawen/os-init/commit/f618abd92a877d457006fae1765ed6f3fe323a29))
* remove unused service_tier configuration from Codex TOML template ([bfa6f1a](https://github.com/gengjiawen/os-init/commit/bfa6f1a091e9e5bb2b733dacee2247fda457918b))

## [1.21.0](https://github.com/gengjiawen/os-init/compare/v1.20.0...v1.21.0) (2026-03-31)


### Features

* limit claude code context defaults ([bc40196](https://github.com/gengjiawen/os-init/commit/bc40196bbb4be0187ebbd2ed6a695808636b3554))

## [1.20.0](https://github.com/gengjiawen/os-init/compare/v1.19.0...v1.20.0) (2026-03-27)


### Features

* add more opencode models ([e04e0d1](https://github.com/gengjiawen/os-init/commit/e04e0d1fc52b7a93cf51436d23c82b1e725daff6))


### Bug Fixes

* add Claude nonessential traffic env ([9bf1bac](https://github.com/gengjiawen/os-init/commit/9bf1bac9f09e8c9a3e8c740834a1d5ad7986f1b9))
* CI ([166259f](https://github.com/gengjiawen/os-init/commit/166259f104bdda2dc57cd4678d9e03d739c472a9))
* use absolute codex model catalog path on windows ([fb8f19f](https://github.com/gengjiawen/os-init/commit/fb8f19f8f6b3de437b2192e57ec7e7fe1e48ee5a))

## [1.19.0](https://github.com/gengjiawen/os-init/compare/v1.18.1...v1.19.0) (2026-03-19)


### Features

* refresh codex model catalog during setup ([9ed724a](https://github.com/gengjiawen/os-init/commit/9ed724accda9901a813bb9265895db6879d406bb))


### Bug Fixes

* add model metadata to opencode config ([59ade2c](https://github.com/gengjiawen/os-init/commit/59ade2c9e9daa307de56d30968a1c3e8977ea945))

## [1.18.1](https://github.com/gengjiawen/os-init/compare/v1.18.0...v1.18.1) (2026-03-16)


### Bug Fixes

* set codex compact threshold to 128k ([634e5c2](https://github.com/gengjiawen/os-init/commit/634e5c2fef634aeca50f882108857be3f1298219))

## [1.18.0](https://github.com/gengjiawen/os-init/compare/v1.17.0...v1.18.0) (2026-03-13)


### Features

* add clash config generator ([b9f46b4](https://github.com/gengjiawen/os-init/commit/b9f46b4366955a0cfb8c6337a9956d3461d673f6))
* add optional mihomo downloader ([632d502](https://github.com/gengjiawen/os-init/commit/632d50234c2a6119f989dd39feb89b3d4d542514))
* print pm2 command for clash setup ([c4a3a81](https://github.com/gengjiawen/os-init/commit/c4a3a81eaa992816d1d54fdd019e7479bccbc2fb))


### Bug Fixes

* stabilize mihomo download test across platforms ([#28](https://github.com/gengjiawen/os-init/issues/28)) ([006b748](https://github.com/gengjiawen/os-init/commit/006b7481fe5c0e60628547bb22bfa357c8502bea))

## [1.17.0](https://github.com/gengjiawen/os-init/compare/v1.16.0...v1.17.0) (2026-03-07)


### Features

* add plan_mode_reasoning_effort to Codex config template ([e2b8192](https://github.com/gengjiawen/os-init/commit/e2b8192fe88b64dcd0b43a7026befe6ffd87ca52))

## [1.16.0](https://github.com/gengjiawen/os-init/compare/v1.15.0...v1.16.0) (2026-03-06)


### Features

* update Codex default model to gpt-5.4 ([e9a17c2](https://github.com/gengjiawen/os-init/commit/e9a17c27883782fa85495fa14f0df7b90cf4c04d))

## [1.15.0](https://github.com/gengjiawen/os-init/compare/v1.14.1...v1.15.0) (2026-03-04)


### Features

* add glm and kimi models to opencode template ([597379d](https://github.com/gengjiawen/os-init/commit/597379db82169f068b4732e71ccba4631e58c951))
* add opencode setup and update agents installer ([b62d83d](https://github.com/gengjiawen/os-init/commit/b62d83d925cb11bd2fff1465a3936c17706b1267))

## [1.14.1](https://github.com/gengjiawen/os-init/compare/v1.14.0...v1.14.1) (2026-02-28)


### Bug Fixes

* stabilize claude config tests on windows ([49e72ac](https://github.com/gengjiawen/os-init/commit/49e72ac4750629df0b915fff04ea481d8787ffa9))
* update Codex reasoning effort from high to xhigh ([459659f](https://github.com/gengjiawen/os-init/commit/459659f455b99de5f6b662a19a9b2dccdc482ec2))

## [1.14.0](https://github.com/gengjiawen/os-init/compare/v1.13.1...v1.14.0) (2026-02-26)


### Features

* configure vscode claude plugin during set-cc ([f3a6743](https://github.com/gengjiawen/os-init/commit/f3a67431ada64a806960f7727d227937386fb02d))

## [1.13.1](https://github.com/gengjiawen/os-init/compare/v1.13.0...v1.13.1) (2026-02-12)


### Bug Fixes

* update Codex model version in config template from gpt-5.2 to gpt-5.3-codex ([e5fca74](https://github.com/gengjiawen/os-init/commit/e5fca74bf8e18d97f1d70eb75b07c964804816e5))

## [1.13.0](https://github.com/gengjiawen/os-init/compare/v1.12.0...v1.13.0) (2026-01-26)


### Features

* add --full to include gemini in set-agents ([defdaca](https://github.com/gengjiawen/os-init/commit/defdaca67c0cea3d2d449a68b69080f68cf6f771))

## [1.12.0](https://github.com/gengjiawen/os-init/compare/v1.11.0...v1.12.0) (2026-01-05)


### Features

* add command to setup all AI agents with configuration and dependency installation ([122973e](https://github.com/gengjiawen/os-init/commit/122973e87767713ac6f9a36d0197e53f98f0b323))
* add Gemini CLI setup command and configuration management ([9d8400a](https://github.com/gengjiawen/os-init/commit/9d8400acb48a4da3e0688b60d69f9ed1b1353b8d))

## [1.11.0](https://github.com/gengjiawen/os-init/compare/v1.10.0...v1.11.0) (2025-12-31)


### Features

* update model version in Codex config template from gpt-5.1 to gpt-5.2 ([56c36d3](https://github.com/gengjiawen/os-init/commit/56c36d3da5c3732100c090c4df3318b5cdd003cf))

## [1.10.0](https://github.com/gengjiawen/os-init/compare/v1.9.1...v1.10.0) (2025-12-06)


### Features

* add command to set up Fish shell import script ([8418406](https://github.com/gengjiawen/os-init/commit/841840694783a1264733b7b8415cdb12d2bb21fa))
* add dev tun to setup ([a373417](https://github.com/gengjiawen/os-init/commit/a373417ca60f0f1554c85c06d73c017bc722fdf3))
* add ownership fix for gitpod user config and cache in init script ([dd3720c](https://github.com/gengjiawen/os-init/commit/dd3720cd0a57b603d1cc74179187669e3659ae82))
* persist ssh host keys via init script and mount gitconfig ([dbaabe9](https://github.com/gengjiawen/os-init/commit/dbaabe98ca44aa3e1cdb29deb12f700a4b559fb5))

## [1.9.1](https://github.com/gengjiawen/os-init/compare/v1.9.0...v1.9.1) (2025-11-26)


### Bug Fixes

* update unzip-url package version to 1.1.0 in package.json and pnpm-lock.yaml ([e800522](https://github.com/gengjiawen/os-init/commit/e8005229e0a4d28a91e0c82aceec4e41150ec8dc))

## [1.9.0](https://github.com/gengjiawen/os-init/compare/v1.8.0...v1.9.0) (2025-11-21)


### Features

* bump codex base model ([498bcc3](https://github.com/gengjiawen/os-init/commit/498bcc3b1e8a787ee61531b314c792127cd6c80b))

## [1.8.0](https://github.com/gengjiawen/os-init/compare/v1.7.1...v1.8.0) (2025-11-10)


### Features

* bump andoid tool version ([e54ef83](https://github.com/gengjiawen/os-init/commit/e54ef835b9a4baa03f89cfca651b0d032364734b))
* refine default sdk home ([690d4ef](https://github.com/gengjiawen/os-init/commit/690d4efdeec1b96da2296e1275cfa2898382fea2))

## [1.7.1](https://github.com/gengjiawen/os-init/compare/v1.7.0...v1.7.1) (2025-11-09)


### Bug Fixes

* android CI ([#12](https://github.com/gengjiawen/os-init/issues/12)) ([535b011](https://github.com/gengjiawen/os-init/commit/535b0115b513902ceb6fd9ef98bcb8338ac9972e))

## [1.7.0](https://github.com/gengjiawen/os-init/compare/v1.6.0...v1.7.0) (2025-11-09)


### Features

* add setup android sdk ([cb18d40](https://github.com/gengjiawen/os-init/commit/cb18d40e53e312b0aedc66a9cde6738bc2f4f1ba))

## [1.6.0](https://github.com/gengjiawen/os-init/compare/v1.5.1...v1.6.0) (2025-10-25)


### Features

* update Docker configuration to expose additional ports for development ([c1f0be1](https://github.com/gengjiawen/os-init/commit/c1f0be1f5f7559a32cbb2e5f1a829fd79f85d910))


### Bug Fixes

* set-dev build issues ([728c0e9](https://github.com/gengjiawen/os-init/commit/728c0e9964d19cdd7624a7e9c5f2e68efaf4858f))

## [1.5.1](https://github.com/gengjiawen/os-init/compare/v1.5.0...v1.5.1) (2025-10-25)


### Bug Fixes

* add 'ip' dependency to package.json ([195b0d0](https://github.com/gengjiawen/os-init/commit/195b0d06b158962d57060336629e0666b726b9d9))
* add repository information to package.json ([441f752](https://github.com/gengjiawen/os-init/commit/441f7525a44af7a96b0f2916e2228439e89bb1d7))

## [1.5.0](https://github.com/gengjiawen/os-init/compare/v1.4.0...v1.5.0) (2025-10-25)


### Features

* add dev environment setup command and update dependencies ([3bd05ae](https://github.com/gengjiawen/os-init/commit/3bd05aec3ba20c55e0b2323fb0da390eb4de539d))

## [1.4.0](https://github.com/gengjiawen/os-init/compare/v1.3.2...v1.4.0) (2025-10-25)


### Features

* add Raycast AI configuration setup and command ([b5d64d4](https://github.com/gengjiawen/os-init/commit/b5d64d4fa65dddf739b7b3b6e50ce3f94346538a))


### Bug Fixes

* format ([ad7cc79](https://github.com/gengjiawen/os-init/commit/ad7cc791efb1437c2eaae916fe3ba43bc545b355))

## [1.3.2](https://github.com/gengjiawen/os-init/compare/v1.3.1...v1.3.2) (2025-10-19)


### Bug Fixes

* release process  again ([d436b08](https://github.com/gengjiawen/os-init/commit/d436b0891c4ce2262339b2b36107a5c65abdbf83))

## [1.3.1](https://github.com/gengjiawen/os-init/compare/v1.3.0...v1.3.1) (2025-10-19)


### Bug Fixes

* release process ([a833c10](https://github.com/gengjiawen/os-init/commit/a833c1046247bb033a286d6173f493c1984f1150))

## 1.3.0 (2025-10-19)


### Features

* add cc support ([6bf77d8](https://github.com/gengjiawen/os-init/commit/6bf77d8d01b24babfa8c61e14cb1600b5efea309))
* bump deps and updatete cchoco scritp ([f47c982](https://github.com/gengjiawen/os-init/commit/f47c982e163c8396ef579becd869ae0ae0124c2c))
* support codex ([1b95737](https://github.com/gengjiawen/os-init/commit/1b957378dbfce4945aea74f3d84326dc5e657cc6))
* update configuration handling for Claude integration and enhance .gitignore ([5c59ed8](https://github.com/gengjiawen/os-init/commit/5c59ed85125e3247c97dd6d339584fe6d9aa63a2))
* update macOS commands ([b1d80cf](https://github.com/gengjiawen/os-init/commit/b1d80cf8fa06360fff2be1e188b7d09cfb2d8479))


### Bug Fixes

* choco install ([9af90d2](https://github.com/gengjiawen/os-init/commit/9af90d299b5865d54b7b3eff467f086dacdd175d))
* correct format-check command to format:check in CI workflow ([3befc98](https://github.com/gengjiawen/os-init/commit/3befc989086cc04da5306b42159bcd2b751451b6))
* publish ([3ea009e](https://github.com/gengjiawen/os-init/commit/3ea009e1634e94e7b8c1801ff6754cb7a5012ccf))


### Miscellaneous Chores

* release 1.3.0 ([588992a](https://github.com/gengjiawen/os-init/commit/588992ab4565e792900e1efa50ebdedca9fca91d))
