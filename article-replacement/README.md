# What happens when you click Update?

Same article, same account, same click. **Before, the test signer received one request. After, it received zero while the confirmation was open.** No article went live.

### Before · Update immediately requests a signature

Look just above the bottom row. The sheet is already waiting for approval from the signer. MyEditor has not asked whether to replace the article.

![Before clicking through to the signer, en light](before-en-light-flow.png)

### After · MyEditor asks before sending anything to the signer

The warning names **kite-festival** and explains that access to the previous version may be lost. **Cancel** is selected. The writer can also choose a different link to keep both articles or explicitly replace the existing one.

![After clicking Update, the replacement warning is open over the publishing sheet, en light](after-en-light-flow.png)

## More full-size comparisons

<details>
<summary>English · Dark</summary>

### Before · Update immediately requests a signature

Look just above the bottom row. The sheet is already waiting for approval from the signer. MyEditor has not asked whether to replace the article.

![Before clicking through to the signer, en dark](before-en-dark-flow.png)

### After · MyEditor asks before sending anything to the signer

The warning names **kite-festival** and explains that access to the previous version may be lost. **Cancel** is selected. The writer can also choose a different link to keep both articles or explicitly replace the existing one.

![After clicking Update, the replacement warning is open over the publishing sheet, en dark](after-en-dark-flow.png)

</details>

<details>
<summary>Deutsch · Hell</summary>

### Before · Update immediately requests a signature

Look just above the bottom row. The sheet is already waiting for approval from the signer. MyEditor has not asked whether to replace the article.

![Before clicking through to the signer, de light](before-de-light-flow.png)

### After · MyEditor asks before sending anything to the signer

The warning names **kite-festival** and explains that access to the previous version may be lost. **Cancel** is selected. The writer can also choose a different link to keep both articles or explicitly replace the existing one.

![After clicking Update, the replacement warning is open over the publishing sheet, de light](after-de-light-flow.png)

</details>

<details>
<summary>Deutsch · Dunkel</summary>

### Before · Update immediately requests a signature

Look just above the bottom row. The sheet is already waiting for approval from the signer. MyEditor has not asked whether to replace the article.

![Before clicking through to the signer, de dark](before-de-dark-flow.png)

### After · MyEditor asks before sending anything to the signer

The warning names **kite-festival** and explains that access to the previous version may be lost. **Cancel** is selected. The writer can also choose a different link to keep both articles or explicitly replace the existing one.

![After clicking Update, the replacement warning is open over the publishing sheet, de dark](after-de-dark-flow.png)

</details>

## Capture details

The fixture opened an existing article called *Kite Festival* and clicked **Update** once. The test signer held the request without signing. Both builds used Qt 6.11.1 offscreen on macOS, with a 760 × 490 sheet rendered at 2×. The capture places the live Qt alert over the sheet and adds background dimming and a thin outline for visibility. Native window decoration varies by platform.

[Baseline on dev](https://github.com/rinbal/my_editor/tree/b7a9ea6cd75cef15eb0c59792f9c9ea906c3920e) · [Proposed change](https://github.com/DoktorShift/my_editor/tree/0d89d5b2b9648ba8f460866bc8accc182de8b689) · [User report on Primal](https://primal.net/e/nevent1qqsvmww99w0lz7lhms70mcpwq2knd2st94j0dpjgrg2k8w8fdzx686g07jh57)