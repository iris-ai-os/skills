# Layout für PDFs aus IRIS Radar

Nachbau des IRIS-Layouts aus `werkzeuge/pdf` (Repo) für die Codeausführung in Claude: nur Python und reportlab, keine Schriftdateien, kein Browser. Statt Source Sans 3 und Newsreader stehen Helvetica und Times; Farben, Ränder, Deckblatt, Kopf, Fuß und Wasserzeichen entsprechen dem Original.

Helvetica und Times decken nur westeuropäische Zeichen ab (Zeichensatz Windows-1252); Zeichen wie Pfeile, ≥ oder ✓ können im PDF fehlen. Das Skript ersetzt solche Zeichen vor dem Rendern nicht stillschweigend, sondern listet sie auf; der Skill nennt sie im Hinweis an die Person.

| Element | Vorgabe |
| --- | --- |
| Seite | A4, Ränder oben 24 mm, rechts 22 mm, unten 22 mm, links 22 mm |
| Deckblatt | Hintergrund #F7F5F0, Wortmarke IRIS in #2F5D62, Titel 40 pt Serif, Untertitel 14 pt, Linie und zwei Metazeilen unten |
| Inhalt | eigene Seite "Inhalt", Einträge aus Überschriften zweiter und dritter Ebene, mit Seitenzahl und Lesezeichen |
| Kopf | links IRIS, rechts der Titel, 8 pt #8A857B |
| Fuß | links "Seite X von Y", rechts CONFIDENTIAL |
| Text | 10,5 pt, Zeilenabstand 15,5 pt, Farbe #22201C |
| Tabellen | Kopfzeile #EFECE5 in Versalien 7,5 pt, Zellen 8,5 pt, Linien #E3DFD6, Kopf wiederholt sich auf Folgeseiten |
| Wasserzeichen | ENTWURF, 88 pt, 5 Prozent Deckung, schräg, nicht auf dem Deckblatt |

Das Markdown darf enthalten: Überschriften (`#` bis `####`), Absätze, Listen mit `-` oder `1.`, Tabellen mit `|`, Zitate mit `>`, Codeblöcke, **fett**, *kursiv*, `Code`. Links erscheinen nur als Text. Leere Abschnitte (Überschrift ohne Inhalt bis zur nächsten gleich hohen oder höheren Überschrift) lässt das Skript weg, auch im Inhaltsverzeichnis, und nennt sie.

Aufruf (fehlt reportlab, zuerst `pip install reportlab`):

```
python3 iris_pdf.py bericht.md account-<slug>-<datum>.pdf "Account: <Name>" "<Untertitel>" "Stand <Datum>" "ungeprüft"
```

Mit `--ohne-entwurf` am Ende entfällt das Wasserzeichen, nur für geprüfte Berichte auf Wunsch.

## Skript iris_pdf.py

