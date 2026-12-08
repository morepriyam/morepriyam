# Priyam More

Software engineer. I build React Native apps with native Swift and Kotlin video code, and the Node.js servers they upload to.

- Software Engineering Intern at [Medical Informatics Engineering](https://www.mieweb.com/) (healthcare IT, Fort Wayne, IN), May 2025 to now
- M.S. Computer Science, Purdue University Fort Wayne, May 2026
- Open to full-time software engineering roles anywhere in the US

**Quick links:** Pulse on the [App Store](https://apps.apple.com/us/app/pulse-camera/id6748621024) and [Google Play](https://play.google.com/store/apps/details?id=com.mieweb.pulse) · [My merged PRs in Pulse](https://github.com/mieweb/pulse/pulls?q=is%3Apr+author%3Amorepriyam+is%3Amerged) · [pulse-editor](https://github.com/morepriyam/pulse-editor) · [M.S. thesis](https://doi.org/10.25394/PGS.32129356) · priyamrmore@gmail.com

## Pulse (internship work at MIE)

[mieweb/pulse](https://github.com/mieweb/pulse) is an open-source short-form video app (React Native, Expo), used inside MIE for procedural documentation. I led it from concept to production.

- Wrote a [hardware-accelerated Swift/AVFoundation module](https://github.com/mieweb/pulse-orig/pull/156) to merge and export clips on the phone.
- Built the gesture-driven segmented recorder (VisionCamera, Reanimated), which recovers from phone calls and app exits, and on-device Whisper captions with word-level timing.
- Built TUS resumable uploads to self-hosted servers that survive signal drops and app restarts, with QR pairing and capability tokens kept in the keychain.
- Automated iOS releases (signing, EAS, TestFlight) with GitHub Actions and wrote the [reusable Expo workflow](https://github.com/mieweb/actions/pull/1) in MIE's shared actions repo, so an Expo app ships to TestFlight from one workflow call.

My merged PRs: [pulse](https://github.com/mieweb/pulse/pulls?q=is%3Apr+author%3Amorepriyam+is%3Amerged) · [pulse-orig (first version)](https://github.com/mieweb/pulse-orig/pulls?q=is%3Apr+author%3Amorepriyam+is%3Amerged) · [pulsevault](https://github.com/mieweb/pulsevault/pulls?q=is%3Apr+author%3Amorepriyam+is%3Amerged) · [actions](https://github.com/mieweb/actions/pulls?q=is%3Apr+author%3Amorepriyam+is%3Amerged). Some PRs from late 2026 are under my second account, [priyamrmore](https://github.com/mieweb/pulse/pulls?q=is%3Apr+author%3Apriyamrmore+is%3Amerged).

## Write-ups worth reading

- [Why uploads crawled behind our proxy](https://github.com/mieweb/opensource-server/issues/395): I rebuilt the edge stack in Docker and found two causes. ModSecurity buffered every upload body, so interrupted uploads restarted from zero, and HTTP/2's 64 KB flow-control window capped throughput. The maintainers shipped the fix using my reproduction.
- [Back to single-PATCH uploads](https://github.com/mieweb/pulse/pull/114): why I reversed my own chunked-upload default after a 250 MB upload crawled on a phone. Each chunk cost a temp-file copy and a new background-session task, and the JavaScript loop between chunks stopped when the screen locked.
- [Upload tokens in SecureStore, resumable uploads, pairing confirmation](https://github.com/mieweb/pulse/pull/37): moves bearer tokens out of plain SQLite and stops retries from re-uploading finished parts.
- [react-native-video-trim #134](https://github.com/maitrungduc1410/react-native-video-trim/pull/134): fixes an iOS bug where rotation-tagged portrait clips were trimmed sideways, with the ffprobe output that showed the cause.

## Other work

- **[pulse-editor](https://github.com/morepriyam/pulse-editor)**: video editing for React Native and Expo in Swift (AVFoundation) and Kotlin (Media3) as a Nitro module, with no FFmpeg. It joins 20 clips in under 6 s on the phone. It replaced the FFmpeg-based editor in Pulse in October 2026 ([pulse #240](https://github.com/mieweb/pulse/pull/240)).
- **[@mieweb/pulsevault](https://www.npmjs.com/package/@mieweb/pulsevault)**: the Fastify plugin Pulse uploads to. I am its primary contributor.
- **[M.S. thesis](https://doi.org/10.25394/PGS.32129356)**: *PulseVault: A System-Design and Implementation Blueprint for Secure Institutional Procedural Knowledge Capture and Delivery*. It describes the self-hosted platform I designed and built for Pulse: resumable tus.io ingest, HLS streaming and OAuth-tokenized access over PostgreSQL, deployed with Docker on Proxmox behind NGINX.
- **[EHR Readmissions Mart](https://github.com/morepriyam/ehr-readmissions-mart)**: synthetic EHR data (Synthea) loaded into SQL Server, modeled as a Kimball star schema at one row per encounter, checked by a reconciliation script, and reported as a 30-day readmission dashboard in Metabase.
- **[Periskope Chat](https://github.com/morepriyam/periskope-app)**: as a hiring test, I rebuilt a chat product from one screenshot in 72 hours (Next.js, Supabase, Tailwind) and got the job offer. [Live demo](https://periskope.morepriyam.com).
- Other open source: [open-ds.ai](https://github.com/horner/open-ds.ai) (D-pad POV support and a compact virtual-gamepad layout for an FRC Driver Station). I also mentor FRC Team 10411 and have a merged PR in its [robot code](https://github.com/BioNanomics/wayne-rufus-10411).

## Before MIE

- Full-stack intern, Sparecode Consulting, Mumbai (2023): React, Node.js and Next.js client work; REST and GraphQL APIs for Spring Boot apps.
- Data analyst intern, Upgrad, Mumbai (2022-23): pandas and SciPy on retail sales and returns data.
- B.E. Electronics and Telecommunication, University of Mumbai, 2022.

## Stack

TypeScript, Swift, Kotlin, Python, SQL · React Native, Expo, AVFoundation, Media3 · Node.js, Fastify, Next.js · PostgreSQL, SQL Server · Docker, GitHub Actions, NGINX

## Contact

priyamrmore@gmail.com · [LinkedIn](https://www.linkedin.com/in/morepriyam)
