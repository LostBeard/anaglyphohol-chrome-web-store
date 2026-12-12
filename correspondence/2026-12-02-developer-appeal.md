# The developer's appeal: the same permissions Google found compliant in October

- **From:** Todd Tanner (developer)
- **To:** Chrome Web Store, in reply to the rejection notice
- **Date:** December 2, 2026, 16:41 Eastern (21:41 UTC), 17 minutes after the [rejection](2026-12-02-rejection-unused-permissions-again.md)
- **Subject:** Re: Chrome Web Store: Rejection notification for Anaglyphohol

Reproduced verbatim (the quoted copy of Google's notice is left out; it is [here](2026-12-02-rejection-unused-permissions-again.md)).

**It was not filed through the Appeal button in the Chrome Web Store Developer Dashboard**, which is where the notice says appeals go ("Log into your Chrome Web Store Developer Dashboard... Click the Appeal button"). A reply to the notice's sender address most likely never reached a reviewer. That was the developer's mistake. As of December 12, 2026 there has been no reply, and the Developer Dashboard lists 4.0.2 as "Rejected".

```text
This is the same finding as our previous appeal, case 6-2323000042053, which was upheld and version
4.0.0 was published on October 14, 2026. Version 4.0.2 requests exactly the same permissions as the
approved 4.0.0 (storage, offscreen, <all_urls>).

Both permissions are used. Anaglyphohol is written in C# and runs as WebAssembly, so the calls are
made from WebAssembly through a JavaScript interop library. That is why the names do not appear in
the package's JavaScript files. The source is public: https://github.com/LostBeard/AnaglyphoholV2

storage:
- chrome.storage.sync holds the user's settings (3D mode, level, focus, per-site 3D on/off, toolbar
state), read and written on every page: Anaglyphohol/ExtensionContent/DefaultOverlay.razor.cs (line
66) and Anaglyphohol/Layout/ContentOverlay.razor.cs (line 121).
- chrome.storage.local holds the GPU shader programs prepared once after install or update
(Anaglyphohol/Services/Gpu/ShaderCacheService.cs) and the shared converter setting
(Anaglyphohol/Services/Converter/SharedConverter.cs).

offscreen:
- The "shared 3D converter" option on the Options page runs one converter for all tabs in an
offscreen document: chrome.offscreen.hasDocument, createDocument (reason WORKERS) and closeDocument
in Anaglyphohol/Background/ConverterRelayService.cs (lines 60-95).

To see it: install the extension, change any toolbar setting and reload (storage.sync); open
Options, turn on the shared 3D converter and open a page with a video (offscreen document created).
```
