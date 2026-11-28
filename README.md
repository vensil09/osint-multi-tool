import glob
import ipaddress
import json
import os
import re
import shutil
import socket
import subprocess
import sys
import tempfile
import threading
import tkinter as tk
import urllib.request
import webbrowser
from pathlib import Path
from tkinter import filedialog, messagebox
from tkinter.scrolledtext import ScrolledText

# oficiální instalátor z nmap.org; při nové verzi uprav číslo
INSTALATOR = "https://nmap.org/dist/nmap-7.993-setup.exe"
NASTAVENI = Path.home() / ".love_osint.json"

MOTIVY = {
    "neon": {"pozadi": "#000000", "tlacitko": "#ff2bd6", "text": "#00f6ff",
             "pole": "#161032", "na_tlacitku": "#000000", "nadpis": "#ff2bd6"},
    "cute": {"pozadi": "#ffe6ef", "tlacitko": "#ff66b3", "text": "#a3195b",
             "pole": "#ffffff", "na_tlacitku": "#ffffff", "nadpis": "#a3195b"},
}

PROFILY = {
    "Jen otevřít (profil vyberu sám)": None,
    "Rychlý sken": "Quick scan",
    "Běžný sken": "Regular scan",
    "Podrobný sken": "Intense scan",
}


# ---------- logika ----------

def nacti_nastaveni():
    data = {"zenmap": "", "wireshark": "", "historie": [], "motiv": "neon"}
    try:
        data.update(json.loads(NASTAVENI.read_text(encoding="utf-8")))
    except (OSError, ValueError, TypeError):
        pass
    return data


def uloz_nastaveni():
    try:
        NASTAVENI.write_text(json.dumps(nastaveni, indent=2), encoding="utf-8")
    except OSError as chyba:
        vypis(f"Nastavení se nepodařilo uložit: {chyba}")


def over_cil(text):
    """Vrátí platnou IP adresu nebo doménu, jinak None."""
    text = text.strip().rstrip(".")
    try:
        return str(ipaddress.ip_address(text))
    except ValueError:
        pass
    cast = r"(?!-)[A-Za-z0-9-]{1,63}(?<!-)"
    if len(text) <= 253 and re.fullmatch(rf"({cast}\.)+[A-Za-z][A-Za-z0-9-]+", text):
        return text.lower()
    return None


def whois_dotaz(server, dotaz):
    with socket.create_connection((server, 43), timeout=15) as spojeni:
        spojeni.sendall((dotaz + "\r\n").encode("ascii"))
        data = b""
        while cast := spojeni.recv(4096):
            data += cast
    return data.decode("utf-8", errors="replace")


def whois(cil):
    odpoved = whois_dotaz("whois.iana.org", cil)
    odkaz = re.search(r"^refer:\s*(\S+)", odpoved, re.MULTILINE)
    return whois_dotaz(odkaz.group(1), cil) if odkaz else odpoved


def dns(cil):
    try:
        ipaddress.ip_address(cil)
    except ValueError:
        adresy = sorted({z[4][0] for z in socket.getaddrinfo(cil, None)})
        return f"IP adresy pro {cil}:\n" + "\n".join(adresy)
    return f"Jméno pro {cil}: {socket.gethostbyaddr(cil)[0]}"


def moje_ip():
    # UDP spojení nic neposílá, jen zjistí použitou síťovou kartu
    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
        s.connect(("192.0.2.1", 80))
        return f"Místní IP adresa: {s.getsockname()[0]}"


def hledej_zenmap():
    if nastaveni["zenmap"] and os.path.isfile(nastaveni["zenmap"]):
        return nastaveni["zenmap"]
    nalezeno = shutil.which("zenmap")
    if nalezeno:
        return nalezeno
    for promenna in ("ProgramFiles(x86)", "ProgramFiles"):
        koren = os.environ.get(promenna)
        if not koren:
            continue
        for vzor in ("zenmap.exe", "zenmap.bat", "zenmap/zenmap.exe", "zenmap/bin/zenmap.exe"):
            for cesta in glob.glob(os.path.join(koren, "Nmap", vzor)):
                return cesta
    return None


def hledej_nmap():
    nalezeno = shutil.which("nmap")
    if nalezeno:
        return nalezeno
    for promenna in ("ProgramFiles(x86)", "ProgramFiles"):
        cesta = os.path.join(os.environ.get(promenna, ""), "Nmap", "nmap.exe")
        if os.path.isfile(cesta):
            return cesta
    return None


def hledej_wireshark():
    if nastaveni["wireshark"] and os.path.isfile(nastaveni["wireshark"]):
        return nastaveni["wireshark"]
    nalezeno = shutil.which("wireshark")
    if nalezeno:
        return nalezeno
    for promenna in ("ProgramFiles", "ProgramFiles(x86)"):
        cesta = os.path.join(os.environ.get(promenna, ""), "Wireshark", "Wireshark.exe")
        if os.path.isfile(cesta):
            return cesta
    return None


# ---------- akce ----------

def vypis(text):
    vystup.insert("end", text.rstrip() + "\n\n")
    vystup.see("end")


