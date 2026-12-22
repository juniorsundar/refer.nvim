# Changelog

## [0.8.0](https://github.com/juniorsundar/refer.nvim/compare/v0.7.1...v0.8.0) (2026-12-22)


### Features

* add blink native-module prepare hook ([e813a00](https://github.com/juniorsundar/refer.nvim/commit/e813a0075c4646473d5a5609dddf51c37901c3ca))
* Support enabling multi-selection as an opt ([18cf203](https://github.com/juniorsundar/refer.nvim/commit/18cf20330cfc2491fcd4b3fa3e8b9f34baf4ef0b))


### Bug Fixes

* **blink:** Support for v2.X verified ([bebaa2b](https://github.com/juniorsundar/refer.nvim/commit/bebaa2bd27a8a26d9460abd92174b505e23e7666))
* Do not prompt download blink if `default_sorter` isn't ([2ac0669](https://github.com/juniorsundar/refer.nvim/commit/2ac06690fc3f1de758c128453936c5d91d64fcc1))
* Support for vim.ui.to/from_fname for newer versions ([52043a8](https://github.com/juniorsundar/refer.nvim/commit/52043a842d928fee4944e71365444cb048d951e6))
* **ui:** Add a space after the prompt ([7df4c4a](https://github.com/juniorsundar/refer.nvim/commit/7df4c4ae90e567adcaf82811c112195c315fe212))
* **ui:** Move pop-up floats out of the way ([0e68f4b](https://github.com/juniorsundar/refer.nvim/commit/0e68f4b487002fd180f36e12882f835e989d9c0f))
* verify line_count before buffer switch to avoid out-of-bounds error ([e280c5a](https://github.com/juniorsundar/refer.nvim/commit/e280c5a83cf728001a5bd820a9efc4eaa9ce30d2))


### Documentation

* **README:** Add install instructions for `vim.pack` ([ffc21c8](https://github.com/juniorsundar/refer.nvim/commit/ffc21c860bda14e1f324bcb29b6b3a2ec55a3a53))


### Tests

* **blink:** Additional guards for preparation of blink.cmp ([1dd5f2a](https://github.com/juniorsundar/refer.nvim/commit/1dd5f2a2093b2d79049c2069f0ab46a0cac989b0))
* **ui:** Adjust test to account for space after prompt ([4561a68](https://github.com/juniorsundar/refer.nvim/commit/4561a68ab89484620ea7c6e8831795131d05151f))

## [0.7.1](https://github.com/juniorsundar/refer.nvim/compare/v0.7.0...v0.7.1) (2026-05-20)


### Bug Fixes

* **commands:** Sometimes vim closing functions were being interrupted by "Press ENTER..." ([25c3cd0](https://github.com/juniorsundar/refer.nvim/commit/25c3cd04caffd811e5209d10a4585a664089eac6))


### Performance Improvements

* More aggressive gc on async picker close ([60825dc](https://github.com/juniorsundar/refer.nvim/commit/60825dc2515f5a7f58755118cfc9921013d47fa8))


### Tests

* **commands:** Change to nvim_exec2 required changes to test stubs ([bc91990](https://github.com/juniorsundar/refer.nvim/commit/bc91990061ce7610bd1d7a828745e281b1254715))

## [0.7.0](https://github.com/juniorsundar/refer.nvim/compare/v0.6.1...v0.7.0) (2026-05-10)


### Features

* add Resume picker to restore picker & query ([#14](https://github.com/juniorsundar/refer.nvim/issues/14)) ([1ff1fb1](https://github.com/juniorsundar/refer.nvim/commit/1ff1fb1036b24095576cb732728678fd0e1e50f5))
* **builtin:** add Help-tags picker ([#16](https://github.com/juniorsundar/refer.nvim/issues/16)) ([a843f8a](https://github.com/juniorsundar/refer.nvim/commit/a843f8a26c1af95b81e83acdf37997297bc340ad))


### Bug Fixes

* **commands:** Jump to line-number works now ([aabd4f1](https://github.com/juniorsundar/refer.nvim/commit/aabd4f13c3d2e19e5e6d7b24f2aa9d83a8e96e2f))

## [0.6.1](https://github.com/juniorsundar/refer.nvim/compare/v0.6.0...v0.6.1) (2026-04-20)


### Bug Fixes

* LSP client `supports_method` support for v0.12/v0.11 ([14d3953](https://github.com/juniorsundar/refer.nvim/commit/14d39530bae669540e36115392a739c3dcafd62c))
* **lsp:** documentSymbols when multiple servers are attached ([#13](https://github.com/juniorsundar/refer.nvim/issues/13)) ([5f707e4](https://github.com/juniorsundar/refer.nvim/commit/5f707e49ee605b76c3a8b5a1c5364b82b77eb97e))
* **preview:** Handle preview if file not found ([73799b9](https://github.com/juniorsundar/refer.nvim/commit/73799b9c11fdba119ddc3c420260ea6f5916ae47))
* **ui:** Custom sign/statuscolumn interferin w/ marker ([ede7fea](https://github.com/juniorsundar/refer.nvim/commit/ede7fea42c5d8e596f3c9e429b11f513c7716d77))


### Tests

* Update for ([#13](https://github.com/juniorsundar/refer.nvim/issues/13)) ([d86dfa4](https://github.com/juniorsundar/refer.nvim/commit/d86dfa4b7a26821334ae89568ac80b56c3788f91))

## [0.6.0](https://github.com/juniorsundar/refer.nvim/compare/v0.5.0...v0.6.0) (2026-03-22)


### Features

* **actions:** Open multiple marked, and delete multiple marked buffers ([ea70c94](https://github.com/juniorsundar/refer.nvim/commit/ea70c94f3eb04218790c8a5d60bb5c1af04132b7))
* **extras:** Implement Emacs-like find-file ([fad45d9](https://github.com/juniorsundar/refer.nvim/commit/fad45d9abb8009cae1fab9d2a2af8fbfc9fe9f7e))


### Bug Fixes

* **buffers:** Kill buffer delay reduced ([af3ae35](https://github.com/juniorsundar/refer.nvim/commit/af3ae358a0c878ceadc43c4401184f5ee75d32e1))
* **highlight:** Clear line highlight from real & preview buffers ([f14f01f](https://github.com/juniorsundar/refer.nvim/commit/f14f01f43d7f65ffada41f0ee90d111874d1ce98))
* **preview:** guard against nil line on OOR lnum ([ddf64ea](https://github.com/juniorsundar/refer.nvim/commit/ddf64eac7ece2720d6d55606548805e4426484bb))


### Documentation

* Update README.md ([8147e2a](https://github.com/juniorsundar/refer.nvim/commit/8147e2acab4596d899c5a21b2bd09f2ac020dc52))


### Code Refactoring

* **core:** introduce ReferItem structured item model ([af44caa](https://github.com/juniorsundar/refer.nvim/commit/af44caab6da9d4616e307672e8b92d5087d55085))


### Performance Improvements

* **ui:** add partial redraw diffing ([7e6e06f](https://github.com/juniorsundar/refer.nvim/commit/7e6e06fceaeffe50dffb6bbf828e3d98c2f0f654))

## [0.5.0](https://github.com/juniorsundar/refer.nvim/compare/v0.4.0...v0.5.0) (2026-03-17)


### Features

* Highlight selection line in the preview buffer ([b0f3627](https://github.com/juniorsundar/refer.nvim/commit/b0f3627f2532c7a5a9730c867e61b400c7d8f20b))
* **LSP:** Pick Document Symbols ([b9812ac](https://github.com/juniorsundar/refer.nvim/commit/b9812acf3c26851f24bef061d27c43fed77980b7))
* **providers:** Search lines ([71fecdc](https://github.com/juniorsundar/refer.nvim/commit/71fecdc31a242fc2692ebd393bcd46aa63dd90bf))


### Bug Fixes

* **ui:** Reduce whiplash on refer open ([67c81c7](https://github.com/juniorsundar/refer.nvim/commit/67c81c72dea159be082db57bb35b27eb658fc2f6))


### Performance Improvements

* Async picker and preview rendering management ([29d8d1a](https://github.com/juniorsundar/refer.nvim/commit/29d8d1a9ba7d96867fae262215372079caf5e689))
* Cursor navigation does not trigger redraw ([1a6a29f](https://github.com/juniorsundar/refer.nvim/commit/1a6a29f5010f06c22a2f5f9b9e9512e46d95bea9))
* Reduce redraws of preview if only minor changes ([c39788d](https://github.com/juniorsundar/refer.nvim/commit/c39788dcff0cd66e317684a8b4e7ab2305d6c8e0))

## [0.4.0](https://github.com/juniorsundar/refer.nvim/compare/v0.3.0...v0.4.0) (2026-03-08)


### Features

* Extension API to register custom :Refer commands ([07aa02a](https://github.com/juniorsundar/refer.nvim/commit/07aa02a95d7f6a7b3f11762464ef4efb35f7bb99))
* **keymaps:** Add descriptions to keymaps ([ded0ab3](https://github.com/juniorsundar/refer.nvim/commit/ded0ab3719d95c610ccf66944d95831a3ff626cf))
* **macros:** Macro editor with real-time preview ([aa45e92](https://github.com/juniorsundar/refer.nvim/commit/aa45e92ecab0e5b632744151a0e547f67ee66bf7))


### Bug Fixes

* **macros:** Robustness. Some edge cases with folds. ([eb9aa91](https://github.com/juniorsundar/refer.nvim/commit/eb9aa91b850e622697e8a0b5e91d83ad37a717ef))


### Documentation

* Add video for live Macro Editing + Preview ([725d253](https://github.com/juniorsundar/refer.nvim/commit/725d253b2efc25a7897e749735f5383ad4a8ba57))


### Code Refactoring

* **builtin:** Distribute due to heavy lua file ([1a8b689](https://github.com/juniorsundar/refer.nvim/commit/1a8b689ea341c280d535bac7a66367f491ecaa1e))

## [0.3.0](https://github.com/juniorsundar/refer.nvim/compare/v0.2.0...v0.3.0) (2026-02-24)


### Features

* **commands:** Live preview of substitution cmd ([b95e42e](https://github.com/juniorsundar/refer.nvim/commit/b95e42e72450483dc6bc5b279ecea1b832de033b))
* **files:** path-aware search w/ fd --full-path ([9e4268b](https://github.com/juniorsundar/refer.nvim/commit/9e4268b31cd4397949c59308465df284b8c544b5))
* **health:** `checkhealth refer` to get healtcheck ([75c6978](https://github.com/juniorsundar/refer.nvim/commit/75c6978f6f3ebc40b8062ddd3846b147f47b6c38))

## [0.2.0](https://github.com/juniorsundar/refer.nvim/compare/v0.1.0...v0.2.0) (2026-02-21)


### Features

* **LSP:** Toggle LSP clients ([22f0e60](https://github.com/juniorsundar/refer.nvim/commit/22f0e60a31ee1c1ea6296bfa72c97468cf2e0553))
* **providers:** Search selection (visual/cword) ([d27e698](https://github.com/juniorsundar/refer.nvim/commit/d27e698cbced8211ba378e66fea1fa37aeeb4237))
* **ui:** Input can be "top"/"bottom" of Results ([b7b729b](https://github.com/juniorsundar/refer.nvim/commit/b7b729bacd5ea2acaf7bd8583f1a45d184174b93))
* **ui:** Results can be reversed (top&lt;-&gt;bottom) ([d40f912](https://github.com/juniorsundar/refer.nvim/commit/d40f9126f444c860faef9af267288ccf5f924d29))


### Bug Fixes

* **completion:** Issue with range marks. ([8035f65](https://github.com/juniorsundar/refer.nvim/commit/8035f658abb89a80f6faded4297eb39e009b43e9))
* **completion:** Overlap in path completion ([2aa7cc0](https://github.com/juniorsundar/refer.nvim/commit/2aa7cc0596bb5a10c92f6ca5f50efd8a8b1a4853))
* Return focus to original window on close ([9817057](https://github.com/juniorsundar/refer.nvim/commit/98170578de45dcdb506777f06a4ef58d8eabafed))


### Documentation

* Update README with Refer Selection ([d9c1585](https://github.com/juniorsundar/refer.nvim/commit/d9c15852337e81bdda9414bfbcaff0e5088211e8))

## [0.1.0](https://github.com/juniorsundar/refer.nvim/compare/v0.1.0...v0.1.0) (2026-02-14)


### chore

* release 0.1.0 ([5653585](https://github.com/juniorsundar/refer.nvim/commit/5653585d4d74dc7b1d4c2618c5bb17156ecdf4a7))


### Features

* `Refer Commands` supports ranges now ([4f33be8](https://github.com/juniorsundar/refer.nvim/commit/4f33be872cafb166cf9dff691b282f0050d3a7c9))
* BYOF ([798ec03](https://github.com/juniorsundar/refer.nvim/commit/798ec03b5db3e11e389199320ac8dd562c59bc9d))
* Create async picker ([130c264](https://github.com/juniorsundar/refer.nvim/commit/130c264ca023921e93d6f0d539b968702743b829))
* Custom parsers ([422514d](https://github.com/juniorsundar/refer.nvim/commit/422514dfb36bffb7624640c39bd1725a2160d9c9))
* Enable/Disable preview option ([2971a6d](https://github.com/juniorsundar/refer.nvim/commit/2971a6db49684b0967ac2fffcc424bef64205aa8))
* Expose features for setup call ([b51c062](https://github.com/juniorsundar/refer.nvim/commit/b51c0624e05f333e993e0010dc961f79a7101029))
* Implement Implementations+Declarations picker ([2204def](https://github.com/juniorsundar/refer.nvim/commit/2204def2ffa91ea60336a8b3e2709c2e2b35e2a3))
* Scroll preview with C-u/C-d ([8312a78](https://github.com/juniorsundar/refer.nvim/commit/8312a78d3355dd52ad6efb2234f73de7e68abdb1))
* Select/Deselect all default actions ([5fdfbfc](https://github.com/juniorsundar/refer.nvim/commit/5fdfbfc12444c7f0913648a2843f9ef41d290428))
* vim.ui.select override ([0e173e5](https://github.com/juniorsundar/refer.nvim/commit/0e173e5515cea9e5da6eec7c41dc5acc07db5f46))


### Bug Fixes

* fd/fdfind compatibility + sub fd-&gt;find rg-&gt;grep ([372b2f9](https://github.com/juniorsundar/refer.nvim/commit/372b2f9f9bb266f9b3d42aad018febd311c65722))
* Send to quickfix formatting ([b49cced](https://github.com/juniorsundar/refer.nvim/commit/b49cced758306c06612ab57a5f42ca2cde146bce))


### Documentation

* Add screenshots ([cda1154](https://github.com/juniorsundar/refer.nvim/commit/cda11547e75d8113eefbb1b975ded1089472af5d))
* Example to create custom pickers ([8708720](https://github.com/juniorsundar/refer.nvim/commit/8708720175c45eec5aa3fcc2bdeefef3f8e51bd5))
* Selective previews ([a0689c7](https://github.com/juniorsundar/refer.nvim/commit/a0689c73607c201dfd3c4f5040e091e245a9a01b))
* Show how to enable previews for custom cases ([2b461aa](https://github.com/juniorsundar/refer.nvim/commit/2b461aa1158b85319147726181cfe7122cc61dcc))
* Update keymaps for scrolling preview ([a235270](https://github.com/juniorsundar/refer.nvim/commit/a235270fbbaa31af421a5fb0b0c0f372ff28330b))


### Code Refactoring

* Actions into separate file ([3bb6061](https://github.com/juniorsundar/refer.nvim/commit/3bb6061394ecbfee00ab62d34d086dae17dd00a7))
* LSP functions ([eb024a9](https://github.com/juniorsundar/refer.nvim/commit/eb024a9f0e51affc88339bc3e1d24c2a8a4ebc32))
