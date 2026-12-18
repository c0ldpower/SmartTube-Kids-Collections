# SmartTube Kids community catalogue

These are examples for parent review. The age labels are suggestions. Nobody has screened every video, and a channel grant includes future eligible uploads. Verify every link and title before making your catalogue public. When possible use stable UC identifiers. A reassigned handle can point to a different publisher.

## Maintaining the catalogue

1. Use this folder alone as the repository root on the main branch. Keep private lists, backups, app files and credentials out. Read access uses raw.githubusercontent.com with no GitHub login.
2. Open index.csv as UTF-8 with comma separators. Keep the header and column order. Use one unique stable id per collection, a title, short description, two or three letter language code, both age bounds or neither, category, revision label and a relative CSV path. Use only letters, numbers, underscores and hyphens for path parts. Match case. Do not change the id when revising an existing list.
3. Duplicate an example CSV. Each row has type, url, title and description. Choose channel or video. Paste a YouTube channel URL, @handle, UC ID, watch link, Shorts URL, youtu.be link or video ID. Title and description can be blank. The app uses the verified provider identity. Avoid formulas, tracking parameters and unrelated links.
4. In Excel choose CSV UTF-8. In LibreOffice select Text CSV, UTF-8 and comma. In Google Sheets download the current sheet as CSV. Disable automatic conversion of IDs and version cells. A text editor works too. Enclose cells containing commas or line breaks in double quotes and double any quote inside a quoted field. For example, write "Science, art and ""why"" questions". LF, CRLF, CR and an optional UTF-8 BOM are accepted. Do not use semicolon-separated exports.
5. Test the collection CSV locally using the parent file picker. Review the provider identities, failures and counts. Update its version in index.csv with every edit. Stage the list and index together. The app checks for changed versions when a parent opens or refreshes the catalogue. Previously imported grants remain local until the parent reviews and saves changes.

Each file is limited to 1 MiB. The index supports 150 collections. Each list supports 5,000 records. Names are limited to 120 characters, supplementary titles to 300 and descriptions to 400. No credentials, personal files, tracking or APKs belong here.
