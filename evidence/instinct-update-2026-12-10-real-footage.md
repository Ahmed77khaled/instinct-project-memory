# Real footage IEE follow-up — 2026-12-10
Owner-relayed report; exact timestamp unspecified. No independent test execution. Public camera footage from Wikimedia Commons supplied earlier; Instinct reports original preserved, work on a copy and author/license recorded.

- Two-segment render: 12s output, 19.24s rendering time, audio and video both 12s.
- QC9 freeze PASS, no undeclared freezes; caption safe area PASS, both measured cues inside safe area.
- Actual face detector confidence up to 0.829 on real faces.
- Deliberate caption/face overlap NOT TESTED: three attempted renders prevented measurement for other reasons. Prior synthetic false positive not closed.
- Actual A/V sync NOT TESTED: flash/audio method found no matched events on motion-only footage. Manual rough estimate 200–380ms, beyond 100ms tolerance but not validated ground truth; neither proof of sync nor proof of desync.
- Fixed zero-measurement caption path: expected captions with no measurement now NOT TESTED instead of false PASS. Regression and valid_no_captions distinction still to verify.

Reviewer recommendation pending owner relay: add a supplementary scoped QC4 motion/contact–audio event mode while preserving flash mode and existing acceptance limits. Use causally grounded visible contact and audio onset (not arbitrary motion bursts), source and EDL alignment, event coverage and one-to-one matching, independent pairing search range, signed offsets, source vs output offsets and uncertainty. Preserve 100ms threshold, report actual source sync separately, do not accept invalid or ambiguous matches. Known-offset positive and negative controls, unrelated events, missing pairs, multiple segments and flash regression before acceptance. Keep original flash fixture as control, no architecture rebuild. Real-footage PASS does not close other freeze cases or broader Layer 1 acceptance. Stage 0 remains OPEN. No new permissions, personal-device access or Stage 1.
