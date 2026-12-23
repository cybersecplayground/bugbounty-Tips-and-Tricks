
# 🔥 Bypassing the AWS WAF — Popover API XSS
<img width="1280" height="770" alt="Bypassing the AWS WAF — Popover API XSS - Cybersecplayground" src="https://github.com/user-attachments/assets/5b5ed23b-a6d7-45bb-9c4d-f1dfa3ee21ab" />

WAFs aren't always the wall they're cracked up to be. Here's a payload that slips past AWS WAF filtering by abusing an often-overlooked browser feature: **the Popover API**.

## 💥 The Payload

```html
<strong>
  <button popovertarget=x>click me</button>
  <test onbeforetoggle=alert(document.domain) popover id=x>aaa</aaa>
</strong>
```

## 🧠 How It Works

### 1. `button popovertarget=x`

A native button that toggles the popover element with `id=x`. No JavaScript required to trigger it.

### 2. `test popover id=x onbeforetoggle=...`

A custom element marked as a popover. The `onbeforetoggle` event fires *before* the popover opens or closes, and it's a valid inline event handler on popover elements.

### 3. `alert(document.domain)`

Executes the moment the user clicks the button, proving XSS without needing `<script>`, `onerror`, or any of the usual suspects WAFs signature-match against.

## 🛡️ Why It Bypasses the WAF

The payload avoids classic XSS vectors (no `<script>`, no `onload`, no `javascript:` URI).

It leans on the newer Popover API and the `onbeforetoggle` event — event handlers that many WAF rule sets simply don't have signatures for yet.

The `<strong>` wrapper and benign-looking `<test>` custom tag further help it blend in.

## 🎯 The Takeaway

WAFs are a layer, not a fix.

Modern web platform features ship faster than WAF rule sets update — attackers only need one un-signatured event handler and one user click.

Always pair WAFs with:

- Output encoding
- Content Security Policy (CSP)
- Proper input sanitization

## ⚠️ Disclaimer

Educational purposes only. Test only on systems you're authorized to assess.

## 📢 Follow CybersecPlayground

Follow **[@cybersecplayground](https://t.me/cybersecplayground)** for more web security research, XSS techniques, WAF bypass analysis, and practical cybersecurity knowledge.

Join us, share your findings, and help others learn how to protect themselves.

## 🏷️ Tags

#Cybersecurity #XSS #AWSWAF #WAFBypass #WebSecurity #BugBounty #PenTesting #AppSec #CyberSecPlayground #PopoverAPI #OWASP #InfoSec
