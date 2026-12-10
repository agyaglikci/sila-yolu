# Sila Yolu

A road-trip planner for an electric car: plan the stops on a map and see the battery, how sleepy each driver gets, where it gets dark, and the hazards on each leg.

Sleepiness is predicted on the Karolinska Sleepiness Scale with the three-process model of alertness (Åkerstedt & Folkard; equations as in Ingre et al. 2014, PLoS ONE 9:e108679). The page's "How tiredness is modelled" panel lists the assumptions and sources.

Live at https://agyaglikci.github.io/sila-yolu/

Trips can sync across devices through a secret GitHub gist, encrypted in the browser; the trip link carries its key after the `#`. API keys move between devices in a separate setup link encrypted with a passphrase. See "Devices and sync" in the page.

It is a single static page (`index.html`) plus bundled fast-charger data (`chargers-eu.json`). There is no build step; GitHub Pages serves the `main` branch as is.