```python
"""PDF im IRIS-Layout aus Markdown, nur mit reportlab.
Aufruf: python3 iris_pdf.py ein.md aus.pdf "Titel" "Untertitel" "Meta 1" "Meta 2" [--ohne-entwurf]"""
import re
import sys
from xml.sax.saxutils import escape

from reportlab.lib.colors import HexColor
from reportlab.lib.enums import TA_LEFT
from reportlab.lib.pagesizes import A4
from reportlab.lib.styles import ParagraphStyle
from reportlab.lib.units import mm
from reportlab.platypus import (BaseDocTemplate, Frame, NextPageTemplate, PageBreak, PageTemplate, Paragraph,
                                Spacer, Table, TableStyle)
from reportlab.platypus.tableofcontents import TableOfContents

TINTE, GRAU, HELL, PAPIER, AKZENT, LINIE, FLAECHE = (HexColor(c) for c in (
    "#22201C", "#5E5A52", "#8A857B", "#F7F5F0", "#2F5D62", "#E3DFD6", "#EFECE5"))
SANS, SANS_B, SERIF = "Helvetica", "Helvetica-Bold", "Times-Roman"
B, H = A4
RAND = dict(oben=24 * mm, rechts=22 * mm, unten=22 * mm, links=22 * mm)

S = {
    "text": ParagraphStyle("text", fontName=SANS, fontSize=10.5, leading=15.5, textColor=TINTE, spaceAfter=2.5 * mm),
    "h1": ParagraphStyle("h1", fontName=SERIF, fontSize=26, leading=30, textColor=TINTE, spaceAfter=6 * mm),
    "h2": ParagraphStyle("h2", fontName=SANS_B, fontSize=14, leading=18, textColor=TINTE, spaceBefore=8 * mm,
                         spaceAfter=3 * mm, keepWithNext=1),
    "h3": ParagraphStyle("h3", fontName=SANS_B, fontSize=11.5, leading=15, textColor=TINTE, spaceBefore=5 * mm,
                         spaceAfter=2 * mm, keepWithNext=1),
    "zitat": ParagraphStyle("zitat", fontName=SANS, fontSize=10.5, leading=15.5, textColor=GRAU, leftIndent=4 * mm,
                            borderPadding=(0, 0, 0, 3 * mm), spaceAfter=3 * mm),
    "th": ParagraphStyle("th", fontName=SANS_B, fontSize=7.5, leading=9.5, textColor=GRAU, alignment=TA_LEFT),
    "td": ParagraphStyle("td", fontName=SANS, fontSize=8.5, leading=11.5, textColor=TINTE),
    "inhalt": ParagraphStyle("inhalt", fontName=SERIF, fontSize=24, leading=28, textColor=TINTE, spaceAfter=8 * mm),
}
TOC_STILE = [ParagraphStyle("t1", fontName=SANS, fontSize=10, leading=16, textColor=TINTE),
             ParagraphStyle("t2", fontName=SANS, fontSize=10, leading=15, textColor=GRAU, leftIndent=5 * mm)]


def inline(t):
    """Markdown in einer Zeile zu reportlab-Markup: fett, kursiv, Code, Links (nur der Text)."""
    t = escape(t)
    t = re.sub(r"\[([^\]]+)\]\([^)]+\)", r"\1", t)
    t = re.sub(r"`([^`]+)`", r'<font name="Courier" size="9">\1</font>', t)
    t = re.sub(r"\*\*(.+?)\*\*", r"<b>\1</b>", t)
    return re.sub(r"(?<![\w*])\*(?!\s)(.+?)(?<!\s)\*(?![\w*])", r"<i>\1</i>", t)


def tabelle(zeilen, breite):
    zellen = [[c.strip() for c in z.strip().strip("|").split("|")] for z in zeilen
              if not re.fullmatch(r"\|?[\s:|-]+\|?", z.strip())]
    n = max(len(z) for z in zellen)
    zellen = [z + [""] * (n - len(z)) for z in zellen]
    # jede Spalte mindestens 14 mm, der Rest nach Textlänge
    laenge = [max(min(len(z[i]), 60) for z in zellen) for i in range(n)]
    rest = max(breite - n * 14 * mm, 0)
    spalten = [14 * mm + rest * l / (sum(laenge) or 1) for l in laenge]
    daten = [[Paragraph(inline(c.upper()), S["th"]) for c in zellen[0]]]
    daten += [[Paragraph(inline(c), S["td"]) for c in z] for z in zellen[1:]]
    t = Table(daten, colWidths=spalten, repeatRows=1, hAlign="LEFT")
    t.setStyle(TableStyle([("BACKGROUND", (0, 0), (-1, 0), FLAECHE), ("VALIGN", (0, 0), (-1, -1), "TOP"),
                           ("LINEBELOW", (0, 0), (-1, -1), 0.5, LINIE),
                           ("TOPPADDING", (0, 0), (-1, -1), 1.8 * mm), ("BOTTOMPADDING", (0, 0), (-1, -1), 1.8 * mm),
                           ("LEFTPADDING", (0, 0), (-1, -1), 2 * mm), ("RIGHTPADDING", (0, 0), (-1, -1), 2 * mm)]))
    return [t, Spacer(1, 4 * mm)]


KOPF = re.compile(r"\A---\n.*?\n---\n", re.S)  # Kopf der IRIS-Seite


def leere_abschnitte_weg(md):
    """Entfernt Abschnitte ohne Inhalt: Überschrift, unter der bis zur nächsten gleich hohen oder höheren
    Überschrift nur Leerzeilen oder weitere leere Überschriften stehen. Gibt (Markdown, weggelassene Titel) zurück."""
    zeilen, ebenen, im_code = md.splitlines(), [], False
    for z in zeilen:
        if z.lstrip().startswith("```"):
            im_code = not im_code
            ebenen.append(None)
            continue
        m = None if im_code else re.match(r"(#{1,4})\s+\S", z)
        ebenen.append(len(m.group(1)) if m else None)
    weg, titel = set(), []
    for i, e in enumerate(ebenen):
        if e is None or i in weg:
            continue
        ende = next((j for j in range(i + 1, len(zeilen)) if ebenen[j] is not None and ebenen[j] <= e), len(zeilen))
        if all(ebenen[j] is not None or not zeilen[j].strip() for j in range(i + 1, ende)):
            weg.update(range(i, ende))
            titel.append(zeilen[i].lstrip("#").strip())
    return "\n".join(z for i, z in enumerate(zeilen) if i not in weg) + "\n", titel


def fehlende_zeichen(md):
    """Zeichen, die Helvetica und Times (Windows-1252) nicht darstellen."""
    return sorted({c for c in md if c not in "\n\t" and not c.encode("cp1252", "ignore")})


def bloecke(md, titel, breite):
    md = KOPF.sub("", md)  # Kopf der IRIS-Seite fällt weg
    zeilen, out, i, erste_h1 = md.splitlines(), [], 0, True
    while i < len(zeilen):
        z = zeilen[i]
        if not z.strip():
            i += 1
            continue
        if z.lstrip().startswith("```"):
            j = i + 1
            while j < len(zeilen) and not zeilen[j].lstrip().startswith("```"):
                j += 1
            code = "<br/>".join(escape(x) or "&nbsp;" for x in zeilen[i + 1:j])
            out.append(Paragraph(f'<font name="Courier" size="8.5">{code}</font>', S["zitat"]))
            i = j + 1
            continue
        m = re.match(r"(#{1,4})\s+(.*)", z)
        if m:
            ebene, text = len(m.group(1)), m.group(2).strip()
            if ebene == 1 and erste_h1:  # der Titel steht schon auf dem Deckblatt
                erste_h1 = False
            elif ebene == 1:
                out += [PageBreak(), Paragraph(inline(text), S["h1"])]
            else:
                out.append(Paragraph(inline(text), S["h2" if ebene == 2 else "h3"]))
            i += 1
            continue
        if z.lstrip().startswith("|"):
            j = i
            while j < len(zeilen) and zeilen[j].lstrip().startswith("|"):
                j += 1
            out += tabelle(zeilen[i:j], breite)
            i = j
            continue
        m = re.match(r"(\s*)([-*]|\d+[.)])\s+(.*)", z)
        if m:
            tiefe = len(m.group(1).expandtabs(2)) // 2
            zeichen = "•" if m.group(2) in "-*" else m.group(2)
            stil = ParagraphStyle("p", parent=S["text"], leftIndent=(5 + 5 * tiefe) * mm, bulletIndent=5 * tiefe * mm,
                                  spaceAfter=1.2 * mm)
            out.append(Paragraph(inline(m.group(3)), stil, bulletText=zeichen))
            i += 1
            continue
        absatz, art = [], "zitat" if z.startswith(">") else "text"
        while i < len(zeilen) and zeilen[i].strip() and not re.match(r"(#{1,4}\s|\s*\||\s*([-*]|\d+[.)])\s|```)",
                                                                       zeilen[i]):
            absatz.append(zeilen[i].lstrip("> ").strip())
            i += 1
        if not absatz:  # Zeile, die keiner Regel folgt, als Text
            absatz, i = [z.strip()], i + 1
        out.append(Paragraph(inline(" ".join(absatz)), S[art]))
    return out


class Dokument(BaseDocTemplate):
    def __init__(self, pfad, titel, **kw):
        super().__init__(pfad, pagesize=A4, title=titel, author="IRIS", **kw)
        rahmen = Frame(RAND["links"], RAND["unten"], B - RAND["links"] - RAND["rechts"], H - RAND["oben"] - RAND["unten"],
                       id="f", leftPadding=0, rightPadding=0, topPadding=0, bottomPadding=0)
        self.addPageTemplates([PageTemplate("deckblatt", [rahmen]), PageTemplate("inhalt", [rahmen])])
        self.nr = 0

    def afterFlowable(self, f):
        if isinstance(f, Paragraph) and f.style.name in ("h2", "h3"):
            text, ebene = f.getPlainText(), 0 if f.style.name == "h2" else 1
            key = f"k{self.nr}"
            self.nr += 1
            self.canv.bookmarkPage(key)
            self.canv.addOutlineEntry(text, key, ebene, closed=True)
            self.notify("TOCEntry", (ebene, text, self.page, key))

    def handle_documentBegin(self):
        self.nr = 0
        super().handle_documentBegin()


def seitenrahmen(titel, entwurf):
    def zeichnen(c, doc):
        c.saveState()
        if entwurf:
            c.setFillColor(TINTE, alpha=0.05)
            c.setFont(SANS_B, 88)
            c.translate(B / 2, H / 2)
            c.rotate(45)
            c.drawCentredString(0, -30, "ENTWURF")
            c.rotate(-45)
            c.translate(-B / 2, -H / 2)
        c.setFillColor(HELL)
        c.setFont(SANS_B, 7.5)
        c.drawString(RAND["links"], H - 14 * mm, "I  R  I  S")
        c.setFont(SANS, 8)
        c.drawRightString(B - RAND["rechts"], H - 14 * mm, titel)
        c.drawString(RAND["links"], 12 * mm, f"Seite {doc.page} von {doc.gesamt}")
        c.setFont(SANS, 7.5)
        c.drawRightString(B - RAND["rechts"], 12 * mm, "CONFIDENTIAL")
        c.restoreState()
    return zeichnen


def deckblatt(titel, untertitel, meta1, meta2):
    def zeichnen(c, doc):
        c.saveState()
        c.setFillColor(PAPIER)
        c.rect(0, 0, B, H, stroke=0, fill=1)
        x = RAND["links"]
        c.setFillColor(AKZENT)
        c.setFont(SANS_B, 10)
        c.drawString(x, H - RAND["oben"], "I  R  I  S")
        t = Paragraph(escape(titel), ParagraphStyle("d", fontName=SERIF, fontSize=40, leading=45, textColor=TINTE))
        _, th = t.wrap(150 * mm, H)
        t.drawOn(c, x, H - RAND["oben"] - 72 * mm - th)
        u = Paragraph(escape(untertitel), ParagraphStyle("u", fontName=SANS, fontSize=14, leading=19.6, textColor=GRAU))
        _, uh = u.wrap(150 * mm, H)
        u.drawOn(c, x, H - RAND["oben"] - 72 * mm - th - 8 * mm - uh)
        c.setStrokeColor(HexColor("#CFCAC0"))
        c.setLineWidth(0.6)
        c.line(x, 48 * mm, B - RAND["rechts"], 48 * mm)
        c.setFillColor(TINTE)
        c.setFont(SANS_B, 9.5)
        c.drawString(x, 40 * mm, meta1)
        c.setFillColor(GRAU)
        c.setFont(SANS, 9.5)
        c.drawString(x, 35 * mm, meta2)
        c.restoreState()
    return zeichnen


def bauen(md, aus, titel, untertitel, meta1, meta2, entwurf=True):
    breite = B - RAND["links"] - RAND["rechts"]
    md, leer = leere_abschnitte_weg(KOPF.sub("", md))
    if leer:
        print("Leere Abschnitte weggelassen: " + ", ".join(leer), file=sys.stderr)
    zeichen = fehlende_zeichen(md + titel + untertitel + meta1 + meta2)
    if zeichen:
        print("Zeichen fehlen in der Schrift, bitte nennen: " + " ".join(zeichen), file=sys.stderr)
    gesamt = 0
    for _ in range(3):  # neu bauen, bis "von Y" zur tatsächlichen Seitenzahl passt
        doc = Dokument(aus, titel)
        doc.gesamt = gesamt
        doc.pageTemplates[0].onPage = deckblatt(titel, untertitel, meta1, meta2)
        doc.pageTemplates[1].onPage = seitenrahmen(titel, entwurf)
        inhalt = TableOfContents(levelStyles=TOC_STILE, dotsMinLevel=0)
        story = [NextPageTemplate("inhalt"), PageBreak(), Paragraph("Inhalt", S["inhalt"]), inhalt, PageBreak()]
        doc.multiBuild(story + bloecke(md, titel, breite))
        if doc.page == gesamt:
            return gesamt
        gesamt = doc.page
    return gesamt


if __name__ == "__main__":
    argumente = [a for a in sys.argv[1:] if a != "--ohne-entwurf"]
    ein, aus, titel, untertitel, meta1, meta2 = argumente[:6]
    seiten = bauen(open(ein, encoding="utf-8").read(), aus, titel, untertitel, meta1, meta2,
                   entwurf="--ohne-entwurf" not in sys.argv)
    print(f"{aus}: {seiten} Seiten")
```
