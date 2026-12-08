# Tasklist

Úlohy, kalendár a pripomienky pre Windows. Aplikácia sa synchronizuje s vlastným serverom Tasklist a funguje aj bez pripojenia.

Pre Windows 10 (2004+) a Windows 11, x64.

## Stiahnuť

[Stiahnuť Tasklist.exe](https://github.com/enthilza/tasklist-win/releases/latest/download/Tasklist.exe) · [Všetky vydania](https://github.com/enthilza/tasklist-win/releases)

Samostatné EXE obsahuje .NET runtime, nič sa neinštaluje. Ulož ho do priečinka, kde máš právo zapisovať, a spusti.

Na synchronizáciu potrebuješ účet na serveri Tasklist. V jeho webovom rozhraní si vytvor pripojenie zariadenia a reťazec vlož do aplikácie. Bez servera aplikácia pracuje iba s lokálnymi úlohami.

## Aktualizácie

Aplikácia pri štarte overí, či existuje novšie vydanie, a tlačidlom aktualizácie to môžeš skontrolovať aj ručne. Inštaluje sa až po tvojom potvrdení.

Každé vydanie obsahuje `Tasklist.exe`, `update.json` a `update.sig`. Aplikácia overí digitálny podpis popisu vydania (RSA/SHA-256) zabudovaným verejným kľúčom a potom veľkosť, kontrolný súčet SHA-256 a verziu stiahnutého EXE. Nové EXE musí pred výmenou úspešne naštartovať. Ak kontrola zlyhá, pôvodné EXE zostane bez zmeny.

Nejde o Windows Authenticode podpis, preto môže Windows SmartScreen pri prvom spustení zobraziť upozornenie.

## Súkromie

Aplikácia komunikuje iba so serverom, ktorý si v nej nastavíš, a pri kontrole aktualizácií s GitHubom. Úlohy, nastavenia a šifrovaný prístupový token sú v `%LOCALAPPDATA%\Tasklist`.

## Licencie

Aplikácia obsahuje .NET runtime a knižnicu Microsoft.Toolkit.Uwp.Notifications, obe pod licenciou MIT. Znenie je v súbore [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Tento repozitár obsahuje iba distribučné súbory a informácie o vydaniach.
