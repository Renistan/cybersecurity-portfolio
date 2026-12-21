# How Websites Really Work: HTML, HTTP, DNS, and Security (TryHackMe)

## What I learned
The full journey from typing a URL to seeing a page, and where security commonly breaks down.

## The three building blocks of a webpage
- HTML: defines structure and content (headings, paragraphs, forms, images). Uses tags like <h1>, <p>, <form>.
- CSS: controls appearance (colors, fonts, layout). Example: body { background: #fdf6e3; }
- JavaScript: adds interactivity and behavior (animations, pop-ups, dynamic updates). Basic forms can work and submit data without any JavaScript at all.

## Forms and data submission
- <form method="POST" action="/submit"> wraps the form and defines where data is sent and how.
- GET fetches a page. POST sends data to the server.
- <button type="submit"> automatically triggers the browser to collect all form field values and send them, this is built-in HTML behavior, not JavaScript.
- type="password" only masks the input visually (shows dots on screen). It does NOT encrypt the data. The real value is sent as plain text unless other protections (HTTPS, hashing) exist separately.

## DNS (Domain Name System)
- Translates a human-readable domain name into a numeric IP address.
- Process: browser asks a DNS resolver -> resolver replies with the IP -> browser connects to that IP directly.
- This happens before any page can load.

## HTTP vs HTTPS
- HTTP: the protocol (rule set) browsers and servers use to communicate.
- HTTPS: HTTP encrypted using TLS/SSL. Shown by the padlock icon and "https://" in the browser.
- HTTPS protects data in transit; without it, anything sent (including passwords) travels as plain, readable text.

## The Request (browser -> server)
Example:
GET /confirm HTTP/1.1
Host: tbfc-holiday-2026.thm
User-Agent: Mozilla/5.0
Accept: text/html

- GET /path: requests a specific page.
- Host: the domain being requested.
- User-Agent: identifies the browser/device.
- Accept: content formats the browser can handle.

## The Response (server -> browser)
Example:
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1842
Set-Cookie: session=abc123; HttpOnly

- Status code: 200 OK = success. Other common codes: 404 Not Found, 403 Forbidden, 500 Server Error.
- Content-Type: the format of the content being returned.
- Content-Length: size of the response in bytes.
- Set-Cookie: asks the browser to store data (e.g. a session ID) for future requests.
- HttpOnly: a flag that prevents JavaScript from reading the cookie, a security protection against certain attacks.

## How real systems protect passwords (what a phishing site usually lacks)
1. HTTPS encrypts the password while it travels over the network.
2. On arrival, the server hashes the password (one-way, irreversible scrambling) instead of storing it directly.
3. Only the hash is stored. Login is verified by hashing the new attempt and comparing it to the stored hash, never by comparing plain text.
4. A fake/phishing form typically lacks guaranteed HTTPS and proper backend hashing, meaning a submitted password could be fully exposed in plain text to whoever controls the form.

## The real lesson
Technical protections (HTTPS, hashing) only work if a person doesn't hand over their credentials voluntarily in the first place. A legitimate form (HR, surveys, gift claims) should never ask for a system password. The first and most important line of defense is recognizing when a request doesn't make sense, before typing anything.

