# OSINT

*made by vensil*

Desktopová aplikace v Pythonu, která na jednom místě otevírá OSINT weby a síťové nástroje.

## Funkce
- odkazy na OSINT Framework a OSINT-UI Investigation Graph
- spuštění Zenmapu (s volbou profilu) a Wiresharku
- whois, DNS a místní IP adresa
- historie cílů, uložení výpisu, dva barevné motivy

## Spuštění
Potřebuješ Python 3.8 nebo novější. Nmap, Zenmap a Wireshark se instalují zvlášť
(aplikace s tím pomůže).

```bash
python osint_zenmap.py
```

Na Debianu a Ubuntu může být potřeba `sudo apt install python3-tk`.

## EXE pro Windows
```bash
pip install pyinstaller
pyinstaller --onefile --windowed --name OSINT osint_zenmap.py
```

## Pravidla používání
Skenuj a zachytávej provoz jen na vlastních zařízeních a sítích, nebo tam, kde máš
výslovné povolení. Za použití aplikace odpovídá uživatel.

Projekt není spojen s autory OSINT Framework, OSINT-UI, Nmap ani Wireshark.
