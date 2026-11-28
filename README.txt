LIBRARY BOOK ISSUE / RETURN TRACKER

FILES
- server.cpp: C++17 REST API and SQLite database setup.
- index.html: Single-file responsive web interface.
- httplib.h: cpp-httplib single-header dependency (included; upstream project:
  https://github.com/yhirose/cpp-httplib).

The page follows the device color theme by default; the theme button cycles
through system, light, and dark. The footer includes IIIT Bhopal's official
website and an Attendance project link supplied by the user. A custom open-book
logo is embedded in the page header and browser tab icon, so no extra image file
is needed.

SETUP (Windows with MinGW-w64 g++)
1. Install SQLite development files for your MinGW toolchain so sqlite3.h and
   libsqlite3 are available to the compiler and linker.
2. Open Command Prompt or PowerShell in this folder and compile:

   g++ -std=c++17 server.cpp -o server.exe -lsqlite3 -lws2_32

3. Run server.exe. It creates library.db in the current folder automatically
   and listens on http://localhost:8080.
4. Open index.html in a browser. Keep server.exe running while using the page.

If the server cannot be reached, the page switches to prototype mode with sample
data and working add/issue/return/search/export actions. Prototype data persists
in that browser's local storage and does not sync with library.db. Reload the
page after starting the server to reconnect.

The database is local to the folder from which server.exe is launched. Back up
library.db to preserve the catalog and issue history.

REST API
- GET /books?q=term — catalog, optionally filtered by title, author, or ISBN.
- POST /add-book — JSON: book_id, title, author, isbn, total_copies.
- POST /issue — JSON: student_name, scholar_no (9 letters/digits), book_id.
- POST /return — JSON: record_id.
- GET /records — all issue records; add ?active=1 for active issues only.

5-POINT VIVA EXPLANATION
1. The C++ program starts an HTTP server on port 8080 using cpp-httplib. Each
   route receives a request and sends a JSON response.
2. SQLite stores data in library.db, so the records remain after the program
   closes. The two tables are created automatically the first time it runs.
3. Prepared SQL statements pass user values separately from SQL commands,
   which prevents entered text from changing the query.
4. Issuing and returning use database transactions. A transaction keeps the
   issue record and available-copy count in sync if an operation fails.
5. The browser page uses Fetch API to call the C++ routes. JavaScript updates
   the dashboard and tables, calculates which issues are overdue from the API,
   and exports the visible records as a CSV file.
