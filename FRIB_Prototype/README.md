# FINALIZED_FRIB_TEAM2

updated version - [FINALIZED_FRIB_Team2.zip](https://github.com/user-attachments/files/36221220/FINALIZED_FRIB_Team2.zip)

[Download FINALIZED_FRIB_TEAM2.zip](FINALIZED_FRIB_TEAM2.zip). Extract it and open **START_FRIB.command** on macOS or **Start FRIB on Windows.cmd** on Windows.

Desktop release snapshot — December 9, 2026, saved before the current phone/Bluetooth work.

Extract the entire ZIP. On macOS, open **START_FRIB.command**. On Windows, use
**Start FRIB on Windows.cmd**. Keep the FRIB_Decision_Support folder together.
First setup requires connectivity only if dependencies or local AI models are
missing. Normal use runs local AI and reuses installed models.

Includes the latest desktop loading bars, faster draft generation, expandable
subject-specific knowledge graphs, connected datasets/procedures/drafts/reviewed
knowledge, corrected graph review labels, and large CSV/TSV/ZIP import support.
Large CSV/TSV and ZIP uploads use the dedicated large-file importer, up to 1 GiB
per upload; expanded ZIPs have a separate 4 GiB budget and safeguards. Large
captures are split into bounded analysis parts while retaining the original.
Analysis and human review apply to the selected part, not the complete capture.

The large-import regression run passed 322 tests. Real 22 MB CSV imports were
tested directly and in ZIPs; the 1 GiB boundary was checked with a sparse file.
A complete valid 1 GiB capture was not stress-tested. The source snapshot
contains these changes even if an already-running older laptop process has not
been restarted. No blanket vulnerability-free or facility-ready claim is made.

The original Ayman delivery's 45 datasets, 45 analyses, and 200 reference
documents are included unchanged from the GitHub delivery ZIP. New personal
workspace uploads, questions, drafts, reviews, audit data, machine preferences,
credentials, environments, caches and AI weight files are excluded.

Phone and Bluetooth controller work is excluded. The separate phone project and
all local desktop workspaces remain saved on the Mac. Historical documentation
retains its own dates and may describe earlier test results or distributions.

Archive: 708 files, 15,898,036 bytes. CRC, internal SHA-256 checksums, Python syntax and executable Mac launchers verified.

SHA-256: `12bd830671c41c1674cb3d908a3f013818aefa87eb62991e8b9f7ab0a9caed5a`.

This is the current desktop download in FRIB_Prototype on hithesh-version. Prior packages remain available in Git history.
