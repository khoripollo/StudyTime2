# Black-box test results (PM2.2 plan, run for PM2.4)

**Tester:** Nyla Eyob
**Dates run:** 12/9/2026 on `main` after PRs #22, #23 and #25 were merged; 12/13/2026 for the theme tests, on the PR #24 branch (`git fetch origin pull/24/head`), because PR #24 wasn't merged yet
**Setup:** `docker compose -f Docker-compose.yml up --build`, then `alembic upgrade head`, then the app at http://localhost:5173 with a new test account

The test cases come from the PM2.2 black-box test plan. Each one was run by hand in the browser.

**Test files used** (made on the tester's computer, not committed):
- `big.pdf`: a 25 MB file named .pdf
- `test.exe`: a short text file named .exe
- `empty.pptx`: a 0-byte file
- `broken.pptx`: a text file renamed to .pptx
- A real PowerPoint file with text on its slides

## Summary

| Result | Count | Tests |
|---|---|---|
| Pass | 10 | #1, #2, #3, #4, #5, #6, #7, #8, #9, #10, #11 |
| Fail | 0 | none |
| Not run | 1 | #12 (deleting all sets wasn't implemented as of 12/13) |

## Results

| # | Test (author) | Test inputs | Expected result | Actual result | Status |
|---|---|---|---|---|---|
| 1 | PowerPoint upload (TyKhori) | A real .pptx file | Accepted if the file format is valid | Uploaded a real .pptx. The app accepted it and its status changed to "extracted." | **Pass** |
| 2 | UI customization (TyKhori) | Switch from the default theme to another theme | The theme changes | On the PR #24 branch, opened the theme picker in the sidebar and switched between Light and Dark. The whole page changed to the chosen theme right away, without a reload. | **Pass** |
| 3 | Saveable flashcards: PDF download (Ryan) | A flashcard set ("Test set," 3 cards) | A complete PDF of the set downloads | Opened "Test set" and clicked "Download PDF." A PDF downloaded and opened correctly, showing the set's name and every card's front and back. | **Pass** |
| 4 | Invalid file upload (Delina) | test.exe | The file is rejected with an error message, without crashing | Uploaded test.exe. The app rejected it and showed "Only PDF files are supported right now." No document was added, and the app didn't crash. (This was run before PR #25 merged. After it, the message lists PDF and PowerPoint.) | **Pass** |
| 5 | Flashcard persistence (Delina) | A set with 3 question-and-answer cards | The saved set stays available with the same content | Created "Test set" and added 3 manual cards. Left the flashcard view, reopened the set from Flashcard sets and refreshed the page. The set still had the same 3 cards with the same content. | **Pass** |
| 6 | UI theme persistence (Delina) | A theme different from the default | The chosen theme is still active after reopening | On the PR #24 branch, set the theme to Dark, refreshed the page, then logged out and back in. Dark was still active both times. | **Pass** |
| 7 | Empty file upload (Nyla) | empty.pptx (0 bytes) | Rejected with "Uploaded file is empty" | Uploaded empty.pptx. The app rejected it and showed "Uploaded file is empty." No document was added, and the app didn't crash. | **Pass** |
| 8 | Content extraction (TyKhori) | A .pptx with text on its slides | Text is extracted from each slide | After the .pptx was extracted, clicked "Generate flashcards with AI." The flashcards were built from the slide text (for example, Frances Haugen's 2021 leak and how Facebook's algorithm scores "meaningful social interactions"). | **Pass** |
| 9 | File size limit (Nyla) | big.pdf (25 MB) | Rejected with "File is too large (max 20MB)" | Uploaded big.pdf. The app rejected it and showed "File is too large (max 20MB)." Nothing was added, and the app kept working. | **Pass** |
| 10 | Corrupted file upload (Nyla) | broken.pptx (a text file renamed to .pptx) | Rejected or marked as failed, without crashing | Uploaded broken.pptx. The app accepted the upload, then marked it "extraction_failed" in the document list. The app didn't crash, and the other documents were unaffected. | **Pass** |
| 11 | Flashcard set deletion (Daria) | A set "Delete test" with one card | The set is gone from the user's view and the database | On 12/14, on the PR #27 branch, opened "Delete test" and clicked "Delete set." Clicking Cancel left the set unchanged. Clicking OK deleted the set and returned to Flashcard sets, where it no longer appeared. The card was still on its document's flashcard page. | **Pass** |
| 12 | All flashcard sets deletion (Daria) | None | No sets left in the user's view or the database | Not run. Set deletion (US-004) hadn't been implemented as of 12/13: there was no pull request and no delete-set feature in the app. | Not run |

## Notes
- **Setup step to remember:** after pulling, run `alembic upgrade head`. Before it was run, creating a set failed with "Failed to fetch," because the `flashcard_sets` table didn't exist yet. After the migration, it worked.
- The theme tests (#2, #6) were run on the PR #24 branch before it was merged. Before running them, all 256 backend tests passed with PR #24 merged into main locally.
- The PM2.2 plan numbered the cases without IDs. They're numbered 1 to 12 here in the order they appear in the plan.
