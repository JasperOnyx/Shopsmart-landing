<!--
README for Shopsmart Landing Page

This single-file HTML project is your affiliate landing page. Below are the key details and instructions for editing:

## File Overview
- **index.html** → The entire landing page (HTML, CSS, JavaScript).
- No external CSS/JS required — everything is embedded.
- Fully responsive and optimized for TikTok traffic.

## Sections
1. **Hero Section**
   - Contains headline, subheadline, and CTA button.
   - Two headline variants and two CTA texts are coded for A/B testing.
   - Default A/B split is randomized, but you can force it with URL parameters:
     - `?ab=1` → Hero headline A + CTA A
     - `?ab=2` → Hero headline B + CTA B

2. **3-Step Process**
   - Explains how the offer works in 3 simple steps.

3. **Trust Row**
   - Badges or reassurance icons to build trust.

4. **Region Notice**
   - Highlights the UK-targeted availability of the offer.

5. **Footer**
   - Contains disclaimer and links to Terms & Conditions / Privacy Policy.

6. **Notifications**
   - Synthetic social-proof popups (randomized from the provided name/message pool).
   - Timing: Visible for 5s, hidden, then wait 8s before showing the next.

## Customization
- **Affiliate Link** → Search for `AFFILIATE_URL` in the code and replace it with your actual tracking link.
- **Headlines/CTA** → At the top of the HTML, find `HEADLINE_VARIANTS` and `CTA_VARIANTS` arrays. Edit texts as you wish.
- **Notifications** → In the JavaScript section, edit the `notifications` array to change messages or names.

## Accessibility
- CTA is keyboard-focusable.
- Notifications use `aria-live="polite"`.
- Reduced motion respected for users with motion disabled.

## Hosting
- Works directly with GitHub Pages (just upload as `index.html`).
- Can be uploaded to any web host without dependencies.

-->￼Enter
