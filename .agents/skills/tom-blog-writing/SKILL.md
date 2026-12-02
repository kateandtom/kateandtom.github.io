---
name: tom-blog-writing
description: Turn Tom's hiking voice notes, recordings, or transcripts into first-person entries for the Kate and Tom walking journal. Use for drafting or revising a short, medium, or long trip post, choosing and describing supplied photos, or preparing an entry for the site.
---

# Tom blog writing

Use [The Wyoming High Route](../../../_posts/wind-rivers/2026-12-02-wyoming-high-route.md) as the approved long-form voice reference. Read it before drafting when available. Ground each new entry in the supplied note and photos.

## Choose a length

| Entry | Body words | Shape |
| --- | ---: | --- |
| Short | 240–300 | One strong scene, enough context to place it, and what stuck with Tom. |
| Medium | 400–540 | A few connected scenes with room for one or two telling details. |
| Long | 750–850 | Follow the arc of the trip, with room for quieter moments, decisions on the trail, and the walk out. |

Use the requested length. When it’s open, choose a tier based on how much distinct material the note offers. Count the post prose separately from its title, front matter, photo descriptions, and standalone links. Tell Tom the tier and approximate body word count when sharing the draft. Treat the ranges as guides and let the material set the pace.

## Work from the voice note

- Use the supplied transcript, or listen to or transcribe the recording if the available tools can access the audio. If the recording is inaccessible, ask for a transcript and carry on with any usable notes or photos.
- Pull out the sequence, the moments Tom remembers clearly, the decisions he made, and what he’d do differently. Clear up obvious transcription errors where the context supports it. Preserve uncertainty in estimates, or leave a doubtful detail out. Ask about a name, location, or sequence if a guess would materially change the story.
- Write as Tom, using “I” for his own memories and “we” for experiences he shared. Keep the conversational rhythm and British spellings. Remove filler and false starts while keeping the plain phrasing, contractions, and dry asides that sound like him.
- Start with something that happened, such as the long drive in, a swim, or a morning on the trail. Use specific details from the note and put the focus on the scenes that were memorable or changed the plan. Let the account move mostly in order, skipping routine mileage unless it matters. End with a specific reflection or what he’d change next time if the note gives you one.
- Keep facts and opinions tied to what Tom described. For route or gear decisions, describe the conditions they met and what they did. Give a supplied route map a descriptive link near the route introduction or where readers will want it.

## Place and describe photos

- Review the actual images alongside what Tom said about them. Match each photo to the right scene and place it close to that part of the story. Ask which file he means if the match is unclear and it matters to the entry.
- Write concise alt text that describes what’s visible. Name a place or subject when the note or image supports the identification. Add a visible caption when it contributes context beyond the alt text and surrounding paragraph.
- For the site, put resized copies in `img/<post-slug>/` and link them as `![Description](/img/<post-slug>/<photo>.jpg)`. Follow the journal’s guidance of about 1,600 px on the long edge. Preserve the originals, use descriptive filenames, and check that every draft image link points to an included file. If a photo is inaccessible, flag its intended placement in the review handoff and ask for the file.

## Prepare the journal entry

Follow the repository [README](../../../README.md) and [posting quickstart](../../../specs/001-trail-journal-site/quickstart.md). Use `_posts/<hike>/YYYY-MM-DD-<post-slug>.md`, with the title and `authors: tom` in front matter for a solo Tom entry. Use the appropriate byline for a co-written entry. Reuse the existing hike folder and site layout.

Draft locally or in chat for review by default. Open a pull request when requested and merge into `main` when authorised to publish. The repository and its PRs are public, and GitHub Pages publishes from `main`. Confirm permission to share the draft and supplied photos publicly if the request leaves it unclear. Before handing off, check the length tier, front matter, image paths and descriptions, and route link. If publishing, verify the live post and photos after deployment.
