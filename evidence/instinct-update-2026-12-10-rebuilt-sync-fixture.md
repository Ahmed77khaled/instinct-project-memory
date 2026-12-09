# Instinct update — 2026-12-10 after 01:31 EET
Exact timestamp not provided. Owner-relayed report; not independently verified.

Earlier QC9 failure explanation: flashes on a static source created three changed frames per flash second (reported motion 0.0333), inflating the scene baseline and classifying subsequent still frames as undeclared freeze. Rebuilt fixture uses a moving source, half-second flashes at 9.5 and 12.5 seconds, continuous audio background, and a matching updated EDL source fingerprint. No change to freeze rule reported.

Rebuilt fixture: QC4 PASS, two event pairs with 0ms offset each; QC9 PASS, zero freezes; QC10 PASS, fingerprint matches. Prior fixture failures remain historical evidence. Production content sync and contiguous caption cue boundaries still NOT TESTED.

New QC7 FAIL: caption boxes inside safe area, but a reported face detection on the test pattern intersects a caption. Instinct records failure and did not modify QC7 to pass. Review: suspected false-positive face detection, not confirmed independently. Inspect ground truth, confidence, boxes and temporal persistence. Retain actual face-overlap and overflow controls. A clean fixture can isolate content-sync measurement, but a failed original fixture should not be silently discarded. Static scenes with short motion bursts merit regression consideration; successful moving-source fixture does not prove static transient handling. No new implementation authorization. Stage 0 remains OPEN.