def na_pozadi(prace):
    def beh():
        try:
            text = prace()
        except (OSError, UnicodeError) as chyba:
            text = f"Chyba: {chyba}"
        okno.after(0, vypis, text)

    threading.Thread(target=beh, daemon=True).start()


def ziskej_cil():
    cil = over_cil(vstup.get())
    if not cil:
        messagebox.showerror("Chyba", "Zadej IP adresu nebo doménu, např. example.com")
        return None
    nastaveni["historie"] = [cil] + [h for h in nastaveni["historie"] if h != cil][:7]
    uloz_nastaveni()
    obnov_historii()
    return cil


def dotaz(funkce, nazev):
    cil = ziskej_cil()
    if cil:
        vypis(f"{nazev}: {cil} ...")
        na_pozadi(lambda: funkce(cil))


def vyber_zenmap():
    cesta = filedialog.askopenfilename(title="Vyber spouštěcí soubor Zenmapu (.exe nebo .bat)")
    if cesta:
        nastaveni["zenmap"] = cesta
        uloz_nastaveni()
        vypis(f"Cesta k Zenmapu uložena:\n{cesta}")
    return cesta


def spust_zenmap(udalost=None):
    cil = ziskej_cil()
    if not cil:
        return
    zenmap = hledej_zenmap()
    if not zenmap:
        if messagebox.askyesno("Zenmap", "Zenmap jsem nenašel. Máš ho nainstalovaný?"):
            zenmap = vyber_zenmap()
        else:
            nainstaluj()
    if not zenmap:
        return
    prikaz = [zenmap, "-t", cil]
    profil = PROFILY[profil_volba.get()]
    if profil:
        prikaz += ["-p", profil]
    try:
        subprocess.Popen(prikaz)
        vypis(f"Spouštím Zenmap pro {cil}")
    except OSError as chyba:
        vypis(f"Zenmap se nepodařilo spustit: {chyba}\nZkus 'Vybrat Zenmap'.")


def vyber_wireshark():
    cesta = filedialog.askopenfilename(title="Vyber spouštěcí soubor Wiresharku")
    if cesta:
        nastaveni["wireshark"] = cesta
        uloz_nastaveni()
        vypis(f"Cesta k Wiresharku uložena:\n{cesta}")
    return cesta


def spust_wireshark():
    cil = None
    if vstup.get().strip():
        cil = ziskej_cil()
        if not cil:
            return
    wireshark = hledej_wireshark()
    if not wireshark:
        if messagebox.askyesno("Wireshark", "Wireshark jsem nenašel. Máš ho nainstalovaný?"):
            wireshark = vyber_wireshark()
        else:
            nainstaluj_wireshark()
    if not wireshark:
        return
    prikaz = [wireshark]
    if cil:
        prikaz += ["-f", f"host {cil}"]  # předvyplní filtr zachytávání
    try:
        subprocess.Popen(prikaz)
        vypis("Spouštím Wireshark")
    except OSError as chyba:
        vypis(f"Wireshark se nepodařilo spustit: {chyba}")


def nainstaluj_wireshark():
    if not messagebox.askyesno("Instalace", "Nainstalovat Wireshark?"):
        return
    if shutil.which("apt-get") and shutil.which("pkexec"):
        vypis("Instaluji Wireshark, počkej...")
        na_pozadi(apt_wireshark)
    else:
        vypis("Otevírám stránku ke stažení, spusť stažený instalátor.")
        webbrowser.open("https://www.wireshark.org/download.html")


def apt_wireshark():
    # noninteractive: instalace se nezasekne na otázce v terminálu
    vysledek = subprocess.run([
        "pkexec", "env", "DEBIAN_FRONTEND=noninteractive",
        "apt-get", "install", "-y", "wireshark",
    ])
    if vysledek.returncode == 0:
        return "Wireshark nainstalován."
    return "Instalace selhala, viz https://www.wireshark.org/download.html"


def nainstaluj():
    if not messagebox.askyesno("Instalace", "Nainstalovat Nmap a Zenmap?"):
        return
    if sys.platform == "win32":
        vypis("Stahuji instalátor, počkej...")
        na_pozadi(stahni)
    elif shutil.which("apt-get") and shutil.which("pkexec"):
        vypis("Instaluji, počkej...")
        na_pozadi(apt_instalace)
    else:
        webbrowser.open("https://nmap.org/download.html")


def stahni():
    soubor = os.path.join(tempfile.mkdtemp(), "nmap-setup.exe")
    with urllib.request.urlopen(INSTALATOR, timeout=60) as zdroj, open(soubor, "wb") as cil:
        shutil.copyfileobj(zdroj, cil)
    os.startfile(soubor)  # Windows si vyžádá potvrzení správce
    return "Dokonči instalaci a pak klikni na Kontrola instalace."


def apt_instalace():
    vysledek = subprocess.run(["pkexec", "apt-get", "install", "-y", "nmap", "zenmap"])
    if vysledek.returncode == 0:
        return "Nainstalováno."
    return "Instalace selhala, viz https://nmap.org/download.html"


