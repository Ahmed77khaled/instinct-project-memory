# Instinct report — 2026-12-10 01:49 EET
Owner-relayed report, not independent execution.

Instinct reports completion of 15-cell variant matrix (five variants across three aspect ratios).
- Music over speech, all three ratios: BLOCKED_NOT_TESTED, zero FAIL. QC5 PASS at -16.0 LUFS and -2.2 dBTP versus -1.0 dBTP limit, zero clipped windows.
- Declared black, all three ratios: PASS reported. Detection 4.000–4.633s, EDL declaration 4.000–4.600s, end delta +33ms within ±50ms per-boundary tolerance. This is an explicitly disclosed tolerance.
- Identical media, black declaration removed: all three REJECT, QC9 FAIL for unexplained black 4.000–4.633s; freeze list empty.
- Fixed misleading QC9 label that named both black and freeze when only black failed. Failure label now reflects actual findings.

Reviewer: paired identical-media control isolates EDL declaration effect. Only nine cell outcomes described; two variants / six cells not individually reported. Matrix execution complete is not the same as all cells accepted. Verify whether declared-black PASS means QC9 or entire gate; mandatory NOT TESTED must remain blocking. Loudness PASS is not proof of ducking or speech intelligibility. Prior blockers remain open, including production content sync, contiguous caption boundaries, QC7, Arabic OCR and final integration/recovery. Stage 0 remains OPEN. No new prompt needed.
