**Status: open decision.** Nobody has decided yet which images may appear in published minutes and posts. Until then an image linked from another website is kept, and a reader's browser loads it from that website. That website then sees the reader's IP address and browser.

This page explains the choice. It does not recommend an option, because the question is what editors may publish.

## How it works today

Checked against the code on 2026-12-08.

- **The public portal serves no images of its own.** It has no upload or media route. The only page that shows stored formatted text is a single published set of minutes (`/protokolle/[id]`).
- **Pictures inside converted documents are lost.** Collabora turns a document into HTML plus separate image files. Only the HTML is kept, so those pictures would show as broken.
- **Only a full web address works.** The [sanitiser](https://github.com/Hello-N00del/gremion/blob/main/gremion-ui/src/lib/server/security/html-sanitize.ts) removes scripts and embedded `data:` images but keeps `https:` image addresses.
- **The browser rules allow it too.** The content security policy permits images from any `https:` address.
- **The news editor already produces no images.** Its [allowlist](https://github.com/Hello-N00del/gremion/blob/main/modules/content/app/lib/components/news/RichTextComposer.svelte) has no image tag.

## The options

| | A: no images | B: own images only | C: approved websites only |
|---|---|---|---|
| Portal | text only | images work | images from approved sites work |
| E-mail | text only | needs extra work, see below | works |
| Reader privacy | nothing is sent elsewhere | nothing is sent elsewhere on the portal | approved sites see the reader |
| Effort | small | large: storage, a serving route, rules per customer | medium: a setting per customer and someone to maintain the list |
| Drawback | editors need a message explaining why a picture disappeared | existing content needs a decision | weakest privacy of the three |

**Why e-mail matters.** Posts sent by e-mail go through the same sanitiser. A mail program can only load an image from a full public web address, so option B needs an extra step that rewrites image addresses when a mail is sent. Loading any remote image in a mail also tells its host when the mail was opened.

## Places that have to change together

Whichever option is chosen, the same image rule has to be set in all of these:

1. the public portal's header: [gremion-public/src/hooks.server.ts](https://github.com/Hello-N00del/gremion/blob/main/gremion-public/src/hooks.server.ts)
2. the web app's page policy: [gremion-ui/svelte.config.js](https://github.com/Hello-N00del/gremion/blob/main/gremion-ui/svelte.config.js)
3. the web app's header for other HTML responses: [gremion-ui/src/hooks.server.ts](https://github.com/Hello-N00del/gremion/blob/main/gremion-ui/src/hooks.server.ts)
4. the development edge rule, which replaces the app's header where it is attached: [dev-csp.yaml](https://github.com/Hello-N00del/gremion/blob/main/docker/traefik/dynamic/dev-csp.yaml)

The two sanitisers change with them: the one linked above and [the portal's](https://github.com/Hello-N00del/gremion/blob/main/gremion-public/src/lib/sanitize.ts). Options B and C also need the news editor's allowlist widened.

The portal's tests leave the image rule out on purpose, so they do not decide this by accident.
