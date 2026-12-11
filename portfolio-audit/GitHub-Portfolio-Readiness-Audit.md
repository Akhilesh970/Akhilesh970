# GitHub Portfolio Readiness Audit

**Akhilesh Ailam · 11 December 2026**

**Lead with Car Rental, pin Snake second, and hold Banking until its provenance and launch issues are resolved.** Student Management is the strongest candidate for a full-stack flagship if its source confirms a complete, runnable React-to-Spring Boot workflow. It remains unranked until it can be reviewed.

## Scope and evidence

GitHub authenticated as `Akhilesh970`. This audit covers the three matching repositories on their default branches, including tracked files, documentation, dependency imports or CDN references, and public demo availability. Both Python entry points passed a syntax compilation check. Their desktop GUIs were not run. The Car Rental deployment returned HTTP 200 and served the landing-page HTML. No browser interaction or mobile rendering was tested. No GitHub changes were made.

| Rank | Project and revision | Portfolio readiness |
| --- | --- | --- |
| 1 | [Car Rental System](https://github.com/Akhilesh970/Car-Rental-System/tree/bfd67da1f87671b12abe303d076f5abe799a82cd) | Best recruiter entry point. A hosted, multi-page frontend reviewers can open directly. The forms are prototypes. |
| 2 | [Snake Game](https://github.com/Akhilesh970/Snake-game/tree/56abce0bf0561bcbc0b6a83144426ed2e0549f4e) | Best small Python walkthrough. Core game logic is easy to locate, but the README overstates the implemented features and omits setup. |
| 3 | [Banking System](https://github.com/Akhilesh970/Banking-System-Management/tree/ab605ee3c28e687ed26fc0aa9903a8527f14c2a3) | Hold. Bundled documentation credits another developer, and source inspection found a case-sensitive asset mismatch and transaction validation defects. |
| Unranked | Student Management System (Spring Boot + React) | No matching repository surfaced in the connected account's owned repository list or account-scoped search. README, build files, architecture, and demo are unverified. |

## Prioritized improvements

| Priority | Project | Action and acceptance check |
| --- | --- | --- |
| P0 | Car Rental | Replace the title-only README with the supplied draft. Put the hosted URL in the repository website field and portfolio card. Open the link in a private browser window and click through all six pages. |
| P0 | Snake | Publish the supplied README, which removes the SQL and asset claims and documents the real controls and scoring. Add a dependency file with a Pygame version tested on a clean install. Verify launch and a full game from a fresh clone. |
| P0 | Banking | Confirm upstream source and redistribution terms, preserve the bundled developer credit, and document your own changes explicitly. Keep it out of the featured portfolio until you can show a contribution you can explain. |
| P1 | Car Rental | Give each form field a unique ID and associated visible label. Show clear demo feedback on form submission and remove the contact form's missing PHP action. Test keyboard navigation and narrow-screen layouts. |
| P1 | Snake | Replace nested screen calls with one loop and explicit menu, gameplay, and game-over states. Use a non-blocking timer. Verify repeated restarts and window close during game over. |
| P1 | Banking | Fix the asset filename mismatch, use paths relative to the script, and validate positive whole-number amounts before writing. Test invalid amounts, insufficient funds, and consistency between the balance and history. |
| P2 | Car Rental and Snake | Add a desktop/mobile screenshot pair for Car Rental and a short gameplay GIF for Snake. Record only implemented behavior. Review asset credits and add licensing information where rights are clear. |

## Repository findings and interview preparation

### Car Rental System

The title-only README leaves reviewers to discover `index.html`, `home.html`, `mb.html`, `pop.html`, `contact.html`, and `login.html` on their own. The repo has four CSS files, inline JavaScript for switching the authentication screens, local images and video, and no package manifest or build step. The booking page loads Bootstrap 4.5 and duplicates Font Awesome 4.7 across two CDNs. The login stylesheet imports Poppins from Google Fonts.

The booking page repeats `id="input-group"`, and its form has no backend handler. The login form navigates to `home.html`, while contact submits to `/action_page.php`, which is absent from the tracked files. The landing page links to a bundled video of about 23 MB. Keep the demo link prominent and check whether the video can be compressed without losing clarity.

**Interview demo.** Start on the hosted landing page, open the city gallery, then show the booking form. Explain how the pages and styles are organized, how the login/signup switch works, and how you would distinguish UI validation from server-side checks. If asked to extend it, describe an API that accepts pickup/drop-off dates and confirms availability before creating a booking. Describe that API as a proposed extension.

Sources: [Live demo](https://akhilesh970.github.io/Car-Rental-System/) · [Booking form](https://github.com/Akhilesh970/Car-Rental-System/blob/main/mb.html) · [Login UI](https://github.com/Akhilesh970/Car-Rental-System/blob/main/login.html) · [Contact form](https://github.com/Akhilesh970/Car-Rental-System/blob/main/contact.html)

### Snake Game

The tracked files are `README.md` and `snake.py`. Pygame is the only third-party import. There is no dependency manifest, test suite, or linked demo, and the conventional GitHub Pages URL returned HTTP 404. The README claims SQL-backed high scores and image assets and says each fruit adds one point. The script draws rectangles, keeps score in memory, and adds five points per fruit. It supports both WASD and arrow keys.

The game-over screen sleeps for three seconds and calls the menu from inside the existing gameplay call. Repeated plays can accumulate nested calls. Food coordinates are random pixel positions with no check for overlap with the snake. Draw food from unoccupied grid cells and isolate movement and collision rules so they can be tested without opening a Pygame window.

**Interview demo.** Collect food, trigger a wall collision, and show the score. Walk through how the body grows by retaining the tail when food is eaten, then explain how the game detects collision with rectangles. A good follow-up is how a single state loop would keep input and the close button responsive between rounds.

Sources: [Current README](https://github.com/Akhilesh970/Snake-game/blob/main/README.md) · [Game loop](https://github.com/Akhilesh970/Snake-game/blob/main/snake.py)

### Banking System Management

The top-level README is absent. The nested instructions file credits Prashasy Ashok and points to code-projects.org. The implementation is a Python Tkinter GUI with GIF assets and local text files for account records and transaction history. It includes account creation, login, credit/debit, balance display, and history. No dependency manifest or hosted UI was found. The conventional GitHub Pages URL returned HTTP 404.

The startup code requests `quit.gif`, but the tracked file is `quit.GIF`. Relative asset and data paths also depend on the current working directory. Amount validation accepts inputs that parse as floats, while later code converts the original string with `int()`. For example, `1.5` passes the first check and fails the second. Negative amounts can reverse the intended effect of credit or debit, and balance and transaction history are written separately. Account files contain plaintext PINs. Keep any demonstration limited to synthetic data.

**Interview use.** Discuss it as an attributed learning project or maintenance exercise. If you make improvements, show a small before-and-after diff and explain how you tested it. A substantive extension would put balance changes and transaction history in one SQLite transaction and test that a failed write leaves both consistent.

Source: [Banking source and bundled instructions](https://github.com/Akhilesh970/Banking-System-Management/tree/main/SimpleBankingSystem_PYTHON/BankingSystemSimple)

### Student Management System

Supply the repository URL or a source ZIP. To assess whether it should lead the portfolio, review the Maven or Gradle manifest, frontend manifest and lockfile, setup and database configuration, API routes, and one complete student-record workflow. If that workflow is reproducible, prepare an interview demo that traces a React interaction through the API and persistence layer, then shows how one invalid input is handled. Confirm the implemented flow before naming endpoints, database technologies, or validation behavior in the portfolio.

## README drafts

The accompanying Markdown files are intended to replace the respective repository READMEs. They describe the current implementation so they can be used before the proposed fixes. Run the Snake setup commands once on a clean desktop before pinning a tested dependency version.
