# Checklist: fs-donations

Open items to complete this repo. Tick the existing line when done.

- [ ] DN-7 Form "What I give" (projects, amount, power and wake settings, per-project switch, default off)
- [ ] DN-7 Form "What we ask for": the job list is done as `forms/work-jobs.toml` over the released module 0.1.0 (words create, update, delete of the sets); platforms wanted come with a module field
- [ ] The module sheets job and attempt are released (0.1.0); wait for the sheet `WorkOffer` (module card DN-2b) before "What I give"
- [ ] When the module ships its forms and natives (DN-2b, DN-2e) the frontend moves to them in the same wave; the job words bound today are the generic ones (create, update, delete), all human only as the sheet says
- [ ] Attempts (`WorkAttempt`) have no write word and are owner only: no page for them until the reveal rule of the module exists
- [ ] CI: `check.yml` is copied by hand from fs-contacts (blueprint off); `windows.yml` is NOT copied: the one of fs-contacts runs the retired blueprint check. The tool check has no step that parses `program.toml` (fs-format-fsp `parse_program`) and the forms file: card to the tool owner; until then nothing parses them in CI
- [ ] Packaging and release: no scaffold.toml, no workflows, no .desktop/metainfo yet (the generator is retired); the route is to be named (ask the owner of the program format); icon name `emblem-favorite` is a freedesktop name, an own icon does not exist
- [ ] Texts: all languages inside the text objects when the host reads them (today `texts/en.mf2`, `de.mf2`)
