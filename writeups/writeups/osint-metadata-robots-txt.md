# OSINT: robots.txt, Hidden Pages, and Metadata (TryHackMe)

## What I learned
How public staff pages, robots.txt, and file metadata can leak information attackers use, without any hacking involved.

## Staff/team pages
- Publicly listing employee names, roles, and emails is useful for visitors, but reveals the company's email format to attackers.
- Once the pattern is known (e.g. firstname.lastname@company.com), an attacker can guess emails for employees not even listed on the page.

## robots.txt
- A plain text file at the root of nearly every website (e.g. example.com/robots.txt).
- Tells search engines which pages NOT to index (show in search results).
- It is PUBLIC and readable by anyone. It is a request to search engines, not a security measure.
- A line starting with "Disallow:" reveals a real path/page on the site that is not linked anywhere publicly.
- Visiting that path directly often loads the page perfectly, since it was never actually protected, just not linked.

## Metadata in files
- Every file quietly records information about itself, called metadata.
- A photo can remember the camera used, the date, and sometimes the exact GPS location.
- A document can remember the program that made it and the account name of the person who wrote it (the Author field).
- None of this shows on screen when the file is opened normally. It is written automatically, and most people publishing a file don't know it's there.
- Tool used: exiftool <path to file>, which reads and displays a file's metadata.

## What I did
1. Found the staff page listing names, roles, and emails, and noted the email format.
2. Checked robots.txt and found a Disallow line pointing to /archive/.
3. Visited that path directly and found an old annual report PDF.
4. Downloaded the PDF and ran exiftool on it.
5. Read the Author field in the metadata, which exposed a real staff username.

## Key lesson
A page that is not linked anywhere is not the same as a page that is secured.
Files leak information about themselves (metadata) even when their visible content looks harmless.
Both are examples of OSINT: gathering useful information about a target using only what's already public, no hacking required.

## My own words
(Write 1-2 sentences here about what you found most useful or interesting.)
