# Zion Discovery

This legacy entry point forwards visitors to the maintained, free online Discovery questionnaire:

- [English questionnaire](https://ziontechgroup.com/en/discovery/)
- [Questionário em português](https://ziontechgroup.com/discovery/)
- [Tools and guides](https://ziontechgroup.com/apps/)
- [Zion App Network](https://ziontechgroup.com/zion-network/)

Discovery asks seven business questions, presents up to four suggested resources on screen and requests an email copy for the participant and commercial@ziontechgroup.com. Provider acceptance is distinct from confirmed inbox delivery. No payment or meeting is required.

## Hosting

GitHub Pages publishes `main` from the repository root. The existing `CNAME` remains `discovery.ziontechgroup.com`; its DNS configuration must resolve to the GitHub Pages host. A successful Pages build does not by itself confirm public DNS availability.

## Redirect behavior

`index.html` uses a fixed HTTPS destination, retains only the five bounded UTM campaign fields, and drops other query parameters and fragments. A visible link and a no-JavaScript refresh use the same destination. This repository no longer operates a separate questionnaire or sells a Discovery report.

## Contact

commercial@ziontechgroup.com · [WhatsApp +55 11 97614-0076](https://wa.me/5511976140076)

## Verification

Check the actual redirect script with plain URLs, valid UTM fields, oversized values and arbitrary redirect/identity parameters. Confirm the public destination and Pages deployment after merging. Email receipt requires its own controlled end-to-end test.
