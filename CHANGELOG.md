<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/madebyshanxal/NativeVTOP/raw/main/assets/banner-dark.svg">
  <img src="https://github.com/madebyshanxal/NativeVTOP/raw/main/assets/banner-light.svg" alt="VTOP Native (VIT Bhopal Campus): the VIT seal, the app's name and the VIT Bhopal logo" width="100%">
</picture>

# Changelog

Versioning is **Version.Revision**. Each release lives in its own folder, named with its stage: V0 to V7 are **alpha** (`V0-alpha` … `V7-alpha`), V8 to V10.2 **beta** (`V8-beta` … `V10.2-beta`), and from V11 every version is a stable **release** (`V11-release`, …); each folder's APK carries the same suffix (e.g. `build-output/VTOP-Native-V10.2-beta.apk`).
Current status: **Stable**. The beta series reached system stability, and V11-release was the first stable version.
A version bump resets the revision to 0.

## V16-release — 2026-12-09
VTOP re-read end to end, progressive frosted glass, a much darker dark mode, and fluid, snappy motion on the latest Material 3 Expressive.
- **VTOP, re-read.** VTOP has reorganised its menu: 74 entries in 18 groups now (My Info, Info Corner, Proctor, Academics, Research, Examination, Library, Services, Bonafide, Online Payments, Convocation, Hostels with its Counselling section, CITL FDP, Events, SW Events, ECA Club Registration, Help, My Account). The app's Menu shows exactly those groups, in VTOP's order, read live as always. Every entry was opened against the live portal, and on pages with a semester or other list, a choice was made so the page loaded its data, as you would: 69 open natively, and the other 5 are refused by VTOP itself (Spotlight, Mess Change, Provisional Allotment Letter, Group preferences, Club/Chapter Enrollment) and say so in plain words.
- **Contact Us sits at the top of Menu**, on its own with a phone icon, where VTOP's sidebar has it (it used to be filed under Help).
- **Fields are named as on VTOP.** Where VTOP puts a field's label in the column to its left (Time Table's and Class Attendance's "Semester", Roommate Eligibility's "Register No", Registration Status), the field now carries that label, and it isn't shown a second time as loose text above it; the app no longer names such fields from VTOP's internal field names ("Semester Sub Id", "Stdntslgndtls Register Number").
- **Progressive frosted glass.** The top and bottom bars are fully frosted at the screen's edge and ease to a light frost where they meet the page, both blur and tint, so the glass melts into the content instead of ending in a line (the hairline that appeared under the top bar on scrolling is gone). Drop-down menus, dialogs and sheets stay fully frosted.
- **A much darker dark mode.** Almost black with the faintest indigo (#07070B), surfaces stepping up in small even steps so cards and bars still read apart, on a minimal gradient (#040406 → #09090E), with fainter colour glows; the launch screen matches.
- **Fluid, snappy, minimal bounce.** Every Material 3 Expressive component (buttons, switches, menus, sheets, the loading indicator) moves on the app's own tuned motion scheme, and the app's springs are quicker with only a hint of overshoot: pages slide, sections open, cards press, dialogs pop in and the selected tab's icon lifts, all settling fast.
- **More room.** A little more space around and between cards, tiles, rows, table cells and menu choices, and slightly wider side margins on phones.
- **Rotating and resizing.** Turning the phone, unfolding, or snapping into split screen: the relaid screen settles in with a quick fade and a touch of scale instead of jumping, and cards slide to their new columns on the same spring (small free-form resizes don't trigger it). Checked on a phone in portrait and landscape and on a tablet in both: landscape phones get the slim bar with the session timer beside the buttons and the compact bottom bar; tablets get the side rail and two or more columns.
- **Tables inside tables fit the screen.** A cell spanning a whole wide table that holds tables or sections (Credentials' Wi-Fi details) now lays them out to the width on screen, so you can read them without scrolling the whole table sideways.
- **Date fields on landscape phones** open the date picker in its typed-date mode (the month grid doesn't fit; it's one tap away), starting on the field's current date, with the screen frosted behind it like every other dialog.
- **No lone half-width cards.** On tablets, a dashboard card that would sit alone beside an empty column (CGPA and credit status) spans the row.
- **Fixes from an audit.** The "VTOP Native updated" notification checks the notification permission first (Android 13+), as the app's other notifications already did; Android lint now passes with no errors.
- **Latest libraries.** Material 3 1.5.0 (the stable Expressive release), Compose 1.13 (BOM 2026.12.00), Haze 2.2 (its new blur engine gives the progressive glass), Navigation 2.10.2, Lifecycle 2.11.1, Core 1.19.1, OkHttp 5.5.1, Jsoup 1.24.1, kotlinx.serialization 1.13, built with Kotlin 2.5.0, Android Gradle Plugin 9.5.3 and Gradle 9.9.3 against Android 17 (API 37.2).
- Release-signed APK: `VTOP-Native-V16-release.apk`, version `16.0-release`, shown in the app as "Version: V16-release".

## V15.1-release — 2026-11-17
Revision: a crash fix for Credentials, and drop-down menus as real frosted glass in the Material 3 Expressive style.
- **Credentials no longer closes the app.** Opening My Info › Credentials crashed V15: its Wi-Fi details are a table inside a table cell, and V15 sized table rows in a way that can't handle that. Rows are now measured directly, in the one table every module uses, so a cell can hold whatever VTOP puts in one (another table, a label/value list, a section) on any page. A column that holds such a block also gets room for it.
- **Menus you can't see through.** A drop-down used to be a see-through panel, so the page title, buttons and text behind it showed through its choices. Every menu is now frosted glass: what is behind it is blurred until nothing can be read, then tinted, and only the menu's own area is frosted (the rest of the screen stays sharp). On Android 11 and older, which can't blur, menus are almost solid.
- **Material 3 Expressive menus.** A rounded container that springs open from the control and closes the same way, the current choice shown as a filled pill with a tick, rounded touch feedback on each choice, and a long list opening with the current choice in view. The arrow on the control turns over, with a small bounce, while its menu is open.
- **One menu everywhere.** Choose Semester, every VTOP drop-down in the modules, "Show N entries" on tables, the sign-in help form's Category and the web page's ⋮ menu are the same component, so they look and move alike. "Desktop site" is ticked like any other selected choice.
- **Dialogs and sheets hide what's behind them too.** While a dialog, bottom sheet or the update pop-up is open, the whole screen is blurred behind it, top and bottom bars included (the bars used to stay sharp and show through), and the panels themselves are less see-through.
- Release-signed APK: `VTOP-Native-V15.1-release.apk`, version `15.1-release`, shown in the app as "Version: V15.1-release".

## V15-release — 2026-11-17
VTOP's new modules, a glass look with livelier motion, and update reminders that keep coming back.
- **Every module in VTOP's menu, re-checked.** VTOP's menu has grown to 139 entries. All of them are listed and were opened against the live portal: 116 open natively. The other 22 are ones VTOP itself refuses or doesn't have (for example Library Due, Mess Change, Minor/ Honour); they now say so in plain words ("VTOP answered "not found"… this page isn't available on the portal right now") instead of a bare error code.
- **Tables without a header row look like VTOP's.** Label-and-value tables (Class Messages, Online Transfer, Student Bank Info, the Wi-Fi details under Credentials) and numbered lists (Acknowledgement View's documents) no longer have their first row drawn as a header; in two-column ones the labels are shaded as labels.
- **Empty tables keep their column headings** when VTOP writes them as plain cells (the wallet ledgers, Online Transfer's history, SAP Dashboard, Grade History's baskets) instead of becoming a line of text.
- **Radio buttons and checkboxes are named by the words next to them** ("Apply New", "Previous Requests", "Regular Arrear", "Dose-1") instead of their group's heading.
- **Fields get the right label**: the one right before them (My Scholarships' Organization Type was labelled "STUDENT NAME"; Hostel Room Master's dates were mislabelled). Rows of "label: value" read as label/value rows.
- **My Scholarships opens** (it failed with "This page couldn't be displayed").
- **VTOP's own "Unable to process your request" answer** shows as a notice, as on VTOP. Empty lists aren't drawn. In Support & Complaints, the "No tickets match your filters" row stays hidden until it applies. Contact Us has its icon in Menu.
- **Update reminders.** While a newer version is out, the update pop-up now also opens after every sign-out (and when the session ends), on the sign-in page, and when you come back to the app after 10 minutes or more away, as well as every time the app starts.
- **Glass.** Cards are see-through glass over soft glows of the theme's colours (in dark mode over the steel gradient, and now in light mode too). Dialogs, bottom sheets, dropdown menus and the update pop-up are glass panels, with the screen blurred behind them (the sign-in page included). On Android 11 and older, which can't blur, panels stay almost solid so text stays readable.
- **Soft edges.** No more white or dark outlines: a card's edge is light catching its top that fades away down the sides, and outlined buttons, text fields, segmented buttons, switches, dividers and table grid lines are drawn much fainter, in light and dark mode alike.
- **Livelier motion.** A small bounce as things land: cards rise in and settle, pages slide with a slight overshoot, sections open with a soft spring, dialogs pop in, the selected tab's icon bounces, and the Collapse all button pops in and out.
- Release-signed APK: `VTOP-Native-V15-release.apk`, version `15.0-release`, shown in the app as "Version: V15-release".

## V14.1-release — 2026-11-05
Revision: marks behind each grade, the grade history PDF, and Club Enrollment's selection box.
- **Grades: View marks.** Each course on Grades has **View marks**, like VTOP's View Mark button: it loads the course's class number, course type and every assessment (max mark, weightage, status, scored and weighted marks) as VTOP's table, with the total. Collapse all closes them.
- **Grade History's download opens as a PDF.** VTOP labels that file with a wrong type, so phones offered it to unrelated apps (an AI app on one phone). The app now goes by the file itself, so it opens in your PDF viewer; any other mislabelled VTOP download is handled the same way.
- **Club Enrollment's "Your Selection" box looks like VTOP's**: a tinted card with its heading, each club with a round number badge (green once chosen), the small "Club 1 · Technical" label, a tick before the club's name, a line between the two, and VTOP's green **Registered** button, which, as on VTOP, can't be pressed. The club dropdowns no longer show a made-up label above them.
- Buttons VTOP turns off show as turned off and can't be pressed.
- Release-signed APK: `VTOP-Native-V14.1-release.apk`, version `14.1-release`, shown in the app as "Version: V14.1-release".

## V14-release — 2026-11-05
Every VTOP page now looks the way VTOP shows it: tables stay tables, lists stay lists.
- **Tables are always tables, as on VTOP.** The list/table switch is gone everywhere. A table VTOP shows as a table is a table in the app, even when it's empty (its column headings stay, as on VTOP, instead of turning into a bulleted list), and rows with buttons or dropdowns stay rows of the table. Lists VTOP shows as lists stay lists.
- **VTOP's table controls are back.** Where VTOP adds them (FDP Registration, Participant Certificate, Biometric Report, My Curriculum…), tables have the same **Show N entries** choice, **Search** box, sortable column headings, "**Showing 1 to N of M entries**" line and **Previous / Next** pages, with each page's own settings (for example, no search box on Biometric Report, 50 rows per page on FDP Registration). Empty ones say "No data available in table".
- **Tables keep VTOP's structure**: a title row across the top (eCertificates' "University Day Certificates"), cells that span several columns ("No Certificates to Download"), label cells beside their values (Hostel Fees' Name / Register Number grid), and coloured rows.
- **Wide tables: your choice.** In Settings › Appearance › **Wide tables**, pick **Scroll sideways** (tables keep their width; swipe to see every column) or **Fit to screen** (tables shrink to the screen's width and long cells wrap, without breaking words). Long cell text is no longer cut short.
- **Curriculum shows passed and failed courses** in green and red, as VTOP does (a failed course is listed again, in green, once it's passed), with a key under each category. Each course code now downloads its **syllabus**, like the download icon next to it on VTOP.
- **Spot-light documents open.** Notices that are documents (such as "SDC Support for VTOP Login and Other Technical Issues") open the PDF, as on VTOP.
- **Grade History: Download grade history**, the document VTOP offers on that page.
- **Club Enrollment shows your clubs.** The locked Technical and Non-Technical club dropdowns show the clubs you're registered in, and the **Your Selection** box with both clubs and the Registered button appears, as on VTOP.
- **Long text goes under its label.** A paragraph (a note, payment instructions, a long programme or school name in Profile) now sits under its label at full width instead of in a narrow column beside it; short values stay beside their labels. Change Password's **NOTE** is a heading with its bulleted list again, as on VTOP.
- **Collapse all.** Screens with two or more sections that open and close (Profile, My Curriculum, Menu, "All details" on Attendance and Marks, VTOP's accordions) have a **Collapse all** button in the top bar while any section is open.
- Release-signed APK: `VTOP-Native-V14-release.apk`, version `14.0-release`, shown in the app as "Version: V14-release".

## V13.3-release — 2026-11-03
Revision: Academics Calendar as a real month calendar.
- **Academics Calendar is now a month calendar, like a calendar app's month view.** Instead of a list of days (or a wide table), the month shows as a grid of weeks, Sunday to Saturday, with today's date circled. Each day shows its entries as small coloured bars: holidays in red, CAT and other tests in amber, class days in blue, days without classes in grey.
- **Tap a day to see its events.** A pop-up shows the full date and everything VTOP lists for that day, such as "Holiday · Independence Day - Holiday".
- **The month buttons are one row you swipe sideways**, instead of one button per line. The month on show is highlighted and kept in view.
- The list/table switch is gone from the calendar; it always shows as the month grid.
- Release-signed APK: `VTOP-Native-V13.3-release.apk`, version `13.3-release`, shown in the app as "Version: V13.3-release".

## V13.2-release — 2026-11-02
Revision: summary tiles in a row are the same height.
- **Summary tiles side by side are always the same height.** With a large system font size, a tile whose label wraps to two lines (such as **Classes attended** on Attendance) used to be taller than the tiles next to it, leaving a ragged bottom edge. Now every tile in a row grows to the height of the tallest one, with its number at the top and its label at the bottom, on every screen with these tiles (Home, Attendance, Time Table, Grades, Grade History, Curriculum). At normal font sizes they look as before.
- Release-signed APK: `VTOP-Native-V13.2-release.apk`, version `13.2-release`, shown in the app as "Version: V13.2-release".

## V13.1-release — 2026-11-02
Revision: summary numbers that fit at large font sizes.
- **Numbers in the summary tiles no longer get cut off.** With a large system font size, a long value such as "175/180" in Attendance's **Classes attended** tile was cut short ("175/1…"). Now the number shrinks just enough to fit its tile, on every screen with these tiles (Home, Attendance, Time Table, Grades, Grade History, Curriculum); at normal font sizes everything looks as before.
- Release-signed APK: `VTOP-Native-V13.1-release.apk`, version `13.1-release`, shown in the app as "Version: V13.1-release".

## V13-release — 2026-11-01
Sturdier updates, feedback that waits for a connection, a safer session, and up-to-date foundations.
- **Feedback is kept when there's no connection.** If a report can't be sent because you're offline, it's saved on the phone ("Saved · It'll be sent automatically when you're back online") and sent by itself once there's a connection, even if the app is closed. Up to 5 reports can wait; they're listed under **Waiting to send** on the Feedback page, each with a Delete button.
- **Feedback works when the phone's clock is wrong.** A report from a phone whose clock was more than 15 minutes off used to fail with "That couldn't be checked". Now the app sends it again at once using the feedback portal's own time, so it goes through.
- **Update checks no longer fail on busy campus Wi-Fi.** GitHub allows only 60 update checks an hour from one internet address, which a whole hostel can share. The app now asks VTOP Native's own portal, which keeps a copy of the latest release for a few minutes, and asks GitHub directly only if the portal can't be reached. Downloads still come from GitHub, with the same checks as before.
- **Offline copies are capped at 1 GB** by default. In Settings › Offline copies, type your own limit in **Maximum size (MB)** and press Done; when it's full, the oldest saved pages are removed first.
- **Signing out also clears in-app web pages.** Cookies and site storage from the payment gateway and VIT Bhopal's other sites opened inside the app are now deleted along with your VTOP session.
- **Your session is never stored unencrypted.** If the phone's encrypted storage can't be opened, the app resets it once and tries again; if it still can't, your session is kept only in memory (you sign in again after closing the app) instead of being written down unencrypted. Session copies left in unencrypted storage by earlier versions are deleted.
- **System Status checks in the background every 30 minutes** (was 15), easier on the battery and on VTOP.
- **TalkBack:** the Login Issue category is announced as a drop-down list with its current choice; a checkbox field and its label read as one checkbox; Spot-light links on Home and the modules in Menu are announced as buttons ("double-tap to open").
- **Large font sizes:** small buttons (such as Day-wise and All details) now grow with the system font size instead of cutting off their labels.
- **Cards slide to their new places when you rotate or resize the window** (only then; when a card opens or closes, the cards below still follow it exactly).
- **Day-wise:** swiping down right after swiping up now closes the sheet as expected.
- **Marks:** more room between the progress bar and the first assessment.
- Layouts follow the app's own window (split screen, free-form windows, foldables) instead of the whole screen's size.
- Updated libraries: Compose BOM 2026.06.01, Material 3 1.5.0-alpha18, Activity 1.13, Navigation 2.9.8, Lifecycle 2.10, Core 1.18, Splash screen 1.2, WorkManager 2.12, OkHttp 5.4, kotlinx.serialization 1.11, coroutines 1.11, Haze 1.7.2; Gradle 8.14.6.
- Tidier resources: two unused ones removed and the launcher-icon folders merged.
- Release-signed APK: `VTOP-Native-V13-release.apk`, version `13.0-release`, shown in the app as "Version: V13-release".

## V12.6-release — 2026-11-01
Revision: details that open in one piece, and a Day-wise sheet that never closes on a swipe up.
- **"All details" opens and closes in one smooth piece.** Before, the card's edge followed its opening details with a second, slower animation, and the cards below trailed behind too, so the Hide details / Day-wise buttons ran ahead and briefly slid over the next card. Now the details, the card's edge, its buttons and the cards below all move together. The same applies everywhere something opens inside a card (profile sections, Course details on Marks, curriculum courses, Menu groups) and to the sign-in page's messages.
- **A quick swipe up on Day-wise opens it fully, every time.** A fast swipe up, especially right after tapping Day-wise while the sheet was still sliding in, could send the sheet back down and close it. Now any swipe up on the sheet, however quick, ends with the whole list showing (then it scrolls); swiping down still goes back to half and then closes it, and tapping outside it or Back still closes it.
- Release-signed APK: `VTOP-Native-V12.6-release.apk`, version `12.6-release`, shown in the app as "Version: V12.6-release".

## V12.5-release — 2026-11-01
Revision: tidier attendance and marks cards, and a dependable Day-wise sheet.
- **More room above "All details" and "Course details".** The details toggles on Attendance, Marks (Course details) and every other card with one sit a little apart from the chips or marks above them, instead of right underneath.
- **Day-wise stays at the bottom right.** On each attendance card, "All details" and "Day-wise" now share one row at the bottom of the card, at the same height. Opening the details unfolds them above that row, so Day-wise no longer jumps to the middle of the card.
- **The Day-wise sheet behaves the same way every time.** It always opens half-way (before, it could open half-way, fully or shut itself, depending on how fast VTOP answered). Swipe up anywhere on it to see the whole list, then scroll it; swipe down to go back to half, and down again to close. Tapping above the sheet, or Back, closes it too.
- Release-signed APK: `VTOP-Native-V12.5-release.apk`, version `12.5-release`, shown in the app as "Version: V12.5-release".

## V12.4-release — 2026-11-01
Revision: instant Forgot Password and Forgot LoginId, and a new Settings order.
- **Forgot Password and Forgot LoginId open instantly.** VTOP's first step (its title, the username or registration-number field, the captcha box, Submit and Back to login) is on screen the moment you tap, as fast as Login Issue, instead of an empty box waiting for VTOP. Only the captcha picture and Submit show a spinner until VTOP answers (usually a fraction of a second); you can start typing straight away, and what you type stays when VTOP's form takes its place. The page rises in like the sign-in form, and each new step VTOP sends (such as the OTP step) slides in the way the sign-in page's own OTP step does; a reply on the same step (like "Invalid Captcha") just updates the card in place.
- **Settings in a new order:** Refresh, Appearance, App updates, System status, Feedback & bug reports, Crash reports, then (when signed in) Offline copies, and VTOP Native. The same everywhere Settings opens: Menu and the sign-in page.
- Release-signed APK: `VTOP-Native-V12.4-release.apk`, version `12.4-release`, shown in the app as "Version: V12.4-release".

## V12.3-release — 2026-11-01
Revision: snappier animations, tap a tab to go back to the top, and sign-in help polish.
- **Tap the tab you're on to go back to the top.** Tapping the tab that's already showing in the bottom bar (or side rail), whether Home, Time Table, Attendance, Marks or Menu, now scrolls that page smoothly back to the top. Menu works like the others: one tap instead of a double-tap. A quick double-tap on Home, Time Table, Attendance or Marks still reloads that page from VTOP.
- **Snappy, smooth expand and collapse everywhere.** Opening and closing sections (the profile's groups, "All details", curriculum courses, Menu's module groups and messages on the sign-in page) now use one quick, bounce-free motion: the box and its content move together, so the content no longer vanishes while the box is still slowly closing. Cards also resize quickly instead of trailing behind their content.
- **Sign-in help, smoother and consistent with the rest of the app.** Forgot Password and Forgot LoginId no longer fade the whole box on every step or push it down with a progress bar: the card stays put and resizes quickly as VTOP's next step arrives, VTOP's progress shows as a wavy strip under the top bar (as on every module page), and the button you tapped shows the spinner. On tablets, foldables and in landscape, all three help pages keep a readable width, centred like the sign-in form.
- **"-- Select Category --" in Login Issue.** The category list starts with VTOP's own "-- Select Category --" entry, so a chosen category can be cleared again without leaving the page.
- **Forgot LoginId asks for your Registration Number.** Its field reads "Enter your Registration Number" (VTOP's page also mentions employee IDs, but the app is for students). Only the wording changed; the same field goes to VTOP.
- Release-signed APK: `VTOP-Native-V12.3-release.apk`, version `12.3-release`, shown in the app as "Version: V12.3-release".

## V12.2-release — 2026-11-01
Revision: VTOP's sign-in help, natively, and Reload / Desktop site for in-app web pages.
- **Forgot Password, Forgot LoginId and Login Issue.** The three links under VTOP's own sign-in form are now under the app's **Sign in** button too, as native pages that work with the official VTOP backend:
  - **Forgot Password:** your VTOP username and VTOP's captcha (the sum to calculate), then each next step exactly as VTOP sends it (the OTP to verify or resend, then your new password), until VTOP confirms the change.
  - **Forgot LoginId:** your employee ID or register number and the captcha, then VTOP's OTP step, until VTOP shows your login ID.
  - **Login Issue:** VTOP's ticket form with the same fields and rules: VTOP User ID, official email address (name@vitbhopal.ac.in only), category (Login, Password, OTP, Captcha, Account or Other issue), a description of up to 5,000 characters, and a screenshot (JPG, JPEG or PNG, up to 5 MB; other picture formats are converted for you). After sending, the page shows VTOP's ticket number; support replies by email.
  - Every page has **Back to login** (and Back) to return to the sign-in page, which then shows a fresh captcha. VTOP's "Go to Home Page" link isn't there, as it only leads to VTOP's own home page. If VTOP's sign-in session runs out midway, the page starts again by itself and says so.
- **Reload and Desktop site on every in-app web page.** Pages from other sites that open inside the app (the fee payment gateway, Spot-light links) have a **Reload** button and a ⋮ menu with **Desktop site**, like a browser. Desktop site lays pages out at a desktop width, zoomed out to fit, and is one setting for all of them, remembered. On a site's start page, Reload (and switching Desktop site) opens it afresh, because VIT's web apps (like the TEE feedback forms) show a "Multiple Tabs" page when their start page is loaded twice in one session. A page that was opened by sending a form (such as the payment gateway) asks before reloading, because reloading would send the form again.
- Release-signed APK: `VTOP-Native-V12.2-release.apk`, version `12.2-release`, shown in the app as "Version: V12.2-release".

## V12.1-release — 2026-11-01
Revision: reopening after updates, smoother theme changes, Spot-light pages and a sturdier Refresh.
- **The app reopens by itself after an in-app update, on every Android version.** Android 14 and newer don't let apps open themselves from the background, so there it needs one permission: **Display over other apps**. Turn on **Reopen after updating** in Settings › App updates (or tap **Allow** in the update popup) and the app comes straight back on the new version after Android installs it. Without it, the "VTOP Native updated · Tap to open" notification brings you back as before. Android 13 and older need nothing.
- **Smooth theme changes.** Switching between System, Light and Dark, or turning wallpaper colours on or off, now fades the whole screen from the old look to the new one in one smooth step. Before, every colour on every screen was animated separately, which made the change stutter and show blocky patches.
- **Spot-light pages open in the app.** Notices that link to VIT Bhopal's other sites, such as the Fall Semester TEE feedback forms on apps.vitbhopal.ac.in and dev.vitbhopal.ac.in, now open inside the app (like the fee payment page), with Back and Close to return. Notices with VTOP documents still download as before; links to other websites open in your browser.
- **Refresh in Settings is reliable and shows its work.** **Refresh now** re-reads the menu and dashboard from VTOP, then reloads every page you've opened, and checks System Status and app updates alongside (signed out: System Status and app updates). It shows a spinner and a progress bar ("3 of 8 done") while it runs, every step has a time limit so it can't get stuck, and afterwards the card says when it finished and what was refreshed, or exactly what couldn't be (no connection, VTOP not answering, a page that failed). Before, it could do nothing visible, or skip parts when another refresh was already running.
- Release-signed APK: `VTOP-Native-V12.1-release.apk`, version `12.1-release`, shown in the app as "Version: V12.1-release".

## V12-release — 2026-11-01
The native feedback page, a darker dark mode, and a note about crash reports.
- **Feedback & bug reports are fully native.** The **Feedback, bugs & feature requests** page (Menu › Updates & Feedback, and Settings) is now built into the app itself instead of opening a web page inside it, so it opens instantly, uses less memory and works like every other screen. Choose **Send feedback** (with an optional star rating), **Report a bug** (what happened, steps, what you expected, an optional screenshot that's shrunk on the phone before sending) or **Request a feature**; the app version, Android version and device model are filled in for you and can be left out, and an email address is only needed if you'd like a reply. After sending, a thank-you screen offers **Done** or **Send something else**.
- **Send works.** Tapping **Send** on the old web form could do nothing at all. The new page shows a progress indicator while sending, then either the thank-you screen or a clear message saying what went wrong (no connection, a missing summary, too many reports in an hour) so you can try again.
- **No web anti-spam check.** Cloudflare's Turnstile widget is gone. Reports are protected natively instead: the app proves it's the real app, does a fraction of a second of work on the phone for each report (cheap for one report, costly for spam in bulk), and the portal limits how many reports can be sent in an hour.
- **A darker dark mode.** Dark mode now uses deeper shades of the "basic steel" palette (#b8bddf, #9996b2, #727392, #515287, #313049) on a near-black, barely-there gradient, the same on every screen: the sign-in page, every page after signing in, Settings, the feedback page, popups and the launch screen. Cards sit slightly lighter than the background so they stand out. Light mode is unchanged.
- **A note from the developer in Crash reports.** Settings › Crash reports now carries a short message from Shanzal, the app's developer, asking you to opt in to crash reports, which help find and fix unexpected bugs, errors and crashes much faster. The switch stays off unless you turn it on, and no user or VTOP data or cookies are ever collected, only app-related data.
- Release-signed APK: `VTOP-Native-V12-release.apk`, version `12.0-release`, shown in the app as "Version: V12-release". Older versions' web feedback form is retired; update to V12 to send feedback.

## V11.3-release — 2026-11-01
Revision: feedback, bug reports and opt-in crash reports.
- **Feedback & bug reports.** Menu › Updates & Feedback has a new **Feedback, bugs & feature requests** page: choose **Send feedback** (with an optional star rating), **Report a bug** (what happened, steps, what you expected, an optional screenshot) or **Request a feature**. It's VTOP Native's own web portal, opened inside the app in the app's look (the same fonts, colours, light and dark themes and motion). The app version, Android version and device model are filled in for you, and you can leave them out; an email address is only needed if you'd like a reply. Cloudflare's anti-spam check keeps bots out. Nothing from VTOP is ever sent.
- **Crash reports, only if you turn them on.** Settings has a new **Crash reports** switch, off by default. No user/VTOP data or cookies are collected; only app crash/bug/error data is collected, for automated fixes of future bugs and errors: the app version, Android version, device model and where in the app's own code it crashed (never error messages, which could quote a page). A report waits on the phone and is sent the next time you open the app; turning the switch off deletes any that haven't been sent.
- **Privacy:** besides VIT Bhopal's servers and GitHub (for updates), the app now talks to its own feedback portal, only when you send something or (with the switch on) a crash report.
- Release-signed APK: `VTOP-Native-V11.3-release.apk`, version `11.3-release`, shown in the app as "Version: V11.3-release".

## V11.2-release — 2026-11-01
Revision: update notifications.
- **"Update available" notification.** The app also checks for a new version in the background (every 12 hours, when there's a connection), so you hear about an update even if you don't open the app. Each new version gets one notification, "Update available: V… · Tap to see what's new and install it"; tapping it opens the app straight to the update popup. Opening the app still checks every time and shows the popup itself.
- **"Later" sits at the bottom left** of the update popup, apart from **View on GitHub** and **Download & install** on the right.
- Release-signed APK: `VTOP-Native-V11.2-release.apk`, version `11.2-release`, shown in the app as "Version: V11.2-release".

## V11.1-release — 2026-11-01
Revision: updater and sign-in page tweaks.
- **Back into the app after an in-app update.** Android closes an app to replace it. On Android 13 and older, VTOP Native now opens again by itself once the new version is installed. Android 14 and newer don't let apps open themselves from the background, so there a "VTOP Native updated · Tap to open" notification appears the moment the update finishes; one tap reopens the app (and the notification goes away once it's open). Either way, what's new is shown first.
- **"Later" sits at the bottom right** of the update popup, after **View on GitHub** and **Download & install**.
- **System Status left the sign-in page.** It's in Settings (the button at the top right of the sign-in page, and Menu › Settings), so the sign-in page ends with the app's own footer.
- Release-signed APK: `VTOP-Native-V11.1-release.apk`, version `11.1-release`, shown in the app as "Version: V11.1-release".

## V11-release — 2026-11-01
The first stable release: in-app updates, a Settings page, and a new dark mode.
- **In-app updates.** Every time the app starts, it checks the app's GitHub releases for a newer version. If there is one, a popup shows what's new (features, fixes, changes) with **Download & install** and **View on GitHub**; it comes back on every launch until you update. The download is checked before anything is installed (its SHA-256 checksum, that it's VTOP Native, that it's newer, and that it's signed with the app's own release key), then Android's installer asks you to confirm. The first time, Android asks you to allow VTOP Native to install apps.
- **"What's new" after an update.** The first time you open the app after updating, a popup shows that version's changes, once, with **Continue**. It's also available any time from Settings and Menu.
- **Settings.** A new Settings page, in Menu (App › Settings) and on the sign-in page, where its button replaces the light/dark toggle: Theme (System, Light, Dark) and wallpaper colours, app updates (installed version, Check for updates, What's new, release pages), System Status and outage notifications, a Refresh button (signed in: the menu, dashboard and every page you've opened; signed out: System Status and updates), offline copies (how much space they use, and Clear), and About (version, privacy, licences). It has nothing to do with student or VTOP data.
- **Updates & Feedback in Menu.** A new section with the installed version, Check for updates, What's new and the release pages. Theme and outage notifications moved from Menu to Settings; Menu's App card now has Settings, System status, Login history and Sign out.
- **Dark mode's new look.** In dark mode, every screen and the sign-in page now sit on the same steel gradient ("basic steel": deep #313049 at the top lightening towards #515287, with soft #727392 and #9996b2 light), which the frosted bars show through. Light mode is unchanged.
- Everything new adapts to the screen: Settings cards flow into columns on tablets, foldables and in landscape, and the update popups fit any width and height (their notes scroll, their buttons wrap).
- **Privacy:** besides VIT Bhopal's servers, the app now contacts GitHub (`api.github.com`, and GitHub's download servers when you update) to check for and download updates. Nothing about you or your VTOP account is sent.
- Version `11.0-release`, shown in the app as "Version: V11-release". From V10.2-beta, install this version manually once; later versions install from inside the app.

## V10.2-beta — 2026-10-29
Revision: System Status bug fix.
- **No more false "Degraded" or "Major outage" when your own connection drops.** Before, any check that couldn't reach VTOP (internet off, airplane mode, weak signal, switching networks) was recorded as VTOP being down, and a reply slowed by a weak signal was recorded as VTOP being slow. Now System Status only records VTOP's own condition:
  - With no working internet, VTOP isn't checked at all; the page keeps the last results and says you're offline.
  - When VTOP doesn't answer, or answers slowly, the app checks your connection against VIT Bhopal's main website (a separate server). If that's unreachable or slow too, the problem is your connection: parts of VTOP that didn't answer aren't counted as down, slow replies aren't counted as degraded, and the page says so. If your connection is fine, VTOP really is down or slow, and it's recorded as before (with the usual notifications).
  - VTOP answering with an error is always counted, whatever your connection.
  - The login check no longer reports "No login token issued" as an outage when the landing page simply didn't answer, and an expired sign-in no longer counts as a Student Data Backend outage.
- **History cleaned up**: outages recorded by earlier versions only because the phone had no internet (failed name lookups) are removed from the 30-day bars and the incident list.
- Release-signed APK: `VTOP-Native-V10.2-beta.apk`, version `10.2-beta`, shown in the app as "Version: V10.2-beta".

## V10.1-beta — 2026-10-29
Revision: UI/UX tweaks.
- **Double-tap Menu to go back to the top.** Double-tapping the Menu tab now scrolls the module list straight back to the top from wherever you are (it no longer re-reads the sidebar). The other tabs still reload their page on a double-tap; a single tap never scrolls or reloads.
- **Cleaner sign-in form.** The box around the sign-in fields is gone: the fields sit straight on the page and are borderless, softly tinted from the theme so they blend into dark and light mode alike (the captcha panel matches). The OTP field follows the same style.
- **No more coloured strip on top of cards.** The thin accent line along the top of every card (dashboard widgets, Attendance, Exam Schedule, Spot-light, System Status and its incidents) is removed throughout the app. Each card's state still shows where it did before: attendance in its ring, exam countdowns and status in their pills.
- Release-signed APK: `VTOP-Native-V10.1-beta.apk`, version `10.1-beta`, shown in the app as "Version: V10.1-beta".

## V10-beta — 2026-10-29
Major version: V8's look back, and double-tap to reload.
- **Light and dark mode look as they did in V8.** V9's blue, green, aqua and indigo-violet gradients behind every screen are removed: screens use the theme's plain background again, and the sign-in page has V8's soft drifting blobs of the theme's own colours behind its frosted card. Frosted bars, the login glass and all motion are unchanged.
- **Double-tap a tab to reload its page.** Tapping the same tab in the bottom bar (or the slim landscape bar, or the tablet side rail) twice in quick succession reloads that page from VTOP, with a light haptic tick: Time Table, Attendance and Marks fetch their current semester again, Home reloads everything on it (dashboard widgets, photo, sections), and Menu re-reads the portal's sidebar. A single tap still just opens the tab; double-tapping a tab you're not on opens it and reloads it.
- Version stays stage-suffixed: `10.0-beta`, shown in the app as "Version: V10-beta".
- **Release signing**: the V8-beta, V9-beta and V10-beta APKs are now signed with the app's own release key (certificate SHA-256 `70:09:39:69:C0:6F:73:12:B7:5B:A1:E6:3C:D0:54:42:CB:EE:9D:97:30:F6:4F:AF:A9:44:52:E5:88:41:41:10`) instead of the local test (debug) key, and were replaced on GitHub. Their contents are unchanged. Android only updates an app with an APK signed by the same key, so a test-key install (any alpha, or a beta downloaded before this change) must be uninstalled once before installing a release-signed APK; from then on, updates install normally.

## V9-beta — 2026-10-28
Major version: colour behind the glass, everywhere.
- **Blue, green, aqua and indigo-violet gradients** now drift slowly behind every screen (Home, the tabs, Menu, every VTOP module, System status) and the sign-in page, in dark and light mode alike: deeper and richer in dark mode, lighter in light mode so text on the background stays readable. The frosted top and bottom bars, the sign-in card and toggle, and the blur behind sheets and dialogs all show them through the glass.
- One shared drift drives every screen, so the colours carry on where they were when you change screens instead of jumping back to the start; only the backdrop's drawing updates each frame. When the phone's animations are turned off (Developer options › Animator duration scale off), the gradients stay still.
- The sign-in page's backdrop (V8: blobs of the theme's own colours) now uses the same gradients as the rest of the app.
- **Stage in the version**: folders and APKs are now named with their stage (V0–V7 `-alpha`, V8 onward `-beta`). From this build the app itself carries it too: version name `9.0-beta`, and the version chip on the sign-in page and Menu reads "Version: V9-beta". It's set by `appStage` in `app/build.gradle.kts`, next to `appVersion` and `appRevision`, so every future version gets its suffix.

## V8-beta — 2026-10-28
Major version (bug fixes): landscape layout and the Profile page jumping by itself.
- **Profile no longer scrolls up and down by itself in landscape.** VTOP's profile is one big card holding everything; in landscape it sat in the left column of a two-column grid beside an empty one, and the grid kept re-placing it, jumping back and forth with no touch. The card is now opened up: the photo, name and key details form an intro card across the width (photo beside the details when there's room), and Personal, Educational, Family, Proctor and Hostel information flow into two columns. Any page whose only card would sit beside an empty column now gives it the full width (VTOP modules and the generic page layout alike).
- **Landscape top bar**: one row, 8 dp shorter, with "Session Timer:" and its chip inline just before the refresh / sign-out buttons, on every screen (portrait keeps the line under the title).
- **Landscape bottom bar**: a slim bar (64 dp instead of 80) with each icon beside its label, items grouped in the middle on wide screens and spread evenly on narrower ones; landscape phones also use the phone side margin instead of the tablet one.
- **Rotation keeps your place**: rotating or resizing no longer rebuilds the app, so an open VTOP page (and its in-page view), a sheet or the payment gateway page stays exactly as it was instead of reloading or closing.
- Content and the top bar stay clear of a camera cutout or side navigation buttons in landscape.
- **Sign-in page**: a light/dark toggle at the top right (Menu › Appearance still offers "follow the system"); in landscape the brand and the form sit side by side, each scrolling on its own.
- **Sign-in page glass and motion** (portrait and landscape): soft blobs of the theme's colours drift slowly behind the page; the form sits on a frosted glass card that blurs them, and the toggle on a small frosted disc (real blur on Android 12+, a translucent tint below). The logo, form, links and footer rise in one after another; a new captcha fades in over the old one; errors slide in and out; the Sign in label cross-fades to a spinner while VTOP answers; the OTP step slides in; the card resizes smoothly. Only the backdrop's drawing updates each frame, so the page isn't rebuilt while it drifts.
- *Fix (same V8):* the toggle floated over the page, so in landscape the fields scrolled underneath it. It now has its own row above the form (the form scrolls below it, never under it); in portrait it sits at the top of the page and scrolls away with it.
- **Stat tiles**: the label now sits at the bottom of the tile, so a one-line label lines up with the last line of two-line labels beside it; tiles stay the same height everywhere.
- **Full time table grid**: Week grid shows VTOP's whole slot table, every period including the lunch break, every slot named (free ones dimmed), registered classes highlighted with course, type and venue, today's row marked, and separate Theory/Lab tables when VTOP has both. Test: `*TimetableGridTest*`.

## V7-alpha — 2026-10-28
Major version (bug fixes): Back navigation and Online Payments › Pay Now.
- **Back returns to the previous screen, everywhere.** Tabs used to reset the history to Home (e.g. Menu → Time Table → Back went to Home); now every screen opens on top of the one it came from, for the Back button and gesture alike. Inside VTOP modules, Back also undoes views the portal swaps in place (details replacing a list, results replacing a form) before leaving the module.
- **Pay Now opens the payment gateway.** VTOP's response submits a form to the gateway (apps.vitbhopal.ac.in/webapi/webapi/finance/vtopPaymentProcess) and then reloads the portal's dashboard; the app showed that dashboard instead. The gateway now opens in an in-app web page with VTOP's form data (the one place a web page is used), UPI/Paytm/bank-app links open their apps, and you stay on the Payments module.
- **Session timer** moved from the title bar to its own "Session Timer:" line under the title, so the Home header (seal, name, refresh, sign-out) is no longer squeezed.
- **Sign-in page footer**: "VTOP Native", "An unofficial, fully native, Android VTOP client for VIT Bhopal Students.", "(vtop.vitbhopal.ac.in)" and a "Version: V7 · Build: DDMMYYYY" chip (the build date is stamped at build time). The **Menu footer** is the same, with "Signed in as <name> (<registration number>)" above the chip.
- **Frosted glass UI**: the top bar (with the session line) and the bottom navigation bar are frosted glass that content scrolls beneath (real backdrop blur on Android 12+, a translucent tint below); a hairline edge fades in once content is under the bar; screens blur behind sheets, dialogs and the payment page.
- **Smoother, consistent motion**: theme and wallpaper-colour switches fade every colour across; the session timer's seconds roll like a counter and its colour eases to red near the end; the payment page rises in and sinks away; pull-to-refresh and the loading strip sit just under the frosted bar; predictive Back (Android 14+) previews the previous screen.
- **Pay Now, found with the trace:** VTOP answers with a "Merchant Check Out Page" whose form `f1` is submitted by `document.f1.submit()`; the engine didn't support forms by name on `document` (or `document.forms['name']`), so the hand-over silently stopped. Both now work.
- **Equal tile sizes everywhere**: stat tiles (CGPA and credits, attendance, grades, curriculum, time table) all keep room for a two-line label, so tiles side by side — and across screens — are the same height (widths were already equal).
- **Payments › Check Status**: an empty Transaction Details table now lists its columns one per line instead of one run-on line, and the sheet no longer repeats its "TRANSACTION DETAILS" title. Applies to every empty VTOP table with three or more columns.
- In-app web page: if its renderer process dies (low memory), the page closes with a message instead of taking the app down.
- Payment hand-over made sturdier: gateway links are never fetched in the background first (they can be single-use), and hand-over pages that move on via `<body onload>`, `window.onload` or a meta refresh are followed too. Debug builds log module traffic (logcat tag `VtopTrace`) for diagnosing pages.

## V6-alpha — 2026-10-28
Major version (bug fixes): APAAR ID viewing, stuck refreshing / sign-out, plus the requested additions.
- **APAAR ID: "View" now opens your uploaded APAAR PDF.** VTOP was returning the file, but the "Saved · Open" prompt was cancelled the moment it appeared, so nothing seemed to happen. Files VTOP serves for viewing (inline PDFs and images) now open straight in the phone's viewer, with a *Save* option; downloads still go to Downloads/VTOP with an *Open* prompt (this also fixes the prompt for every other module).
- **Never stuck refreshing; sign out always works.** Sign out is instant from Home and Menu (VTOP is told in the background). Requests have a 90-second limit, and Back on a module page leaves it even while a request is still running (it used to wait behind it).
- **Session time**, as on VTOP: a countdown pill on every signed-in screen, restarted by every request VTOP answers; at zero the app signs out for inactivity like the portal.
- **Login**: "Remember password on this device" removed; registration number, password and captcha are always empty after opening the app or signing out (credentials saved by older versions are wiped on update).
- **"made by shanxal"** mark at the bottom centre of the Login, Home and Menu pages (vector, follows the theme).
- **Spot-light** reads notices from wherever VTOP adds them (side-panel categories including new ones, the dashboard block, other lists), with links and VTOP documents; shown near the top of Home, hidden when empty.
- **Contact Us** laid out like VTOP: centred title, card with a coloured header bar, centred body.
- **Profile**: student name centred, large and bold under the photo; the sub-headings inside sections (Current/Permanent Address, School/College Address, Father/Mother Details) now appear as centred bands in a different colour.
- **Credentials and all module pages**: links stay inside their sentence (no stray "." after "Click here", e-mail links no longer jump to the end), bold words are kept, no extra space before punctuation ("per user."), line breaks kept; mailto and bare e-mail links open the mail app.
- Grammar and punctuation pass over the app's own messages; menu label "AAPAR ID Upload" shown as "APAAR ID Upload"; readable "Can't reach VTOP" errors on the login page.
- **Splash and icon**: the seal now sits on a white rounded square (clear on the dark splash) and is rendered from a 1280 px source (no more pixelation); the launcher icon is slightly smaller so no launcher shape crops it.

## V5-alpha — 2026-10-28
Major version (bug fix): sign-in reliability.
- **Fixed "Login failed" with a correct captcha and "Captcha unavailable".** VTOP randomly gives each visit either its image captcha or Google's invisible reCAPTCHA; the reCAPTCHA can't load (VTOP's own security policy blocks it) and that session rejects every typed captcha. The app now recognises those pages and silently restarts the handshake until VTOP serves an image captcha, for the first load, the refresh button and the retry after a failed attempt. It never submits a typed captcha to a reCAPTCHA session.
- Sign in stays disabled until a real captcha image is shown; the empty captcha box says to tap refresh.
- Captcha and page images now decode with `java.util.Base64` (works on-device and in tests).

## V4.1-alpha — 2026-10-28
Revision (UI/UX): branding, fonts, spacing and table styling. App ID unchanged (`dev.shanxal.vtop`), so it upgrades V4 in place.
- Renamed to **VTOP Native**, with "(VIT Bhopal Campus)" under the name on the login and dashboard pages.
- **VIT seal** as the app icon everywhere (launcher, round, themed/monochrome, notification, splash) and on the dashboard header and navigation rail; **VIT Bhopal logo** on the login page.
- Intel One Mono removed; **JetBrains Mono** now covers numbers, codes and tables.
- Text formatting: "LABEL: value" blocks (e.g. Profile's register number / email / programme / school) now show as separate rows instead of one run-on paragraph; bold VTOP text stays bold; comfortable line heights for body and label text; consistent medium spacing.
- **Tables**: boxed cells where VTOP uses bordered tables — the timetable week grid (with class cells highlighted, like VTOP's grid), curriculum, CGPA details and bordered tables in every module; column widths follow the longest line so grids stay even.
- Login form: the register-number hint no longer leaves an empty gap between fields.

## V4-alpha — 2026-10-28
Major version: the app is now fully native — no web view anywhere.
- **Native page engine** replaces the in-app portal view: every VTOP module's page is parsed, its scripts run in a built-in JavaScript-subset interpreter, all requests go from Kotlin to the VTOP backend, and everything is drawn with Compose — forms (incl. date pickers and file uploads), tables, images, buttons, dialogs, modals, downloads and in-page navigation. Tested against all 66 modules of a live account.
- **All data shown**: images on VTOP pages now appear (proctor photo, student photo, signatures, gate-pass barcodes); Profile shows every section; Login History added (Menu › System & account).
- Session cookies moved from the WebView cookie manager to the app's own encrypted store; `androidx.webkit` removed.
- Fixes: a dropped VTOP session (dashboard loads but every module returns 404) is now detected as expired instead of showing errors; pages whose path contains "login" (e.g. login history) were wrongly treated as the sign-in page.
- Home Marks card decluttered (course, score, code, slim bar); larger, consistent spacing throughout.
- VIT Bhopal only: login says so and checks the register number format (e.g. 25BCY10197).

## V3-alpha — 2026-10-28
Major version: data caching fix plus a full design-system and layout overhaul.
- **Caching (fix):** going back to a page no longer reloads it. Screen data is kept in the view model, parsed results in memory, and every VTOP response on disk (app-private, no backup, cleared on sign-out). Saved data shows instantly; it refreshes in the background only when older than 10 minutes, or on pull-to-refresh. When VTOP is unreachable the saved copy stays visible with an "Offline" note, and the app can start offline.
- **Fonts:** Cal Sans (titles/headings), Outfit (body/labels), JetBrains Mono (numbers), Intel One Mono (codes, slots, venues, tables), bundled with their OFL licences.
- **Consistency:** one set of spacing/shape tokens and shared components everywhere — top bars with an eyebrow label, section headers with an accent bar, VTOP cards, compact semester dropdown, one page loader and one inline loader, code chips and mono numbers.
- **Smaller controls:** wavy bars/rings slimmed to the text size; pills, chips, buttons, badges and icons sized to their text.
- **Animations:** page transitions, press feedback on cards, smooth expand/collapse, fade-and-rise for content, animated progress and numbers, cards gliding to new places on width changes.
- **Dark/Light/System theme switch** (Menu › Appearance); status-bar icons follow it. Header uses a softer colour in dark mode.
- **Responsive:** bottom bar on phones, side rail on tablets/foldables/laptops (bottom bar kept on short landscape phones), 1/2/3+ column adaptive grid, centred login form, tables that fill wide cards.
- System Status now re-probes the Student Data Backend once a session exists, so module-page outages show as degraded.
- Clearer messages when VTOP returns an error page (e.g. HTTP 404/5xx); acronyms like CGPA kept in widget titles.

## V2-alpha — 2026-10-28
Major version: rebuilt layout around the VTOP web app, and the app now follows portal changes on its own.
- **Home = VTOP dashboard**: student header with photo, the portal's own dashboard widgets (CGPA & credit status, current-semester course registration, proctor message, spot-light), and key sections for Attendance, Time Table, Marks, Grades, Exam Schedule and Curriculum showing their data.
- **Menu tab mirrors VTOP's sidebar**: group icons, accordion groups, nested sub-menus, search.
- **Follows portal changes**: menu and dashboard widgets are re-read on every start/resume/refresh; native screens are matched to the live menu by path then title; semester endpoints are read from each page; tables are read by column header; unparseable pages fall back to a native rendering of VTOP's page.
- New screens: Curriculum (credit split, earned vs required, full course lists, PDF download), separate Marks, Grades, Exam Schedule and Grade History screens.
- All columns VTOP serves are shown (registration/attendance dates, course option, class average, L/P/J/C credits, …) under *All details*.
- VTOP-style UI: navy palette by default (Material You optional), navy-accented cards, navy table headers, semester dropdown, week grid.
- Fixes: tapping "All VTOP modules" on Home crashed the app (route didn't exist); marks showed Class Average as the Remark; exam schedule could pick the wrong table; pull-to-refresh and loading indicators sat behind the top bar; captcha image was cropped; timetable opened on an empty day on Sundays; "-" placeholders shown as values; long text overflowing pills/rows; status metrics overflowing on narrow screens; a failed refresh replaced loaded data with an error; the day-wise attendance sheet couldn't scroll, hiding older entries; narrow table columns wrapped mid-word.
- Portal view: plain download forms (e.g. "Download Curriculum as PDF") now save natively too.

## V1-alpha — 2026-10-27
Major version: the app ID changed, so V1 installs as a separate app alongside V0 rather than upgrading it (uninstall V0 if you don't want both).
- App ID and Kotlin package renamed `com.vitbnative.vtop` → `dev.shanxal.vtop`.
- Fixed downloads in the portal view. VTOP's `window.open` downloads, hidden-form POST downloads (`PostDownload.js`) and `blob:` links are now saved through a native downloader that uses the signed-in session. Files land in Downloads/VTOP with an *Open* action; an expired session prompts you to sign in again.
- External links (e.g. payment gateways) open in the system browser.

## V0-alpha — 2026-10-27
- First release: native Kotlin/Compose app with Material 3 Expressive, running against the official VTOP backend.
- Login with the official captcha (+ OTP step if VTOP asks for one); session shared between the native screens and the portal view.
- Native screens: Home dashboard, Timetable, Attendance (+ detail), Exam schedule, Marks, Grades, Grade history/CGPA, Profile, read-only info modules.
- Every other VTOP module (all ~67 sidebar entries) reachable through the in-app portal view.
- New System Status page: component health, 30-day uptime bars, uptime %, latency, incidents, outage notifications.
