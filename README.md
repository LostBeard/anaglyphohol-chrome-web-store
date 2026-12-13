# Anaglyphohol and the Chrome Web Store

A documented record of a Chrome Web Store review dispute over a free, open source WebAssembly browser extension. **Resolved October 14, 2026: Google reinstated Anaglyphohol 4.0.0.** **December 13, 2026: Google published 4.0.3, the current version, and it is live on the store.** Microsoft Edge Add-ons published 4.0.3 on December 12.

**December 2, 2026: the first update after the reinstatement, 4.0.2, was rejected for the same reason.** Same permissions, used the same way, as the 4.0.0 build Google reinstated. The developer's appeal that day was sent as an email reply to the rejection notice, not through the Appeal button in the Developer Dashboard that the notice asks appeals to use, so it most likely never reached a reviewer: that was the developer's mistake, not Google's. Microsoft Edge Add-ons published the same update on December 6. **On December 12, 4.0.3 was submitted** to both stores: the version that asks for `offscreen` only when the user turns on the feature that needs it. Edge published it that afternoon, and [Google published it](correspondence/2026-12-13-item-published-4.0.3.md) early the next morning, December 13, with no rejection. See [December 2026](#december-2026-the-same-rejection-for-an-update).

*Correction, December 12: earlier versions of this record said the December 2 appeal was filed from the Developer Dashboard. It was not; it was sent as a reply to the notice's email.*

