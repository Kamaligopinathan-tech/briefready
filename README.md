# BriefReady

Turns a vague client project request into a reviewed brief.

Paste a client message, and BriefReady shows:
- **Confirmed** requirements (with the client's exact words)
- **Unclear** wording such as "modern", "simple", "quickly" or "ASAP"
- **Missing** decisions such as page count, features, content provider, deadline, budget, design reference and definition of done
- A **deliverables checklist**, **client questions** you can copy, and an **editable brief** with "To be confirmed" for unknown fields

Team: Deadline Dodgers (CodeOfDuty Hackathon, Round 2)

## Live demo

No sign-in is needed. Open `index.html` in any browser, or use the deployed link in the submission form.

## How to use

1. Paste a client request into the box.
2. Press **Review request** (or **Load sample** to try an example).
3. Read the review, check the highlighted original text, and copy the questions.
4. Edit the brief if needed, then press **Copy brief**.

## How it works (version 1)

- Sentences are split from the pasted text, and each sentence keeps its exact position in the original.
- A sentence with a vague word becomes **Unclear**. A sentence with a requirement word such as build, should, need, will or provide becomes **Confirmed**.
- Each item's quote is checked against the original text. Any quote that cannot be found is moved to Unclear.
- Seven standard decisions are checked against the whole request with rule-based patterns. Any decision with no match is **Missing**, and each Missing item gets a client question.
- Everything runs in the browser. No text is sent to a server, and no API key is used.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript in one file)
- `README.md`: this file

## Known limitations (version 1)

- The rules are simple keyword and pattern checks. They can miss requirements written in unusual ways, and they can flag a sentence that is not really a requirement.
- Quote verification is an exact text check. It protects against invented quotes, but the sentence splitter can still mark a sentence as confirmed when only part of it is a requirement.
- Only English patterns are checked. Tamil and mixed-language requests are not supported yet.
- A decision is marked as "mentioned" if its keyword appears anywhere, even if the sentence is vague.
- The app does not store anything. Closing the tab clears the work.

## Planned for Round 3

1. AI extraction through the Claude API (server-side key), with the rule-based checks kept as a fallback.
2. Export of the brief as a PDF.
3. A shareable client link where the client answers the open questions.

## Accessibility

- Colour is never the only signal: each item also has a text label (Confirmed, Unclear, Missing).
- All controls are real buttons with visible focus outlines and keyboard support.
- Full accessibility testing with a screen reader is planned for Round 3.

## Deploy (GitHub Pages)

1. Create a public repository and upload `index.html` and `README.md`.
2. Go to **Settings > Pages**, choose the `main` branch and the `/ (root)` folder, then save.
3. Open the Pages link in a private window to check that it works without sign-in.

## Privacy

Client messages are processed only in the browser. Remove names, phone numbers and company details before pasting if you do not need them.

## Licence

Academic project for CodeOfDuty Hackathon. Built by Deadline Dodgers.
