# Ingireysi Gazette

Unofficial English translation of jobs, study opportunities and public notices from the Maldives Government Gazette (gazette.gov.mv). Updated every morning.

Always check the original notice on gazette.gov.mv before applying. This site is not run by the Government of Maldives.

## Design notes (decisions made so far)

- Tabs: **Vazeefa** (jobs, teal), **Kiyevun** (study & training, violet), **Ahenihen** (other notices, amber). Each section has its own colour on cards, labels, tabs and buttons so they can be told apart at a glance. The site opens on Vazeefa.
- The separate Dhuvahuge Update tab was removed (Dec 2026). Each morning's new notices (`dhuvahuge.ids` in `data.json`) get a small **New today** label on their cards instead.
- Job cards show position, workplace and pay first. A "Total" line only appears when it differs from the pay.
- Logo: minimal deep-ocean square with a white "i" and a coral dot (`icons/logo.svg`; app icons are generated from it).
- Updated once every morning. Always link to the original notice on gazette.gov.mv; the site is clearly marked unofficial.
