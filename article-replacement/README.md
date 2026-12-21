# Updating a published Nostr article

The **Kite Festival** example uses an existing article at `kite-festival`. The publishing sheet looks the same in both builds. The difference comes when the author clicks **Update**.

**Before**, Update proceeded to signing without a replacement warning. **After**, the author sees the link and a warning that the previous version may become unavailable. Cancel is selected by default. Choose New Link Name opens the editable link field. Replace Article continues with the existing link.

| Theme | Before · Publish sheet on `dev` | After · New confirmation after clicking Update |
| --- | --- | --- |
| Light | ![Current light publish sheet with Update](before-en-light.png) | ![New light warning with Cancel selected](after-en-light.png) |
| Dark | ![Current dark publish sheet with Update](before-en-dark.png) | ![New dark warning with Cancel selected](after-en-dark.png) |

### German confirmation

| Light | Dark |
| --- | --- |
| ![Artikel ersetzen, hell](after-de-light.png) | ![Artikel ersetzen, dunkel](after-de-dark.png) |

[Baseline](https://github.com/rinbal/my_editor/tree/b7a9ea6cd75cef15eb0c59792f9c9ea906c3920e) · [Proposed change](https://github.com/DoktorShift/my_editor/tree/0d89d5b2b9648ba8f460866bc8accc182de8b689) · [User report](https://primal.net/e/nevent1qqsvmww99w0lz7lhms70mcpwq2knd2st94j0dpjgrg2k8w8fdzx686g07jh57)

Captured with Qt 6.11.1 offscreen on macOS at 1× using a test account. The publishing sheet is 760 × 442 pixels. The confirmation is 380 × 271 in English and 380 × 301 in German. Select an image for its original size.