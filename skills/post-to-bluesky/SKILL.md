---
name: post-to-bluesky
description: Publish an approved post, thread, image set or video to Bluesky through Welder with alt text and reply settings.
---

Start with `get_context` and find the Bluesky account with `list_accounts`. Welder does not generate media; you or the host do. Get media IDs through the workflow in the get-started skill: a local path, chat attachment or remote URL is not a media ID.

Bluesky takes text alone, up to 4 images or one video.

- Text: up to 300 characters. When the idea needs more, cut it or offer a thread; never let the text be cut off.
- Images: JPEG, PNG or WebP. Always offer alt text (`options.bluesky.alt_texts`, in file order), written from what is really in the picture.
- Video: MP4 of up to 3 minutes and 100 MB. The Bluesky account needs a confirmed email.

A thread: show all parts first and get one approval for all of them. Publish the first post, wait until `get_post` returns its link, then create the next one with `reply_to` set to the link of the post before it. If a part fails, stop and say which parts are live.

Use these options when the person wants them: `quote` with the link of another post, `reply_control` for who can reply, `disable_quotes`, `langs` for the language of the text, `labels` for content warnings.

Show the post before it goes live: caption, account, options and time. An explicit request to post those exact details authorizes it; ask only about missing or conflicting details. Call `validate_post` with the exact payload and resolve blocking issues before `create_post`; warnings do not block. If `validate_post` returns `outcome: "save_only"`, say the post can be saved but not posted yet, and ask whether to save it. If `create_post` returns `state: "saved_not_posted"`, say it is saved in Welder and not posted.

Keep one stable, non-secret `idempotency_key` for the same post and reuse it after a timeout. If the payload changes, validate again and use a new key. Never create a new post to retry an unclear result: ask the person to check the account first.

Use `create_post`, then `get_post`, and report the actual status with the link when there is one. Queued, processing, scheduled and saved are not published. If no public link is returned, say so; never build one from an ID.

To send the same post to other networks as well, add their accounts as targets and adapt the text with `options.<network>.caption` when `create_post` accepts it.
