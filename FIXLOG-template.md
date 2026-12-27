# Task 2: Bug-Fix Sprint with a Fix Log

One row per ticket, in ticket order. Every ticket gets a status, including the ones you do not change.

**Status values:** `Fixed` · `Duplicate of WEB-xxx` · `Won't fix` · `Works as intended`

For `Fixed`, link the commit (open the commit on GitHub and copy its address). For the other statuses, write the reason in the "Root cause" column and leave the commit empty.

| Ticket | Status | Root cause (why it happened) | Fix (file and what you changed) | How you checked | Commit |
| --- | --- | --- | --- | --- | --- |
| WEB-101 | | | | | |
| WEB-102 | | | | | |
| WEB-103 | | | | | |
| WEB-104 | | | | | |
| WEB-105 | | | | | |
| WEB-106 |	Fixed|	A general .status-list .badge rule forced all status badges to green|Removed the overriding background and text-color declarations while keeping badge sizing styles |	Verified the live GitHub Pages website; Running is green, Delayed is amber, and Cancelled is red |https://github.com/Janani0825/Nadipaar-Ferry/commit/f2288ecef3eb1d6c34575a394aac42b129cfd374 |
| WEB-107 | Fixed  |The jetty image had a fixed height of 260px without preserving its aspect ratio, causing distortion |Changed the image CSS to use responsive width, automatic height, a 16:9 aspect ratio, and object-fit: cover |Verified the live Jetties page; the Majhi Tapu photo displays in a natural, undistorted proportion| https://github.com/Janani0825/Nadipaar-Ferry/commit/b231ba7ff31371182aa7fc02ebbb22c5de9fdf0f |
| WEB-108 | Fixed | The Lohapul section incorrectly reused the kaithi-ghat ID, so the navigation link could not target it correctly. | Changed the Lohapul section ID to lohapul. | Verified the live Jetties page; clicking Lohapul jumps to the correct section. | https://github.com/Janani0825/Nadipaar-Ferry/commit/ff6e2c61cae31940d7c78a37a01da110000ad5c0 |
| WEB-109 | | | | | |
| WEB-110 | Fixed | The time-formatting function did not add leading zeros, so times could appear as `7:0` instead of `07:00`. | Updated the `format()` function to pad both hours and minutes to two digits. | Verified the formatting function using `format(420)`, which returned `07:00`. |https://github.com/Janani0825/Nadipaar-Ferry/commit/52a6714c001bcaf2dab76ae0326e741dc0365f2a
| WEB-111 | | | | | |
| WEB-112 | Fixed | The Fares page had the generic title “Untitled” and no meta description. | Added the page-specific title “Nadipaar Ferries \| Fares” and a descriptive meta description in the HTML head. | Refreshed the published Fares page after deployment and saved the after screenshot. | https://github.com/Janani0825/Nadipaar-Ferry/commit/dd0a781ea94b45f26b1085fe8ae1b6cb3ad43224 |
| WEB-113 | | | | | |
| WEB-114 | | | | | |
| WEB-115 | | | | | |
| WEB-116 | | | | | |

## Notes

- Bugs you found that were not in any ticket (optional):
- One thing you learned about the browser's developer tools:
