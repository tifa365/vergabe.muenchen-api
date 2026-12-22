# Vergabeplattform München: Such-API

Inoffizielle OpenAPI-Spec (`openapi.yaml`) der öffentlichen Suche auf <https://vergabe.muenchen.de/NetServer/>.
Live gemessen und mit Schemathesis geprüft (nur gültige Eingaben) am 22.12.2026.

    curl 'https://vergabe.muenchen.de/NetServer/PublicationSearchControllerServlet?function=Search&Searchkey=Kauf&Category=InvitationToTender&Max=100'

- Antworten sind HTML, kein JSON. Extraktionsregeln: `x-html-extraction` in der Spec.
- Jeder Treffer steht doppelt im HTML; nur `tr.publicationDetail` auswerten.
- Sonderzeichen wie `% ' < > ; [ ]` und zu lange Suchbegriffe ergeben 503.
- `Authority` sucht Teilstrings. `StartDate` ist Unix-Zeit in Millisekunden.
- Beim Detailabruf `Category` immer mitgeben. Nicht gefunden = Status 200, nicht 404.
- Ungeprüft: Sortierung im Detail, Vorinformationen und Qualifizierungssysteme (keine Einträge am Messtag).
