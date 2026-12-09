# Instinct report — 2026-12-10 01:39 EET
Owner-provided screenshot of Instinct messages; summarized, not independently verified.
- Arabic 720p burned-in captions visually correct per Instinct's frame inspection: bottom text, RTL, connected glyphs, no empty boxes. Timing independently measured, worst offset 50ms vs 150ms tolerance.
- Prior FAIL was from OCR verifier, not demonstrated rendering defect: Tesseract had eng and osd only; Arabic cues were reported absent.
- Checker now queries installed OCR languages; unsupported cue language returns NOT TESTED with reason and install_ocr_language remediation code. Timing measured separately. Mandatory delivery gate still blocks.
- English path briefly regressed because EDL used en and Tesseract uses eng; mapping corrected. Caption tests 5/5 and freeze tests 8/8 reported after rerun.
- Official scope: Arabic 720p rendering and timing verified by Instinct, Arabic text verification NOT TESTED pending ara. No claim Arabic transcription or alignment is solved.
- Reviewer: verify trusted ara model and known Arabic/mixed-language positive/negative controls, preserve unsupported-language fail-closed behavior. Record dependency/version/hash for recovery. Document why this fixture uses 150ms versus prior 100ms; do not retroactively relax tolerances. All prior open issues remain unless new evidence closes them. Stage 0 remains OPEN.