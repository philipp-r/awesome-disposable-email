# Awesome Disposable Email Services

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

--------------------

## Temporary Email

### Temporary Email Services

- [Guerilla Mail](https://www.guerrillamail.com) - Free; Storage: 1 hour; Features: **API**, multiple domains, **sending emails with attachments**.
- [NoEmail.cc](https://noemail.cc) - Free; Storage: 24 hours; Features: multiple domains.
- [Email Generator](https://generator.email) - Free; Features: multiple domains, **custom domains**.
- [Fake Mail Generator](https://www.fakemailgenerator.com) - Free; Storage: 24 hours; Features: multiple domains. ([de](https://www.wegwerfemailadresse.com), [fr](https://www.adresseemailtemporaire.com), [es](https://www.emailtemporalgratis.com), [it](https://www.emailtemporanea.org))
- [FakeMail](https://www.fakemail.net) - Free; Storage: 2 weeks.
- [Maildrop](https://maildrop.cc) - Free.
- [MailGenerator](https://mailgenarator.com) - Free; Storage: 5 days; Features: no registration, receive-only, attachments up to 5 MB.
- [MailSink](https://mailsink.dev) - Free/paid; Storage: 1 hour (free) to 7 days (paid); Features: **API**, **MCP server**, OTP and verification-link extraction, **built for QA and AI agents**.
- [Inboxkitten](https://inboxkitten.com) - Free; Storage: for 3 hours.
- [NukeMail](https://nukemail.app) - Free/paid; Storage: 24 hours (free), unlimited (paid); Features: **custom usernames**, multiple domains, **access code for inbox recovery from any device**, no tracking.
- [Temp Mail 24](https://temp-mail24.com/) - Free; Receive-only; intended for short-lived, non-sensitive use.
- [TempMail10min](https://temp-mail10min.online/) - Free; Storage: 5 to 30 minutes; Features: instant disposable email, OTP verification, auto-destruct inboxes, zero logs.
- [9mail](https://9mail.xyz) - Free; Storage: 1 hour; Features: multiple domains, no registration, receive-only. ([id](https://9mail.xyz/id))
- [8½ Minute Mail](https://8m30mail.com/) - Free; Storage: 8 minutes 30 seconds; Features: no registration, OTP and Magic Link extraction, receive-only.
- [FreeCustom.Email](https://www.freecustom.email) - Free; Storage: 10 hours; Features: multiple domains, **Ad-free**.
- [TempMail Hub](https://tempmailhub.net/) - Free; Storage: selectable 10 min to 7 days; Features: 30 languages, Telegram bot, HTML-safe viewer.
- [GhosterMail](https://ghostermail.com) - Free/paid; Storage: until you delete the mailbox; Features: free account required, **API**, **MCP server**, **sending emails**, up to 60 mailboxes in one click, 16 languages.
- [Ghostmails](https://ghostmails.cc) - Free; Storage: 1 hour, extendable to 24 hours; Features: attachments, no registration, receive-only, 10 languages.
- [Temp Mail Ace](https://tempmailace.com) - Free; No sign-up; Features: instant inbox, automatic verification code and link detection, Gmail/Outlook-style addresses, **API**, 14 languages.

### Open Source Software

- [Inboxkitten](https://github.com/uilicious/inboxkitten) - Disposable email service using Mailgun API. ([Demo](https://inboxkitten.com)) `MIT License` `Javascript`
- [Maildrop](https://gitlab.com/markbeeson/maildrop) - Temporary inbox using Haraka SMTP server. ([Demo](https://maildrop.cc)) `MIT License` `Typescript`
- [Guerilla Mail](https://github.com/flashmob/GuerrillaMail) - Library for GuerrillaMail ([Demo](https://www.guerrillamail.com)) `MIT License` `PHP`
- [Maily](https://github.com/stormsia/maily) - Universal temporary email gateway aggregating 8+ disposable providers into a unified REST API and dark-mode console. ([Docs](https://stormsia.github.io/maily/)) `MIT License` `Python`

## Email Forwarding

### Email Forwarding Services

- [AnonAddy](https://anonaddy.com) - Free/paid; Features: **unlimited aliases**, **API**, custom domain (paid). ([GitHub](https://github.com/anonaddy/anonaddy))
- [SimpleLogin](https://simplelogin.io) - Free/paid; Features: 10 aliases, custom domain (paid). ([GitHub](https://github.com/simple-login))
- [NoEmail.cc](https://noemail.cc/fwd) - Free; Features: one alias, multiple domains.
- [Shitmail](https://www.shitmail.org) - Free; Up to 3 months.
- [anon.li](https://anon.li) - Free/paid; Features: 10 aliases (free), replies through the alias, custom domains, **PGP-encrypted forwarding**, tracker removal, **API**. ([GitHub](https://github.com/anondotli/anon.li))

### Open Source Software

- [AnonAddy](https://github.com/anonaddy/anonaddy) - Email aliases for email forwarding. ([Demo](https://anonaddy.com)) `AGPL-3.0 license` `PHP`
- [Simpleogin](https://github.com/simple-login) - Email aliases for email forwarding. ([Demo](https://simplelogin.io)) `AGPL-3.0 license` `Python`
- [Spamgourmet](https://github.com/spamgourmet/spamgourmet) ([Demo](https://www.spamgourmet.com)) `-` `Perl`

## Disposable Phone Numbers

Phone-side counterpart to disposable email — same use case (avoid handing out your real identifier when signing up), different channel.

### Services

- [VerifySMS](https://verifysms.app) - Pay-per-use (from USD 0.10); Coverage: 200+ countries / 500+ services; Features: REST **API**, automatic refund within 20 minutes if SMS does not arrive; iOS & Android App.
- [5SIM](https://5sim.net) - Pay-per-use (from USD 0.01); Coverage: Multiple; Features: REST **API**, mix of real and virtual numbers.
- [SMS-Activate](https://sms-activate.io) - Pay-per-use; Coverage: Multiple; Features: REST **API**, large service catalog.
- [SMSPool](https://www.smspool.net) - Pay-per-use; Coverage: Multiple; Features: REST **API**, marketplace model.
- [V Numbers](https://v-numbers.com/) - Pay-per-use.

--------------------

## Links

- [Mailcheck](https://www.mailcheck.ai) - API to check if an email address is a known disposable email address.
- [disposable-list-audit](https://github.com/yasaiiko/disposable-list-audit) - Weekly check of which open disposable-email blocklists also block forwarding/relay services (SimpleLogin, addy.io, Firefox Relay, DuckDuckGo, Apple Hide My Email).
- [Disposable Email Checker](https://ghostmails.cc/disposable-email-checker) - Checks a domain against three open disposable-email blocklists, entirely in the browser.
- [signup-guard](https://github.com/moonetix/signup-guard) - Node.js and PHP library that checks sign-up addresses against the disposable-email-domains list, with email normalization and typo suggestions.
- [Track Awesome List](https://www.trackawesomelist.com) - Get the latest updates.

## License

This list is under the [Creative Commons Attribution-ShareAlike 3.0 Unported](LICENSE) License.
