# Mobile app security (MASVS)

Mobile applications have their own common failure modes: insecure local storage, weak certificate validation, leftover debug interfaces, and sensitive data in logs or screenshots. [OWASP MASVS](https://owasp.org/www-project-mobile-app-security/) (Mobile Application Security Verification Standard) is a public standard you can map a defensive review to, together with the related testing guide.

Use the current official MASVS text when you run a formal review. This chapter is only an orientation.

## A defensive path that stays legal

Test applications you publish, applications you have written permission to test, or sample applications provided for training. Do not sideload a random employer’s internal app onto a jailbroken personal phone “to see,” and do not publish findings about an app whose vendor did not invite the test.

A reasonable first review, mapped loosely to MASVS themes:

- What data is stored on the device, and is it protected when the device is locked?
- Does the app validate TLS properly, or does it accept a user-installed certificate in production builds?
- Are debug or backup flags left on in the release you ship?
- What ends up in logs, crash reports and analytics?
- How is authentication stored, and can a stolen backup recover a session?

Fix the release process (build types, secret handling, dependency updates) as carefully as you fix a single call site.

## People and tools

Emulators and official testing builds are the right place to start. Platform rules (Apple, Google, and your organisation’s MDM) still apply. If a test requires bypassing platform security on a device you do not own, stop.

As with web work, do not put production tokens, customer lists or traffic exports into an assistant. Official [SiberAI documentation](https://siberai.net/en), [security notes](https://siberai.net/en/security) and the [quickstart](https://siberai.net/en/docs/quickstart) are the product references if you need a writing or study aid after you have redacted the material.

Related chapters: [OWASP Top 10](../web/owasp-top-10.md) for shared web/API issues, and [Disclosure](disclosure.md) if you are reporting a weakness in an app that invited reports.
