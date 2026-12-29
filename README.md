Acá va completo, listo para pegar. Inglés primero para vidriera laboral, sin sobreafirmar y con el legado rotulado.

```markdown
# DENCO: Breath Pre-screening Research Prototype

DENCO is a research prototype for breath based pre-screening. It explores whether exhaled breath signals, recorded under a controlled sampling protocol, can support longitudinal follow-up and clinician review.

**Status:** research and development. DENCO is not a diagnostic device. Clinical sensitivity, specificity and diagnostic performance have not yet been established. Results must be interpreted by qualified health professionals.

## Current milestone

The current milestone is measurement repeatability: same person, repeated samples, blanks before, between and after sampling, different days, different sample order and comparison across devices. Clinical claims come after repeatability, not before.

## Current hardware

- **ESP32:** acquisition and device control.
- **SDP810:** flow sensing, used to mark exhalation start and end and to estimate sampled volume.
- **BME690:** gas sensing for breath signal exploration.

Sampling uses interchangeable mouthpieces with a disposable medical grade paper cover. The filter is changed for each intake and mouthpieces are autoclaved between uses, following the written sampling protocol. Samples are only accepted when the protocol is followed.

## Software

- Local acquisition and session logging.
- Longitudinal records for repeated measurements over time.
- Technical reports in PDF.
- Interoperability work based on HL7 FHIR R4, with synthetic examples only in public material.
- Local assistant component, DIA, for bounded clinical communication tasks, deterministic routing and auditable responses.

Public examples must not contain real patient data. Location related features require explicit privacy governance and are not shown with real records in this repository.

## Evidence and audits

Related public work:

- MedGemma Spanish edge audit: https://github.com/leosenges/medgemma-spanish-edge-audit
- Hugging Face dataset: https://huggingface.co/datasets/Dencosistemas/medgemma-spanish-cot-leak-audit
- Upstream issue: https://github.com/Google-Health/medgemma/issues/89

In that audit, an unguarded MedGemma configuration leaked English reasoning text in 20 of 40 runs across two template conditions. The DIA control arm showed 0 leaks in 20 observed runs. That is an observed result in that protocol, not a general guarantee.

## Repository contents

This repository contains historical prototype code and documentation, including:

- `interfaz_denco.py`: prototype interface.
- `database_manager.py`: local records management.
- `modelo_ia.py`: exploratory model client.
- `buscador_dialog.py`: search and longitudinal follow-up interface.
- `analisis_evolucion.py`: trend analysis.
- `pdf_generator.py`: technical report generation.
- `visualizador.py`: charts and correlations.
- `index.html`, `App.tsx`: web documentation and interface experiments.
- Technical and preparation documents in Spanish.

## Legacy stage

Earlier versions used Arduino with BME280 and CCS811 sensors and exploratory KMeans clustering. That stage is preserved as project history. It should not be read as current hardware, current sampling protocol or clinical validation.

Earlier text referred to Warburg effect hypotheses. That remains a research hypothesis, not an established detection claim.

## Running the historical prototype

The historical code is not a turnkey medical device. Local configuration is required.

1. Clone the repository.
2. Copy `config.py.example` to `config.py` and review every value before use.
3. Install dependencies with `pip install -r requirements.txt`.
4. Review the entry point you intend to run. Do not connect real patient data to prototype code.

## Roadmap

- Complete sensor integration with ESP32, SDP810 and BME690.
- Run repeatability experiments across devices, blanks, days and sample order.
- Publish a clean synthetic FHIR R4 example in a separate repository.
- Validate sampling, reporting and review workflow with clinicians.
- Only after repeatability and clinical study design, evaluate diagnostic performance.

## Author

Hugo Leonardo La Cruz Senges
AI Evaluation and Reliability Engineer
Paysandú, Uruguay. Open to remote roles and consulting.

Email: dencosistemas@gmail.com
LinkedIn: https://www.linkedin.com/in/hugo-leonardo-la-cruz-senges-224114322
```
