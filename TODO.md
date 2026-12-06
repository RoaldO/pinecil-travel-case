# TODO

## Logo
- [x] Owner validates rib centrelines L1..L6 (`make render`) — approved 2026-10-04
- [x] Test-print `build/logo-plate.stl` (PLA, 2026-10-09): `RIB_WIDTH` 0.8 prints clean and sturdy — keep it

## Case
- [x] Work through the review minors (REVIEW-FOLLOWUPS.md, now deleted)
- [x] Design the Pinecil V2 travel case — spec: docs/superpowers/specs/2026-10-04-travel-case-design.md, plain-language: docs/model.md
- [x] Model shell A/B + insert A/B, sections, viewer
- [x] Chamfers: inserts on their print face, thin lead-in on insert A, shell B mouth
- [x] Owner review in the viewer — done (Roald, 2026-12-06)
- [x] Confirm velcro width/thickness with the real strip — done (Roald, 2026-12-06)
- [x] Tip base (white rings) shape + stepped channel in insert A
- [x] Tip shape past the collar: 5.5 sleeve envelope, straight bore in insert B
- [x] Iron handle shape (tombstone pieces) + bore
- [x] Iron screw head on the flat face (groove through insert A)
- [x] Iron buttons (extra IRON_CONTROL_CLEARANCE)
- [x] Iron display (flush; keep-out room only)
- [x] Iron mounting screw (groove through insert B)
- [x] Iron foot (half square under the round side; grooves insert B)
- [x] Tip collar profile (seat, ring, taper, neck)
- [x] Key rework: the owner's idea landed as the alignment groove + funnel
      (the mounting screw's groove merges with the short-leg pocket at B's
      face, which is fine)
- [x] Key alignment groove in insert A's face (along the short leg)
- [x] Funnel at the mouth of the short-leg pocket in insert B: the key turns
      freely, so even without magnets the leg must be lined up by hand to
      close; the funnel guides it in (docs/model.md "Magneetjes")
- [x] Magnets so the case clicks shut: two bottom corners + top centre, holes
      in both insert faces; the case widens to fit (docs/model.md "Magneetjes")
- [x] Magnet size confirmed: ø3 × 2
- [x] Test-print coupons (`make coupons`)
- [x] Print the coupons; correct clearances in params.py — plan: docs/testprint.md — done (Roald, 2026-12-06)
- [x] Test print (shell B end cap + logo first?) — done (Roald, 2026-12-06)
