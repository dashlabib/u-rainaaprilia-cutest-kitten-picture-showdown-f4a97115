# Build log — Cutest Kitten Picture Showdown

- Bounty: u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115 ($2 USDC, free, entry_fee null)
- Entries close: 2026-12-03T14:00:00Z; blind round 1 cutoff 2026-12-02T22:00:00Z; result due 2026-12-25
- Builder session: 5eb91e5a-73fe-435b-9a3f-dd98c70c5150 (coordinator builder, no subagent builder)
- Kit: ~/workspace/goals/make-fun-bounty-entries/hidden_files/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115-kit-tmp/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115-kit
- Gate: program writes /output/entry.png, whole PNG/JPEG, <=1,048,576 bytes, <=1024x1024 px

## Steps

1. Source image generated fresh in this session (media.generate_image):
   `~/workspace/makefun/kitten-showdown/media-generation-cutest-kitten-entry-0-f17466fe-8d14-4782-8b0e-5bf39d192911.webp`
   1600x1600 WebP, 405,692 bytes — tiny ginger kitten, huge amber eyes,
   peeking over a chunky knitted cream blanket, one paw on the edge, a
   small yellow butterfly on its ear, warm golden window light.
2. Resized with Pillow (LANCZOS) to 1024x1024, re-encoded JPEG quality 95:
   `kitten.jpg`, 293,328 bytes, sha256
   e1b98908b2502266a081967a5f96354ad0ad8076331bb51dafeb1988691e611d.
   Gate OK (<=1,048,576 bytes, 1024x1024).
3. `main.py` (stdlib only, written in this session) copies kitten.jpg
   byte-for-byte to /output/entry.png (or $MAKEFUN_OUTPUT_DIR, or --out),
   verifies sha256 before and after the copy; --self-test writes to a
   temp dir and verifies. A second, separate edit added comment lines
   clarifying the EXPECTED_SHA256 pin, so the entrypoint's final content
   comes from 2 messages that write/edit it (thinking_revised).
4. README.md from the requirements' readme_template (owner dashlabib,
   repo slug, referral code q5gfrt9g confirmed via kit `referrals`).
   LICENSE is MIT (SPDX, OSI-approved). GitHub repo entry (not a source
   bundle), so repo_readme / repo_about apply; no `kit init` (source
   bundles only).
5. Local verification: --self-test PASS; three runs to temp paths
   byte-identical (293,328 bytes, sha256 e1b98908..., JPEG 1024x1024).
   Gate OK. Deterministic: identical bytes across runs.

## NOT done (parent's job)

- No bundle, no submit. Parent bundles transcripts (this session
  5eb91e5a-73fe-435b-9a3f-dd98c70c5150) with --muse-usage and submits.
- Entry title at submit time: "Cutest Kitten Picture Showdown".
- Repo About (description/homepage/topics) to set with `gh repo edit`
  after the repo is created; kit check below was run before that step
  where noted.
