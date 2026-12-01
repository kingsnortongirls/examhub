# KNGS Exam Hub

Static GitHub Pages assessment centre for Years 7–13. The home page links to individual year-group pages. The only published student catalogue is `assets/released.js`.

## Adding an assessment

1. Generate a fresh cryptographically random identifier (e.g. `python -c "import secrets; print(secrets.token_hex(12))"`).
2. Keep future assessment files outside this public repository until ready to release. When publishing, add the student assessment to `assessments/<random-id>/index.html` and use a separate random identifier for any staff guide under `staff/`.
3. Add the released assessment entry to `assets/released.js` with year, title, unit, marks, parts, minutes and a repo-relative path ending in a slash. Only listed items appear on year pages. Remove an entry to unlist a released assessment (a direct link will still work until its files are removed).
4. Use a unique localStorage key for each exam. The original Year 8 Unit 3 assessment keeps its existing key, so progress from the old root page survives on the same origin.
5. Test marking, targeted improvements, print evidence and navigation before release.

## Security limitations

Random URLs are a convenience, not access control. GitHub Pages and this repository are public. Anyone inspecting the repository, Git history, catalogue or client-side source may find files and answers. Do not publish confidential exams, student data or future assessments that must remain secret. Use authenticated server-side delivery and marking for secure exams. Student/staff assessment pages request noindex, which search engines may honour but is not an access restriction.
