# CLAUDE.md: wardwise-voices (public: the recorded note voices)

- Served by GitHub Pages: https://emalyris.github.io/wardwise-voices/index.json. The site's "Listen to this note" player reads it.
- **Do not edit by hand.** Everything here is made by `Emalyris/wardwise-explainers` (`voices/`, "Record note voices").
  To add or fix a voice, work in wardwise-explainers and publish from there.
- This repo is PUBLIC: never put notes text, student data, tokens or anything private here.

## Rules for every WardWise project (the owner's standing rules)

- The owner is Ategeka Emmanuel Irumba (Uganda), WardWise (wardwiseug.com) and AtexLabs. Explain simply, for a smart
  12-year-old. Don't ask him what to do next: take the most reasonable reading and say which one you took.
- End every delivery with two lists: **Checked here** and **NOT checked here**. Never say something works if you only wrote it.
- Versions are x.y.z (small change = z or y). Put more detail in the README/CHANGELOG than in the chat reply.
- Git: `git pull --rebase` before every push. **Never** `git push --force`. Commit messages end with:
  ```
  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01UwDQEksRve9oyH1uREsvq1
  ```
- Secrets: tokens and keys live only in GitHub secrets, Netlify environment variables or Colab Secrets. Never write one in
  a file, a notebook output or a chat. Never ask the owner to paste a key. Never repeat a token you see.
- Medicine: never invent facts or doses. Doses come from the Uganda Clinical Guidelines 2023.
- Never post to TikTok, Instagram, Facebook or WhatsApp: the owner posts. Fake data only in screenshots and videos.
- Things that cost money (Hugging Face Jobs, paid GPUs, app stores, GitHub minutes) need the owner's explicit yes first.
  GitHub Actions minutes ran out in Dec 2026 (video renders): don't add heavy GitHub workflows; render in a cloud session.
- His Mac (upgraded Dec 2026): Intel x86_64, **macOS Big Sur 11.7.11**, **Node 22** by default via NVM (a project may use another
  Node version through NVM). Check Big Sur + Intel support before adding a dependency or changing a version; inspect and back
  up before changing his setup; no Homebrew unless he asks. Heavy work (videos, training, app store builds) still runs in the cloud.
- Related repos (all `Emalyris/...`): `wardwise` (the website, its CLAUDE.md is the main one), `wardwise-ai-lab`
  (Magezi models), `wardwise-explainers` (videos), `wardwise-voices` (note voices), `mistra-notes` (notes kit), `notes`.
