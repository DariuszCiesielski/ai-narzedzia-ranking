# Jak oceniamy — metodologia rankingu

## Filozofia oceniania

Nie testujemy narzędzi w laboratorium. Oceniamy je z perspektywy **małej i średniej firmy** (1-50 osób), która chce wdrożyć AI w codzienną pracę. Liczy się:
- Czy narzędzie rozwiązuje realny problem?
- Czy jest warte swojej ceny?
- Czy działa na polskim rynku?

## Skala ocen

| Ocena | Znaczenie | Rekomendacja |
|:-----:|-----------|-------------|
| 9-10 | Wybitne — najlepsze w kategorii | Polecamy bez zastrzeżeń |
| 7-8 | Bardzo dobre — solidny wybór | Polecamy z drobnymi uwagami |
| 5-6 | Przeciętne — działa, ale... | Sprawdź alternatywy |
| 3-4 | Słabe — istnieją lepsze opcje | Nie polecamy |
| 1-2 | Nie warte uwagi | Omijaj |

## 5 kryteriów oceny

### 1. Funkcjonalność (waga: 30%)

Co mierzymy:
- Kompletność kluczowych funkcji
- Jakość outputu (tekst, grafika, dane — zależy od kategorii)
- Unikalne funkcje wyróżniające na tle konkurencji
- Stabilność i niezawodność

Pytanie testowe: *"Czy to narzędzie robi to, co obiecuje, na poziomie biznesowym?"*

### 2. Łatwość użycia (waga: 20%)

Co mierzymy:
- Czas od rejestracji do pierwszego efektu (time-to-value)
- Intuicyjność interfejsu
- Jakość dokumentacji i onboardingu
- Krzywa uczenia się

Pytanie testowe: *"Czy właściciel małej firmy bez wiedzy technicznej poradzi sobie w ciągu godziny?"*

### 3. Cena / wartość (waga: 20%)

Co mierzymy:
- Stosunek ceny do dostarczanej wartości
- Przejrzystość cennika (bez ukrytych kosztów)
- Dostępność darmowego planu (i czy jest użyteczny)
- Skalowalność cenowa (czy cena rośnie proporcjonalnie do użycia)

Pytanie testowe: *"Czy ROI jest pozytywny dla firmy z budżetem 500-2000 zł/mies. na narzędzia?"*

### 4. Polski rynek (waga: 15%)

Co mierzymy:
- Wsparcie języka polskiego w interfejsie
- Jakość outputu po polsku (dla narzędzi generujących tekst)
- Polskie znaki diakrytyczne (ą, ć, ę, ł, ń, ó, ś, ź, ż)
- Płatność w PLN / faktura dla polskiej firmy
- Polski support / community

Pytanie testowe: *"Czy polska firma może używać tego narzędzia bez barier językowych?"*

### 5. Integracje (waga: 15%)

Co mierzymy:
- Dostępność API
- Webhooks i możliwość automatyzacji
- Gotowe integracje (Zapier, Make.com, n8n)
- Kompatybilność z popularnymi narzędziami w ekosystemie

Pytanie testowe: *"Czy mogę podłączyć to narzędzie do mojego workflow bez kodowania?"*

## Obliczanie oceny końcowej

```
Ocena = (Funkcjonalność × 0.30) + (Łatwość × 0.20) + (Cena × 0.20)
        + (PL rynek × 0.15) + (Integracje × 0.15)
```

Przykład: ChatGPT
- Funkcjonalność: 9 × 0.30 = 2.70
- Łatwość: 9 × 0.20 = 1.80
- Cena: 8 × 0.20 = 1.60
- PL rynek: 10 × 0.15 = 1.50
- Integracje: 9 × 0.15 = 1.35
- **Ocena końcowa: 8.95 → 9.0**

## Czego NIE oceniamy

- Technicznych benchmarków (to nie badanie naukowe)
- Wydajności na specjalistycznych zadaniach (ML, data science)
- Zgodności z regulacjami (GDPR — to temat na osobny audyt)
- Przydatności dla enterprise (focus: SMB)

## Aktualizacje

- Ranking aktualizujemy **co kwartał**
- Nowe narzędzia dodajemy na bieżąco
- Oceny mogą się zmieniać — narzędzia ewoluują
- Data ostatniej aktualizacji widoczna przy każdej pozycji

## Transparentność

- Żadne narzędzie nie zapłaciło za wyższą ocenę
- Część linków może w przyszłości zawierać kody afiliacyjne (będą oznaczone)
- Oceny są subiektywne — zachęcamy do własnych testów
