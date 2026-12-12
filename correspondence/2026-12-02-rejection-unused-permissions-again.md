# Rejection 3: "Requesting but not using" storage and offscreen again (Purple Potassium)

- **From:** Chrome Web Store (chromewebstore-noreply@google.com)
- **To:** the developer
- **Date:** December 2, 2026, 16:24 Eastern (21:24 UTC)
- **Subject:** Chrome Web Store: Rejection notification for Anaglyphohol
- **Submission:** Anaglyphohol 4.0.2, a bug-fix update. Its manifest requests exactly what the reinstated 4.0.0 requests: `storage`, `offscreen` and access to all sites.

Reproduced verbatim. The text is the [October 9 notice](2026-10-09-rejection-unused-permissions.md) word for word, with one sentence added: "Automated means were used to process the action taken against this item."

```text
Chrome Web Store

Hi there,

We regret to inform you that the most recent submission of your item was
rejected. Please find the details below.

Item name: Anaglyphohol

Item ID: fjbffnhfchidmfcbecccnmdedjahankc

Violation(s):

Use of Permissions:

Violation reference ID: Purple Potassium
Violation:
Requesting but not using the following permission(s):

storage
offscreen

How to rectify: Perform a full review of your extension's permissions:

Remove the unused permission(s) listed above from your manifest file.
Audit all other permissions requested by your item. Ensure every permission
is actively used and necessary for your item's functionality.

Relevant section of the program policy:

Request access to the narrowest permissions necessary to implement your
Product's features or services. Don't attempt to "future proof" your
Product by requesting a permission that might benefit services or features
that have not yet been implemented. (learn more)

This violation was detected as a result of an internal review. Automated
means were used to process the action taken against this item. Learn more
about enforcement here.

Do you believe this was a mistake?

If you believe that this decision was made in error, please initiate an
appeal request by following these steps:

Log into your Chrome Web Store Developer Dashboard.
Select the relevant item from your list.
Navigate to the Build > Status page.
Locate the corresponding item revision (either the draft or the published
version).
Click the Appeal button to submit your request for review.

If you are located in the EU, you can also learn about additional redress
options that may be available to you here.

Routing ID: FZSL

We value developer contributions to the Chrome Web Store, and look forward
to helping you bring your item into compliance with our policies.

Thanks,

Chrome Web Store Developer Support

------------------------------------------------------
Developer Terms of Service
Program Policies
Branding Guidelines

© 2026 Google LLC, 1600 Amphitheatre Parkway, Mountain View, CA 94043 , USA
Email Preferences: You have received this mandatory email service
announcement to update you about important changes to your Chrome Web Store
developer account.

The English language version of the Developer Program Policies will control
and translations, if any, are non-binding and for reference only.
```

## The facts

- The same two permissions, used the same way, were [found compliant and reinstated](2026-10-14-appeal-reinstated.md) on October 14 for 4.0.0. 4.0.2 changes neither the permissions nor how they are used.
- `storage` saves every user setting. `offscreen` runs the Shared 3D converter option. See the [main README](../README.md#december-2026-the-same-rejection-for-an-update).
- The developer [wrote an appeal the same day](2026-12-02-developer-appeal.md), citing the October appeal (case 6-2323000042053), but sent it as a reply to this email instead of using the Appeal button in the Developer Dashboard that the notice above asks for. (Corrected December 12: this line said earlier that it was filed from the Developer Dashboard.)

Back to [all correspondence](README.md)
