# archiving-social-media
Holds all scripts and or documentation related to social media archiving including related pilot projects 

> **Gearchiveerd project.** Deze repository wordt niet meer onderhouden.
> De scripts documenteren de werkwijze van het pilootproject. Ze werken
> waarschijnlijk niet meer tegen de huidige platformen: de gratis toegang tot
> de Twitter API verdween in 2023, en Facebook, LinkedIn en Google wijzigen
> geregeld hun pagina's, waardoor scrapers breken.

## Installatie

Gebruikte omgeving (2023): Python 3.9.6, macOS op Apple Silicon.
`requirements.txt` bevat de rechtstreeks gebruikte packages,
`requirements-2023-macos-arm64.txt` de volledige omgeving.

Maak een virtual environment aan en installeer in deze volgorde
(detectron2 moet gebouwd worden nadat torch geïnstalleerd is):

```bash
grep -v detectron2 requirements.txt > /tmp/req.txt
python3 -m pip install -r /tmp/req.txt
python3 -m pip install --no-build-isolation "$(grep detectron2 requirements.txt)"
```

## Inhoud

* [facebook](facebook/): bevat een script om profielfoto's te downloaden van Facebookaccounts waar je de identifier van hebt. Meer informatie vind je in de [README](facebook/README.md). Het bevat ook een onafgewerkt script om identifiers van Facebookaccounts geautomatiseerd te valideren. Op basis van naam en woonplaats zal het script controleren of het account wel van de juiste persoon is.
* [linkedin](linkedin/): bevat een script om profielfoto's te downloaden van LinkedInaccounts waar je de identifier van hebt. Meer informatie vind je in de [README](linkedin/README.md)
* [twitter](twitter/): bevat scripts om profielfoto's te downloaden van Twitteraccounts waar je de identifier van hebt.
* [mediawiki](mediawiki/): bevat een script om foto's te downloaden van Mediawiki sites, zoals Wikimedia Commons. Het script verwacht dat de naam van het bestand opgenomen is in een CSV.
* [find_social_media_accounts.py](find_social_media_accounts.py) is een script om geautomatiseerd socialemediaprofielen op Twitter, Facebook, LinkedIn en Instagram van politici te zoeken via Google. Het script vereist een CSV met minstens de kolommen 'volledige naam', 'QID', 'gemeente' en 'partij'.
* [clean_photos.py](clean_photos.py) is een script dat via gezichtsdetectie nagaat of de gevonden foto's een portret zijn. De resultaten worden neergeschreven in een CSV.
* [sample-data](sample-data/) bevat een sample waarmee je de verschillende scripts kan testen.

Voor vragen en problemen kan je een issue aanmaken.

