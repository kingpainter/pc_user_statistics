# Planned Features

Roadmap for the PC User Statistics integration. Last updated: December 1, 2026 (current version: v2.17.0).

---

## ✅ Completed

| Feature | Version | Status |
|---------|---------|--------|
| UI-based user configuration | v2.3.0 | ✅ Konfiguration-tab i panel |
| Notification system | v2.3.0 | ✅ 4 premade + egne regler |
| Historical data graphs | v2.3.0 | ✅ 30-dages SVG søjlediagram |
| Custom sidebar panel | v2.3.0 | ✅ Vanilla JS, 6 tabs |
| Leaderboard | v2.3.0 | ✅ Månedlig ranking med medaljer |
| Dark/light theme | v2.3.0 | ✅ Følger HA automatisk |
| Live watt-gauge | v2.3.0 | ✅ Halvcirkel-gauge i header |
| Tab reordering | v2.3.0 | ✅ Drag-and-drop i Konfiguration |
| Period tracker (monthly/daily totals) | v2.16.0 | ✅ `period_tracker.py` |
| Hub device linked via `via_device_id` | v2.18.0 | ✅ Erstatter deprecated `via_device` |

---

## 🔜 Undecided

These are ideas without a committed version. Decide before scheduling.

### Data Export (CSV)
Download historik som CSV pr. datointerval, pr. bruger eller samlet, fra Historik-tab.

### Forbedret Historik
Valgfrit datointerval, uge/måned/år-visning, heatmap (ugedag × time), trend-linje.

### Lovelace Dashboard Auto-Generation
Generér YAML med alle sensorer, copy-to-clipboard i Admin-tab. Understøtter ApexCharts-card og standard HA-cards.

---

## 🚀 Mid-term

### Multi-PC Support
Separate config entries pr. PC, samlet husstand-statistik, PC-sammenligning i panel.

### Ugentlig/månedlig rapport-notifikation
Mandag morgen: ugeoversigt. 1. i måneden: månedsoversigt. Valgfrit pr. bruger.

---

## 🌟 Long-term

### Gold Quality Scale Compliance
**Mangler**:
- Integrationstests (`tests/test_integration.py`)
- Test coverage ≥ 95% (CI kræver i dag kun 50%)
- Ruff + mypy i CI
- Gennemgang af HA-team

Se `quality_scale.yaml` for status pr. regel.

### HACS-submission
**Status**: `hacs.json` tilføjet (v2.18.0). Kræver stadig: brand assets i HACS-format, offentligt repo (✅), mindst Bronze quality scale.

### Machine Learning Insights
Lokal ML til at opdage mønstre og anomalier i spillemønstre. Privacy-first, lokal behandling, opt-in. Status: koncept.

---

## 🔧 Løbende tekniske forbedringer
- Øg test coverage til 95%+
- Ruff + mypy linting
- Ryd op i forældede dokumenter (`FIXES_SUMMARY.md`)

---

## ❌ Ikke planlagt

| Feature | Årsag |
|---------|-------|
| Remote PC Control | Out of scope — brug Wake-on-LAN i stedet |
| Game Launcher Integration | For platform-specifik og skrøbelig |
| Automatic PC Shutdown | Sikkerhedsrisiko |
| Cloud Backup | Ikke relevant for dette use case |

---

**Document Version**: 2.18.0 · **Last Updated**: December 1, 2026
