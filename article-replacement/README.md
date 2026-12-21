# What changes when you click Update?

[A user reported on Primal](https://primal.net/e/nevent1qqsvmww99w0lz7lhms70mcpwq2knd2st94j0dpjgrg2k8w8fdzx686g07jh57) that after they republished a Nostr article at the same link, every relay they checked returned only the latest version. MyEditor could start the update without warning the writer that they might lose access to the previous version.

Both captures show the same published article immediately after one click. The numbered markers are review notes. They only appear in these screenshots.

### Before · One signing request

![1 marks Update. 2 marks the status line where MyEditor is waiting for the signer.](before-en-light-numbered.png)

1. **Update** immediately asks the signer to approve an update to the existing article.
2. **Waiting for your signer app** shows the request has already gone out. MyEditor hasn’t warned the writer that the previous version could be lost.

### After · No signing request until the writer confirms

![3 marks the replacement warning. 4 marks Cancel, 5 the new link option and 6 Replace Article.](after-en-light-numbered.png)

3. **Replacement warning** names the link `kite-festival` and explains that the earlier text may become unavailable.
4. **Cancel** is selected by default. Return or Escape takes the writer back to the sheet without sending a signing request.
5. **Choose New Link Name…** selects the link field. Enter a different name and publish again. MyEditor checks that link too. The original article stays at its old link.
6. **Replace Article** requests a signature for the update. The article keeps its link and first publication date.

## More views

<details>
<summary>English · Dark</summary>

### Before · One signing request

![1 marks Update. 2 marks the status line where MyEditor is waiting for the signer.](before-en-dark-numbered.png)

1. **Update** immediately asks the signer to approve an update to the existing article.
2. **Waiting for your signer app** shows the request has already gone out. MyEditor hasn’t warned the writer that the previous version could be lost.

### After · No signing request until the writer confirms

![3 marks the replacement warning. 4 marks Cancel, 5 the new link option and 6 Replace Article.](after-en-dark-numbered.png)

3. **Replacement warning** names the link `kite-festival` and explains that the earlier text may become unavailable.
4. **Cancel** is selected by default. Return or Escape takes the writer back to the sheet without sending a signing request.
5. **Choose New Link Name…** selects the link field. Enter a different name and publish again. MyEditor checks that link too. The original article stays at its old link.
6. **Replace Article** requests a signature for the update. The article keeps its link and first publication date.

</details>

<details>
<summary>Deutsch · Hell</summary>

### Vorher · Eine Signaturanfrage

![1 markiert Aktualisieren. 2 zeigt die bereits gesendete Signaturanfrage.](before-de-light-numbered.png)

1. **Aktualisieren** sendet sofort eine Anfrage an die Signer-App.
2. **Warten auf deine Signer-App** zeigt, dass die Anfrage bereits unterwegs ist. Ein Hinweis auf den möglichen Verlust der bisherigen Fassung fehlt.

### Nachher · Erst nach deiner Bestätigung wird eine Signatur angefragt

![3 markiert die Warnung, 4 Abbrechen, 5 die Wahl eines neuen Linknamens und 6 Artikel ersetzen.](after-de-light-numbered.png)

3. **Die Warnung** nennt den Linknamen `kite-festival` und erklärt, dass die bisherige Fassung womöglich nicht mehr verfügbar sein wird.
4. **Abbrechen** ist vorausgewählt. Mit der Eingabetaste oder Escape kehrst du ohne Signaturanfrage zum Formular zurück.
5. **Neuen Linknamen wählen …** markiert den Linknamen. Gib einen anderen Namen ein und veröffentliche erneut. MyEditor prüft auch den neuen Namen. Der bisherige Artikel bleibt unter seinem Link erhalten.
6. **Artikel ersetzen** fordert die Signatur an. Link und ursprüngliches Veröffentlichungsdatum bleiben erhalten.

</details>

<details>
<summary>Deutsch · Dunkel</summary>

### Vorher · Eine Signaturanfrage

![1 markiert Aktualisieren. 2 zeigt die bereits gesendete Signaturanfrage.](before-de-dark-numbered.png)

1. **Aktualisieren** sendet sofort eine Anfrage an die Signer-App.
2. **Warten auf deine Signer-App** zeigt, dass die Anfrage bereits unterwegs ist. Ein Hinweis auf den möglichen Verlust der bisherigen Fassung fehlt.

### Nachher · Erst nach deiner Bestätigung wird eine Signatur angefragt

![3 markiert die Warnung, 4 Abbrechen, 5 die Wahl eines neuen Linknamens und 6 Artikel ersetzen.](after-de-dark-numbered.png)

3. **Die Warnung** nennt den Linknamen `kite-festival` und erklärt, dass die bisherige Fassung womöglich nicht mehr verfügbar sein wird.
4. **Abbrechen** ist vorausgewählt. Mit der Eingabetaste oder Escape kehrst du ohne Signaturanfrage zum Formular zurück.
5. **Neuen Linknamen wählen …** markiert den Linknamen. Gib einen anderen Namen ein und veröffentliche erneut. MyEditor prüft auch den neuen Namen. Der bisherige Artikel bleibt unter seinem Link erhalten.
6. **Artikel ersetzen** fordert die Signatur an. Link und ursprüngliches Veröffentlichungsdatum bleiben erhalten.

</details>

[Full windows without numbered markers](https://github.com/DoktorShift/my_editor/blob/d1da957249a7fa56b87fa54cca1bf531ec595c75/article-replacement/README.md)

The test opened *Kite Festival* on [dev](https://github.com/rinbal/my_editor/tree/b7a9ea6cd75cef15eb0c59792f9c9ea906c3920e) and [the proposed branch](https://github.com/DoktorShift/my_editor/tree/0d89d5b2b9648ba8f460866bc8accc182de8b689). A test signer recorded requests without signing. No article went live. The views show the bottom of the publishing sheet and the complete confirmation dialog, captured from Qt 6.11.1 offscreen on macOS.