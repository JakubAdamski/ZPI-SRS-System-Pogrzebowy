# ZPI-SRS-System-Pogrzebowy

## Generowanie PDF

Aby wygenerować PDF z plików Markdown, użyj Pandoc:

```bash
pandoc -f markdown -t pdf --pdf-engine=xelatex -o build/dokumentacja.pdf docs/ORDER.txt
```

### Wymagania

- [Pandoc](https://pandoc.org/installing.html)
- LaTeX (MiKTeX na Windows lub TeXLive na Linux/Mac)

### Instalacja Pandoc

**Windows:**
- Pobierz instalator z https://pandoc.org/installing.html
- Lub użyj Chocolatey: `choco install pandoc`

**MiKTeX:**
- Pobierz z https://miktex.org/download
