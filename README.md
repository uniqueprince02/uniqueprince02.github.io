# Game Website (free on GitHub Pages)

Privacy policy + app-ads.txt + admin panel (config.json) for your Android games.

1. Use this template. Repository name must be exactly `uniqueprince02.github.io`, Public.
2. Edit `site.json`: your name, email, app name.
3. Edit `app-ads.txt`: put your AdMob publisher ID (`pub-2196555389624975`).
4. Settings > Pages > Deploy from a branch > `main` > Save.
5. Your links: `https://uniqueprince02.github.io`, `/privacy.html`, `/app-ads.txt`, `/config.json`.

**Remote ads control:** `config.json` is the shared ads configuration for Pouvo Colour Sort and Polar Blast. Point both games at `https://uniqueprince02.github.io/config.json`; editing this file controls ads in both games the next time each app fetches the settings. `adsEnabled` turns ads on or off, while `interstitialEvery`, `interstitialMinGapSec`, and `firstInterstitialLevel` control interstitial frequency and timing. Both games must implement fetching and honoring these fields for remote control to take effect.
