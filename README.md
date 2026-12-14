# Office Game

Bored? Wanna solve a problem? Send a friend a problem as a link, get one back.
One file (`public/index.html`), no backend, no login, works on phones.

- Pick a username (saved in your browser).
- Write a problem: text, code and/or a photo. Optionally add a hint and a time limit.
- They write a solution and send it back as a link. You reply "Solved it" (certificate image: "You are Sikandar") or "Not quite" ("Bandar. Solve it again.", with your comment, next round).
- **Time limit:** starts when the link is opened. Over the limit = no certificate.

Everything lives in the link after `#`, which never reaches a server.

## Run locally
    npx http-server public -p 8788

## Deploy (Cloudflare Pages, free)
Dashboard → Workers & Pages → Create → Pages → upload the `public` folder.
Or: `npx wrangler pages deploy public --project-name office-game`
