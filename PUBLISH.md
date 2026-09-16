# Publishing AI Rickshaw v1.0: decisions, GitHub push and arXiv submission

Two documents are released together. The **research article** (`AI_Rickshaw_Research_Article_v1.0.pdf`, 20 pages) is the manuscript for arXiv and journal submission. The **technical report** (`AI_Rickshaw_Paper_v1.0.pdf`, 119 pages) is its supplementary reference design and lives in the repository (and on Zenodo, with a DOI). Everything referenced here is in the release folder, which unpacks from five zip files (part 1 documents and the arXiv kit, part 2 sources and banners, part 3 video, part 4 the report .docx, part 5 the figure PNGs) into one `aiRikha/` folder laid out as the repository should look.

## 0. Two decisions before anything is made public

**Patents.** Section 16.3 of the technical report names the mechanisms that might be patentable (the pressure-loss brake failsafe, the wading-probe arrangement and occlusion-governed cleaning, the thermal governor, the crowd-creeping controller). In jurisdictions without a grace period, public disclosure destroys their novelty. Either file applications on them before the push, or release the documents as their deliberate prior-art disclosure. The documents as written take the second course; nothing needs changing if that is the intent. If you want to file first, do not push or submit until the applications are lodged.

**DOI.** No square-bracket placeholder remains in either document. To print a DOI on the title page, reserve one on Zenodo first (New upload -> Reserve DOI), then rebuild with the variable and re-export the PDF before publishing:

```bash
cd paper
AIR_DOI="10.5281/zenodo.NNNNNNN" node build.js && python3 postfix.py AI_Rickshaw_Paper_v1.0.docx
# then export the PDF: soffice --headless --convert-to pdf AI_Rickshaw_Paper_v1.0.docx
```

The same `AIR_DOI` variable works for the article build (`./build_article.sh`) if the article gets its own DOI.

## 1. Push the release to GitHub (https://github.com/israfeelmasum/aiRikha)

The repository was empty on 15 September 2026. Unzip all five parts into one place and that folder is the repository.

```bash
git clone https://github.com/israfeelmasum/aiRikha.git
cd aiRikha
cp -r /path/to/aiRikha/. .        # the folder produced by unzipping the five release parts
git add .
git commit -m "AI Rickshaw v1.0: research article, technical report, figures, models and manuscript build"
git branch -M main
git push -u origin main
git tag -a v1.0 -m "AI Rickshaw v1.0 (15-16 September 2026)"
git push origin v1.0
```

Then on GitHub: **Releases -> Draft a new release -> tag v1.0**, title "AI Rickshaw v1.0", paste the first two paragraphs of README.md, attach the article PDF, the report PDF and the gap-analysis PDF as assets, and publish. No file exceeds GitHub's 100 MB per-file limit (the largest is the 27 MB report .docx).

**Zenodo.** Connect the repository to Zenodo (zenodo.org -> GitHub -> switch the repository on) before creating the GitHub release, or upload the release folder manually; Zenodo mints the DOI. If you reserved a DOI in step 0, use that upload.

## 2. Submit the research article to arXiv (primary cs.CR, cross-list cs.LG)

`arxiv/arxiv_metadata.txt` holds every field ready to paste and `arxiv/abstract.txt` the 1,854-character abstract (limit 1,920). The file to upload is `AI_Rickshaw_Research_Article_v1.0.pdf` (1.6 MB, fonts embedded, produced from a Word manuscript, so arXiv's PDF-only route applies).

1. Sign in at https://arxiv.org/user and choose **Start New Submission**; verify contact details and accept the agreement.
2. **Licence:** choose *CC BY-NC-SA 4.0*, matching the licence printed on the article. Do not choose CC BY or the arXiv perpetual licence.
3. **Upload** the article PDF and process it.
4. **Metadata:** paste title, author with the three affiliations, abstract and comments from the metadata file. Journal reference and DOI blank.
5. **Classification:** primary **cs.CR (Cryptography and Security)**, the category in which you hold endorsement; cross-list **cs.LG (Machine Learning)**, and cs.RO and cs.CY if the form allows. Cross-lists do not need a separate endorsement; moderators may drop one they judge a poor fit or reclassify, which is not a rejection.
6. **Preview and submit.** Submissions completed before 14:00 US Eastern on a weekday are normally announced at 20:00 Eastern the same day. The confirmation e-mail gives the identifier (2609.NNNNN) and arXiv assigns DOI 10.48550/arXiv.2609.NNNNN automatically. New submitters are sometimes held for a moderator check for a few days; wait, do not resubmit.
7. **Optional, later:** submit the technical report as a second arXiv item under the same categories, with a comment pointing to the article's identifier; or leave it on Zenodo and GitHub only.

## 3. After the identifiers arrive

- Write the arXiv identifier and the Zenodo DOI into `README.md` (How to cite), `CITATION.cff` (the `identifiers` block) and the GitHub release notes; rebuild the documents with `AIR_DOI` if you want them on the title pages, and commit the change as v1.0.1.
- Post the arXiv link and the repository link on your website and profiles; the concept video (`video/AI_Rickshaw_concept_video.mp4`) and the two banners are the shareable assets.

## 4. What must not be uploaded

Nothing in this folder contains personal data beyond the author's own contact details. The CVs, the banking manuscript and the reviewers' notes used while writing are **not** part of the release and should not be committed. The author photo in `figs/png/author_photo.png` is the one the author supplied.
