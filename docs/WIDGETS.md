# Embeddable widget contract v1

Registry: complaint, workshop, alerts, knowledge, laws. Read-only widgets share the public API, use self-hosted TTF, and carry Powered by Kolahbardari.org. Host sites use an HTTPS iframe with sandbox restrictions; only the dedicated embed route permits framing.

The complaint readiness widget does not determine guilt, reject complaints or submit to authorities. Public professional email may be configured in its URL fragment; no answers, case values, evidence or sensitive data are sent to the email recipient. The recipient is visibly labelled host-configured/unverified. A neutral mailto draft is opened only by the visitor, who decides whether to send. The verified lawyer directory and server-side email delivery require a distinct proof-of-ownership and explicit-consent workflow. Do not use the public repo to lodge a complaint or submit evidence.

## Live installation

Open https://kolahbardari-engine.tcommerce.workers.dev/widgets, choose a widget and copy the generated iframe. The main site https://kolahbardari.pages.dev also contains a live cross-origin demonstration. In the complaint widget, apply the host's public email, then copy. This uses a URL fragment and is not transmitted to the widget server via HTTP; third-party site visitors can see the configured destination. Never configure a private email. Example only:

```html
<iframe src="https://kolahbardari-engine.tcommerce.workers.dev/embed?widget=complaint#email=lawyer%40example.com" title="آماده‌سازی پرونده شکایت" width="100%" height="780" sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox allow-modals" referrerpolicy="no-referrer" loading="lazy" style="border:0;border-radius:12px"></iframe>
```

The example.com address is illustrative, not a verified lawyer. Use the installer's generated URL for an actual public professional address; no official or professional affiliation is asserted. Browser verification: production gallery generated the configured neutral draft link, sandbox workshop/draft, and Pages cross-origin production alert widget displayed six cited records. No test email sent.
