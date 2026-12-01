### Profil

Wirtschaftsinformatiker mit Erfahrung in Softwareentwicklung, Systemintegration und Datenpipelines. Schwerpunkt: **KI-gestützte Softwareentwicklung**, **lokale Sprachmodelle** und **DevOps**. Die Anwendungen laufen auf eigener Hardware, sensible Daten bleiben im eigenen System.

### Projekte

- **[MarkOne](https://github.com/roundhere/MarkOne):** Next.js-Anwendung, die mit einem lokalen LLM Arbeitsbereiche erzeugt. CI/CD mit GitHub Actions, GHCR und K3s.
- **[Hermes Agent (self-hosted)](https://github.com/roundhere/hermes-agent-selfhosted):** KI-Agent mit lokalem LLM, erreichbar über Telegram. Werkzeuge: Web-Suche, Terminal, Code-Ausführung, Browser-Automatisierung, Cronjobs. Absicherung: `cap_drop: ALL`, Zugriff nur für freigegebene User, manuelle Freigabe kritischer Befehle.
- **[n8n-Automatisierung](https://github.com/roundhere/n8n-local-ai-workflows):** Wiederkehrende API-Abfragen mit Abgleich gegen eine Tabelle, nur neue Einträge werden per Telegram gemeldet. Dazu ein Vergleich, welche Arbeit ein lokales LLM in einer Pipeline übernehmen sollte und welche nicht.
- **Lokales RAG-System** *(in Arbeit)*: Frage-Antwort-System für eigene Dokumente (Markdown, Text, PDF). Ziel: Jede Antwort nennt ihre Quelle, ohne passende Quelle wird keine Antwort erzeugt. Python, Ollama (nomic-embed-text, Gemma 4), Qdrant. Eine eigene Evaluation misst Suche und Antwort getrennt.

### Entwicklungsworkflow mit KI

1. **Planen:** Claude Code zerlegt ein Feature in klar abgegrenzte Aufgaben.
2. **Umsetzen:** Lokale Modelle setzen die Aufgaben um, [Aider](https://aider.chat) mit Devstral für Code, Hermes Agent für Aufgaben mit Werkzeugen und Freigaben.
3. **Prüfen:** Claude Code prüft das Ergebnis. Offene Punkte werden zu neuen Aufgaben.

Regeln und Aufgaben sind im Repository unter [`.ai/`](https://github.com/roundhere/MarkOne/tree/main/.ai) dokumentiert.

**Erkenntnisse:**
- Das Standard-Kontextfenster von Ollama reicht für Agenten nicht aus: System-Prompt, Tool-Definitionen und Verlauf verdrängen die Aufgabe. Erst eigene Modelfiles mit 64K Kontext machen Tool-Calling zuverlässig.
- Strukturierte Ausgabe statt freier Generierung: Vorlagen mit Slots und JSON-Schema statt freier Positionierung beseitigten Layout-Überlappungen vollständig.
- Lokale Modelle halluzinieren Inhalte von Dateien, die nicht im Kontext sind. Pro Task werden deshalb nur die relevanten Dateien geladen, maximal 3–4.
- Pipelines in prüfbare Stufen mit JSON-Zwischenergebnissen trennen, damit erkennbar ist, ob ein Fehler bei der Extraktion oder bei der Interpretation entsteht.
- Fakten liefert der Code oder eine Datenquelle, nicht das Modell.

### Lokale KI und Datenschutz

Personaldaten und interne Dokumente dürfen oft nicht an einen Cloud-Anbieter übermittelt werden. Lokale Modelle halten die Verarbeitung auf eigener Infrastruktur und bilden damit eine gute Grundlage für datenschutzkonforme KI. Cloud-Modelle wie Claude werden in den Projekten nur für den Code eingesetzt, die verarbeiteten Daten erreichen sie nicht.

### Infrastruktur

```mermaid
flowchart LR
    GH[GitHub Actions] -->|Tailscale VPN| K3S
    subgraph PC ["Eigener PC · Windows + WSL2"]
        O[("Ollama<br/>lokale LLMs auf GPU")]
        subgraph WSL ["WSL2 · Docker"]
            K3S[K3s<br/>MarkOne]
            H[Hermes Agent]
            R[RAG-System<br/>Python + Qdrant]
            N[n8n]
        end
        K3S --> O
        H --> O
        R --> O
        N --> O
    end
    T[Telegram] <-->|nur freigegebene User| H
    N --> T
```

- Docker unter WSL2, Ollama mit GPU-Beschleunigung
- CI/CD: GitHub Actions → GHCR → K3s
- Zugriff über Tailscale VPN statt offener Ports
- Gehärtete Container (`cap_drop: ALL`, Ressourcen-Limits)
- Secrets werden nie im Repository gespeichert

### Stack

| Bereich | Technologien |
|---|---|
| KI & LLM | Claude Code · Aider · Hermes Agent · Ollama · RAG · Embeddings · Qdrant · Tool-Calling |
| DevOps & Security | Docker · K3s · GitHub Actions · WSL2 · Linux · Tailscale · Container-Härtung |
| Entwicklung | TypeScript · Next.js · Angular · Node.js · Python · C# / .NET |
| Daten & Integration | PostgreSQL · PostGIS · REST APIs · n8n · Active Directory · Microsoft 365 |

<details>
<summary><b>Berufserfahrung im Überblick</b></summary>
<br>

- **Systemintegration & Identity:** Active Directory als Identity Provider, Rollen- und Berechtigungskonzepte, tägliche Synchronisation von Benutzerdaten zwischen mehreren Systemen (Python, PostgreSQL), Microsoft 365 und Exchange
- **Data Engineering & GIS:** automatisierte Geodaten-Pipeline für eine Studie des Umweltbundesamtes (PostgreSQL/PostGIS, PL/pgSQL), PostGIS-Rasterdatenbank mit 32 Mio. Datenpunkten inklusive Performance-Optimierung
- **Webentwicklung:** Webanwendungen für Umweltinformationssysteme mit Angular, TypeScript, Node.js und .NET Core
- **Bachelorarbeit:** „Spezifikation und Entwicklung einer Schnittstelle zur Erfassung, Auswertung und Visualisierung im Citizen Science am Beispiel von Wildbienendaten“, REST-API mit PostgREST, JWT und Schema-Isolation
- **Infrastruktur:** Docker, Linux, Betreuung von Server-, Netzwerk- und Microsoft-Komponenten

</details>

<sub>Weitere Interessen: Sounddesign mit Hardware-Synthesizern. In Entwicklung: ein Raspberry-Pi-Synthesizer mit Arcade-Steuerung.</sub>