def kontrola():
    vypis(
        "Kontrola instalace:\n"
        f"Nmap: {hledej_nmap() or 'NENALEZEN'}\n"
        f"Zenmap: {hledej_zenmap() or 'NENALEZEN'}\n"
        f"Wireshark: {hledej_wireshark() or 'NENALEZEN'}"
    )


def uloz_vysledek():
    cesta = filedialog.asksaveasfilename(
        defaultextension=".txt", filetypes=[("Text", "*.txt")]
    )
    if not cesta:
        return
    try:
        Path(cesta).write_text(vystup.get("1.0", "end"), encoding="utf-8")
        vypis(f"Uloženo do {cesta}")
    except OSError as chyba:
        vypis(f"Uložení selhalo: {chyba}")


def obnov_historii():
    for prvek in historie.winfo_children():
        prvek.destroy()
    for i, cil in enumerate(nastaveni["historie"]):
        t = tlacitko(historie, cil, lambda c=cil: vloz(c))
        t.grid(row=i // 4, column=i % 4, sticky="ew", padx=2, pady=2)
    obarvi(historie)


def vloz(cil):
    vstup.delete(0, "end")
    vstup.insert(0, cil)


# ---------- vzhled ----------

def tlacitko(rodic, text, akce):
    t = tk.Button(rodic, text=text, command=akce, relief="flat",
                  font=("Courier", 10, "bold"), cursor="hand2")
    # rozsvícení po najetí myší
    t.bind("<Enter>", lambda _: t.config(bg=MOTIVY[nastaveni["motiv"]]["text"]))
    t.bind("<Leave>", lambda _: t.config(bg=MOTIVY[nastaveni["motiv"]]["tlacitko"]))
    return t


def obarvi(prvek):
    m = MOTIVY[nastaveni["motiv"]]
    if isinstance(prvek, tk.Button):
        prvek.config(bg=m["tlacitko"], fg=m["na_tlacitku"], activebackground=m["text"])
    elif isinstance(prvek, (tk.Entry, tk.Text)):
        prvek.config(bg=m["pole"], fg=m["text"], insertbackground=m["text"])
    elif isinstance(prvek, tk.Label):
        prvek.config(bg=m["pozadi"], fg=m["text"])
    elif isinstance(prvek, (tk.Tk, tk.Frame)):
        prvek.config(bg=m["pozadi"])
    for dite in prvek.winfo_children():
        obarvi(dite)
    if prvek is okno:
        nadpis.config(fg=m["nadpis"])


def prepni_motiv():
    nastaveni["motiv"] = "cute" if nastaveni["motiv"] == "neon" else "neon"
    uloz_nastaveni()
    obarvi(okno)


def rada(*polozky):
    ram = tk.Frame(okno)
    ram.pack(fill="x", padx=20, pady=3)
    for text, akce in polozky:
        tlacitko(ram, text, akce).pack(side="left", fill="x", expand=True, padx=2)


if __name__ == "__main__":
    nastaveni = nacti_nastaveni()
    if nastaveni["motiv"] not in MOTIVY:
        nastaveni["motiv"] = "neon"

    okno = tk.Tk()
    okno.title("OSINT")
    okno.geometry("720x760")

    nadpis = tk.Label(okno, text="OSINT", font=("Courier", 24, "bold"))
    nadpis.pack(pady=(8, 0))
    tk.Label(okno, text="made by vensil", font=("Courier", 9)).pack(pady=(0, 6))
    rada(("Otevřít OSINT Framework",
          lambda: webbrowser.open("https://osintframework.com/")))
    rada(("OSINT-UI Investigation Graph",
          lambda: webbrowser.open(
              "https://osint-ui.com/login?next=%2Fen%2Fapp%3Ftool%3DINVESTIGATION")))

    tk.Label(okno, text="IP nebo doména (jen s povolením):").pack(pady=(6, 2))
    vstup = tk.Entry(okno, font=("Courier", 14), justify="center")
    vstup.pack(fill="x", padx=22)
    vstup.bind("<Return>", spust_zenmap)
    historie = tk.Frame(okno)
    historie.pack(padx=20, pady=3)

    profil_volba = tk.StringVar(value=next(iter(PROFILY)))
    menu = tk.OptionMenu(okno, profil_volba, *PROFILY)
    menu.pack(pady=3)

    rada(("Otevřít v Zenmapu", spust_zenmap))
    rada(("Whois", lambda: dotaz(whois, "Whois")),
         ("DNS", lambda: dotaz(dns, "DNS")),
         ("Moje IP", lambda: na_pozadi(moje_ip)))
    rada(("Kontrola instalace", kontrola), ("Vybrat Zenmap", vyber_zenmap),
         ("Instalovat Nmap", nainstaluj))
    rada(("Otevřít Wireshark", spust_wireshark), ("Vybrat Wireshark", vyber_wireshark),
         ("Instalovat Wireshark", nainstaluj_wireshark))
    rada(("Uložit výsledek", uloz_vysledek), ("Změnit motiv", prepni_motiv))

    vystup = ScrolledText(okno, font=("Courier", 10), height=10)
    vystup.pack(fill="both", expand=True, padx=22, pady=8)

    obnov_historii()
    obarvi(okno)
    kontrola()
    okno.mainloop()