[Anaglyphohol](https://github.com/LostBeard/AnaglyphoholV2) turns the videos and images on web pages into 3D as you browse. It is free on every site, has no account, no ads, no tracking, and sends nothing anywhere: the depth AI runs on your own graphics card. The full source is public.

Version 4.0.0 was submitted to the Chrome Web Store in October 2026. It was rejected twice and two appeals were denied. On October 14, after a third look, Google accepted the same 4.0.0 build it had rejected, and Chrome Web Store Developer Support wrote: "We took a closer look at your item again and found it to be compliant with our policies. Your item has been reinstated." The email did not say what changed, so this record does not claim to know.

**The short version:** Anaglyphohol 1, 2 and 4 are .NET Blazor WebAssembly apps. Version 3 is plain JavaScript and HTML. Google approved versions 1 and 2, which requested `storage` and used it from compiled WebAssembly, where a text search of the package's JavaScript cannot find it. Google approved version 3, which requests `storage` and `offscreen` and names them in its JavaScript. Then it rejected version 4, which requests the same `storage` and `offscreen` as version 3 and uses them from WebAssembly exactly as versions 1 and 2 did, on the grounds that it could not see them being used. A week later it reversed that decision.

Every claim below links to the source code, the commit history, or the verbatim email it comes from.

- [Install Anaglyphohol from the stores, GitHub, or Firefox](INSTALL.md)
- [The emails, verbatim](correspondence/)
- [What it takes to publish a free extension on the Chrome Web Store](THE-WORK.md)
- Article: [Google reversed it: the Chrome Web Store and a WebAssembly extension](https://dev.to/lostbeard/the-chrome-web-store-is-hostile-to-webassembly-google-rejected-my-free-extension-for-not-using-177m) (dev.to)

---

## Summary

| Date (Eastern) | What happened |
|---|---|
| Oct 7, 2026 06:07 | **Rejected** for "keyword spam": the description listed the sites the extension is built for, including Google. |
| Oct 7, 2026 | Site list removed. Description changed to the exact text Google already approved for 3.0.14. Resubmitted. |
| Oct 9, 2026 04:43 | **Rejected** for "requesting but not using" the `storage` and `offscreen` permissions. Both are used. |
| Oct 9, 2026 | Appeal filed from the developer dashboard. |
| Oct 9, 2026 08:39 | **Appeal denied.** Google asks for "evidence (code snippet) of usage". |
| Oct 9, 2026 08:48 | Developer replies with the code snippets, file names, line numbers and GitHub permalinks to the exact commits in the build. |
| Oct 10, 2026 02:18 | **Appeal denied again.** "We are not able to see the provided code in the extension package." Google asks the developer to prove the extension is broken without the permissions. |
| Oct 13, 2026 19:17 | **Microsoft Edge Add-ons publishes** Anaglyphohol 4.0.0, the same package. Edge never rejected it. |
| Oct 14, 2026 08:30 | **Published.** Google's automated notice: version 4.0.0, visibility Public. |
| Oct 14, 2026 08:40 | **Reinstated.** "We took a closer look at your item again and found it to be compliant with our policies." Google apologizes for the inconvenience. |
| Dec 2, 2026 | 4.0.2 submitted: fixes for a bug that hid video thumbnails on some sites and for 3D views in scaled carousels, and updated libraries. Permissions unchanged from 4.0.0. Also submitted to Microsoft Edge Add-ons. |
| Dec 2, 2026 16:24 | **Rejected** for "requesting but not using" `storage` and `offscreen`, the same notice as October 9 plus one new sentence: "Automated means were used to process the action taken against this item." |
| Dec 2, 2026 16:41 | The developer [replies to the notice by email](correspondence/2026-12-02-developer-appeal.md) with an appeal, citing the October appeal (case 6-2323000042053) that reinstated the same permissions, with file and line references. The notice says appeals go through the Appeal button in the Developer Dashboard; it was not used. |
| Dec 6, 2026 | **Microsoft Edge Add-ons publishes** the update submitted December 2. Edge did not reject it. |
| Dec 12, 2026 | No reply to the emailed appeal (most likely it never reached a reviewer, see above); the Developer Dashboard lists 4.0.2 as "Rejected". 4.0.3 submitted to the Chrome Web Store and to Microsoft Edge Add-ons. |
| Dec 12, 2026 14:33 | **Microsoft Edge Add-ons publishes** 4.0.3. |
| Dec 13, 2026 04:16 | **Published.** [Google's automated notice](correspondence/2026-12-13-item-published-4.0.3.md): version 4.0.3, visibility Public. No rejection, no appeal needed. |

## Rejection 1: "Keyword Spam" (Yellow Argon)

Google's [rejection](correspondence/2026-10-07-rejection-keyword-spam.md) quoted this part of the manifest description as "excessive and / or irrelevant keywords":

> "YouTube, Twitch, Pluto TV, Tubi, Bing, Google, Yahoo and more."

These are not keywords. They are the sites Anaglyphohol is built for: it switches 3D images and videos on by default on exactly those sites ([README, "Where it works"](https://github.com/LostBeard/AnaglyphoholV2#where-it-works)). Telling a user which sites an extension works on is the most relevant thing a description can say.

A list like it had already passed review. Version 2.0.0, published on the Chrome Web Store in 2025, had the manifest description ["View internet videos and images in anaglyph 3D. YouTube, Twitch, South Park Studios, Bing, Google, and more."](https://github.com/LostBeard/AnaglyphoholV2/blob/e37e0dc/Anaglyphohol/wwwroot/manifest.json) The policy did not change. The reviewer did.

The list was removed anyway ([e0724cd](https://github.com/LostBeard/AnaglyphoholV2/commit/e0724cd), then [11b6484](https://github.com/LostBeard/AnaglyphoholV2/commit/11b6484e1383bbd9195a2029983a2794f80a755d)), and the description became the exact sentence that was live on the Chrome Web Store for version 3.0.14.

## Rejection 2: "Requesting but not using" storage and offscreen (Purple Potassium)

Google's [rejection](correspondence/2026-10-09-rejection-unused-permissions.md) said Anaglyphohol requests `storage` and `offscreen` and does not use them, and told the developer to remove both.

Both are used.

- **`storage`** saves every setting the user changes: 3D on or off, per-site image and video switches, 3D mode, 3D level, focus and toolbar state ([DefaultOverlay.razor.cs](https://github.com/LostBeard/AnaglyphoholV2/blob/11b6484e1383bbd9195a2029983a2794f80a755d/Anaglyphohol/ExtensionContent/DefaultOverlay.razor.cs#L66-L175), [ContentOverlay.razor.cs](https://github.com/LostBeard/AnaglyphoholV2/blob/11b6484e1383bbd9195a2029983a2794f80a755d/Anaglyphohol/Layout/ContentOverlay.razor.cs#L121), [Options.razor](https://github.com/LostBeard/AnaglyphoholV2/blob/11b6484e1383bbd9195a2029983a2794f80a755d/Anaglyphohol/Pages/Options.razor#L39-L47)). Without it, no setting survives a page load.
- **`offscreen`** runs the "Shared 3D converter", an option on the Options page that runs one depth and 3D converter for every tab ([ConverterRelayService.cs](https://github.com/LostBeard/AnaglyphoholV2/blob/11b6484e1383bbd9195a2029983a2794f80a755d/Anaglyphohol/Background/ConverterRelayService.cs#L55-L100)). Without it, that option cannot work.

Google did not say Anaglyphohol is malware, a scam, or a privacy risk. It said the extension asks for two permissions and does not use them. Neither permission shows users a warning at install time ([Chrome's permission list](https://developer.chrome.com/docs/extensions/reference/permissions-list) gives `history`, `tabs` and others a "Warning displayed" line; `storage` and `offscreen` have none). And the claim was wrong: both are used.

### Why a text search does not find them

Anaglyphohol is written in C# and compiled to WebAssembly. Chrome supports WebAssembly in Manifest V3 extensions (the `wasm-unsafe-eval` content security policy exists for exactly this). The compiled code reaches the extension APIs through an open source interop library, [SpawnDev.SpawnJS.BrowserExtension](https://github.com/LostBeard/SpawnDev.SpawnJS.BrowserExtension), which reads the `storage` and `offscreen` properties of the global `chrome` object by name:

```csharp
// Browser.cs
public Storage? Storage => JSRef!.Get<Storage?>("storage");
public Offscreen? Offscreen => JSRef!.Get<Offscreen?>("offscreen");

// Offscreen/Offscreen.cs
public Task CreateDocument(OffscreenCreateParameters parameters) => JSRef!.CallVoidAsync("createDocument", parameters);
public Task<bool> HasDocument() => JSRef!.CallAsync<bool>("hasDocument");
```

So the literal text `chrome.storage` and `chrome.offscreen` does not appear in the package's `.js` files. The calls are made from the compiled WebAssembly. The names are still in the package: the strings `storage`, `offscreen`, `createDocument` and `hasDocument` are stored in the compiled code (`app/_framework/SpawnDev.SpawnJS.BrowserExtension.*.wasm`, as UTF-16 text, the way .NET stores strings).

Versions 1 and 2 of Anaglyphohol were also .NET Blazor WebAssembly apps. They also requested `storage`. They also called it from compiled WebAssembly through an interop library ([SpawnDev.BlazorJS.BrowserExtension](https://github.com/LostBeard/SpawnDev.BlazorJS.BrowserExtension)), so their JavaScript never named `chrome.storage` either. Google approved both.

### The appeal

Google [asked](correspondence/2026-10-09-appeal-denied.md) for "evidence(code snippet) of usage of above permission". The developer [sent it](correspondence/2026-10-09-developer-reply.md): every call site, with file names, line numbers, the interop library code that calls `chrome.storage.sync.get/set` and `chrome.offscreen.createDocument/hasDocument/closeDocument`, GitHub permalinks to the exact commits used for the build, and the steps to watch the offscreen document run.

Google's [answer](correspondence/2026-10-10-appeal-denied-again.md), in full on the point:

> We are not able to see the provided code in the extension package. So, we request you to update by removing "storage" and "offscreen" permissions from the manifest file.
>
> [...] Please reply to this email with evidence that the functionality is not working after removing the permissions.

Google asked for code, received code, and replied that it could not see the code. It then asked the developer to remove both permissions and send evidence that the extension no longer worked. Checking whether a permission is used is the reviewer's job, and it takes about a minute: install the extension, change the 3D level, reload the page, see that the setting was kept.

Four days later, on October 14, [Google reversed the decision](correspondence/2026-10-14-appeal-reinstated.md).

## Same permissions, already approved

Every Chrome version of Anaglyphohol has requested `storage`. Every one before 4.0.0 passed review.

| Version | Written in | Permissions | How `storage` is called | Chrome Web Store |
|---|---|---|---|---|
| 1.0.x (2025) | .NET 8 Blazor WebAssembly | `storage` | from WebAssembly, by name ([DefaultOverlay.razor.cs](https://github.com/LostBeard/Anaglyphohol/blob/288a739/Anaglyphohol/ExtensionContent/DefaultOverlay.razor.cs#L53)) | **Approved** |
| 2.0.0 (2025) | .NET 8 Blazor WebAssembly | `storage` | from WebAssembly, by name ([DefaultOverlay.razor.cs](https://github.com/LostBeard/AnaglyphoholV2/blob/e37e0dc/Anaglyphohol/ExtensionContent/DefaultOverlay.razor.cs#L68)) | **Approved** |
| 3.0.14 (Aug 2025) | JavaScript and HTML | `storage`, `offscreen` | literal `chrome.storage` | **Approved** |
| 4.0.0 (Oct 2026) | .NET 10 Blazor WebAssembly | `storage`, `offscreen` | from WebAssembly, by name | Rejected twice as "not used", appeals denied twice, **reinstated Oct 14** |
| 4.0.2 (Dec 2026) | .NET 10 Blazor WebAssembly | `storage`, `offscreen` | from WebAssembly, by name | Rejected Dec 2 as "not used" |
| 4.0.3 (Dec 2026) | .NET 10 Blazor WebAssembly | `storage`; `offscreen` optional | from JavaScript and from WebAssembly | **Published Dec 13**, first try |

## December 2026: the same rejection for an update

Anaglyphohol 4.0.2 was a bug-fix update: on one popular video site, video thumbnails disappeared while 3D was on, and 3D views on pictures in scaled carousels covered only part of the picture. Its manifest requests exactly what the reinstated 4.0.0 requests (`storage`, `offscreen`, access to all sites), and it uses them the same way, from WebAssembly.

It was [rejected for "requesting but not using" both permissions](correspondence/2026-12-02-rejection-unused-permissions-again.md), the same finding Google withdrew on October 14. The notice now says so directly: "Automated means were used to process the action taken against this item." Every update goes through the same automated scan, and the October reinstatement did not carry over to the next version. The developer [wrote an appeal the same day](correspondence/2026-12-02-developer-appeal.md), citing the October case and the exact files and lines that use each permission, but sent it as a reply to the notice's email instead of through the Appeal button in the Developer Dashboard, which is where the notice says appeals go. It had no answer by December 12, most likely because it never reached a reviewer. That was the developer's mistake. Microsoft Edge Add-ons published the same update on December 6.

### What 4.0.3 changes

A store rejection that comes back on every update blocks every bug fix for a week or more, so the next version, 4.0.3, changes two things. Both are real changes in what the extension does, and both were made in response to the rejections:

- **`offscreen` became an optional permission.** Only the opt-in, off-by-default Shared 3D converter uses it. 4.0.3 asks for it when the user turns that option on, and gives it back when it is turned off. This is the pattern Chrome's own documentation recommends for a permission only one optional feature needs, and it means an install no longer grants a permission the default configuration never uses. The interop library gained a permissions API for it ([SpawnDev.SpawnJS.BrowserExtension 2.2.8](https://github.com/LostBeard/SpawnDev.SpawnJS.BrowserExtension/commit/db86c07)).
- **The content script reads the 3D settings before starting the WebAssembly runtime.** In a frame embedded in a page (ads, video players), 3D is often off. 4.0.3's `content.js` reads the setting with `chrome.storage.sync` first and does not start .NET in that frame until 3D is on there. Before, every embedded frame holding a picture or video started a whole .NET runtime even with 3D switched off. This code runs and changes behavior; it is not dead code written for a scanner. It also means `chrome.storage` now appears in the extension's JavaScript.

4.0.3 was meant to follow the 4.0.2 appeal. With 4.0.2 still rejected on December 12, 4.0.3 was submitted instead, so the bug fixes 4.0.2 carried reach Chrome users. It also carries every fix made in the libraries it uses since December 2, and it was tested on every site the extension recommends with the exact package that was uploaded ([AnaglyphoholV2 cc724b8](https://github.com/LostBeard/AnaglyphoholV2/commit/cc724b8)).

### 4.0.3 published

Microsoft Edge Add-ons published 4.0.3 on the afternoon of December 12. The Chrome Web Store [published it](correspondence/2026-12-13-item-published-4.0.3.md) at 04:16 Eastern on December 13, the morning after it was submitted, with no rejection and no appeal. Both store listings show version 4.0.3. Chrome users now have the bug fixes 4.0.2 was meant to deliver on December 2, eleven days late.

Google's notice gives no reasons, so this record does not claim to know why 4.0.3 passed where 4.0.2 did not: the two changes above, a different path through review, or something else. What it does show is that an extension that requests `storage` up front, requests `offscreen` as an optional permission, and calls `chrome.storage` from JavaScript as well as from WebAssembly was accepted on the first try.

## What the record shows

- Chrome supports WebAssembly in Manifest V3 extensions, and its content security policy has a setting (`wasm-unsafe-eval`) made for it.
- For a week, the review treated a permission as unused unless the package's JavaScript named it. A permission used from WebAssembly was rejected as "not used".
- When the developer sent the code, the first answer was "We are not able to see the provided code in the extension package", and the fix requested was to remove the permissions.
- Google's own AI described the review as a "naive static string-matching analyzer" that only clears the build if JavaScript names the API, and advised faking that JavaScript ([evidence](evidence/gemini-workaround.md)).
- Microsoft Edge Add-ons published the same 4.0.0 package on October 13 without a rejection.
- On October 14, Google looked again and accepted the same 4.0.0 build it had rejected. No changes were requested.
- On December 2, the automated review rejected the next update, 4.0.2, for the same permissions, used the same way.
- On December 13, Google published 4.0.3 on the first try. It makes `offscreen` an optional permission and reads its settings with `chrome.storage` in JavaScript before starting WebAssembly. Edge had published it the day before.

An extension written in C#, Rust, Go, C++ or any other language that compiles to WebAssembly can use exactly the APIs it declares and still be rejected by a scan that only reads JavaScript. Versions 1 and 2 of Anaglyphohol got through. Version 4 did not, until the second look. This record does not know whether the scan itself changed. A developer who hits the same rejection has this evidence that the appeal can succeed, and what to send.

## The cost

- **Users.** Chrome users stayed on 3.0.14 for a week, without 4.0.0's new engine, its video depth model that stops scenes from flickering, cleaner edges, or the removal of every time limit (4.0.0 is free on every site). In December they waited eleven more days, December 2 to December 13, for the 4.0.2 bug fixes, which Edge users had from December 6.
- **The developer.** Days went into answering form letters instead of building software, and every update now starts with the same scan. See [THE-WORK.md](THE-WORK.md).
- **Everyone else.** Any extension that calls extension APIs from WebAssembly through an interop layer can hit the same rejection.

## What was not done

The obvious workaround is to add a JavaScript file that names `chrome.storage` and `chrome.offscreen` literally, only so that a text search finds them. That would change nothing about what the extension does. It was not done, and the extension was reinstated without it. 4.0.3 does not do it either, and it was published without it: its new `chrome.storage` call is working code (see [What 4.0.3 changes](#what-403-changes)), and `offscreen` is no longer requested at install at all.

That workaround came from Google's own AI. Asked about the rejection, Gemini described the review as a "naive static string-matching analyzer" and recommended what it called "The Canary String Trick (Easiest Bypass)": dead code inside `if (false)` that names `chrome.storage` and `chrome.offscreen`, so "the scanner will see them and clear the build" ([Gemini's reply](evidence/gemini-workaround.md)). Claude, the AI the developer builds with, pointed out that this would likely make things worse: code that exists only to pass a scan looks like an attempt to mislead the review if a reviewer ever notices it.

## Get Anaglyphohol

- [Chrome Web Store](https://chromewebstore.google.com/detail/anaglyphohol/fjbffnhfchidmfcbecccnmdedjahankc)
- [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/anaglyphohol/njohkaaolgfakmollkfjikipedmlapog)
- [GitHub release 4.0.3](https://github.com/LostBeard/AnaglyphoholV2/releases/tag/v4.0.3), with [install steps for Chrome, Edge and Firefox](INSTALL.md)

## Support the developer

Anaglyphohol is free, with no ads, no tracking and no subscription, and it will stay that way. It is built by the SpawnDev development team, along with the open source libraries it runs on. If it is worth something to you, sponsoring or a one-time donation directly funds more of this work.

[![GitHub Sponsor](https://img.shields.io/github/sponsors/LostBeard?label=Sponsor&logo=GitHub&color=%23fe8e86)](https://github.com/sponsors/LostBeard)
[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=2F6VANCK2EMEY)

## Sources

- Anaglyphohol 4.0.0 source: [LostBeard/AnaglyphoholV2](https://github.com/LostBeard/AnaglyphoholV2) (commit [11b6484](https://github.com/LostBeard/AnaglyphoholV2/tree/11b6484e1383bbd9195a2029983a2794f80a755d) is the submitted build)
- Anaglyphohol 4.0.2 (rejected December 2): commit [5802a65](https://github.com/LostBeard/AnaglyphoholV2/tree/5802a65). 4.0.3 (submitted December 12, published December 13): commit [cc724b8](https://github.com/LostBeard/AnaglyphoholV2/tree/cc724b8).
- Interop library: [LostBeard/SpawnDev.SpawnJS.BrowserExtension](https://github.com/LostBeard/SpawnDev.SpawnJS.BrowserExtension) (commit [05a55d0](https://github.com/LostBeard/SpawnDev.SpawnJS.BrowserExtension/tree/05a55d04e820c69a2f2e66c9ede51d18431a3428), version 2.2.2)
- Version 1: [LostBeard/Anaglyphohol](https://github.com/LostBeard/Anaglyphohol)
- Chrome Web Store listing: [Anaglyphohol](https://chromewebstore.google.com/detail/anaglyphohol/fjbffnhfchidmfcbecccnmdedjahankc) (version 4.0.3, updated December 13, 2026)
- [All correspondence](correspondence/)

Google support staff are not named here. Their emails were signed "Chrome Web Store Developer Support" and are reproduced as received.

---

Todd Tanner ([@LostBeard](https://github.com/LostBeard)), October 14, 2026. Updated December 13, 2026.
