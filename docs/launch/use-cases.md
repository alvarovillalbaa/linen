# Five profiles you can build in Linen

Start with the [offline study](index.html) for a quick layout experiment. Download the file and open it locally. Try each theme, rename the sample project and switch to the narrow view. Refresh clears your edits.

The recipes below use the full local editor described in [Development](../../README.md#development). Keep hosting disabled. All examples use material you own or can distribute. These are suggested workflows, separate from the [recorded editor checks](../results/2026/11-11/editor-attempt1.md).

## 1. A developer's portfolio for a job application

Put a short introduction above a wide project card. Add a repository link and a note describing a decision you made. Use the keyboard reorder controls to put the most relevant project first. Switch between the desktop and mobile previews.

**Check the result.** A reader should see the project name and understand your role before reaching the second project. Verify that the source link opens the intended public repository.

## 2. A photographer's contact sheet

Use one large image to anchor the page, then add two smaller related frames. Start with a JPEG, PNG or WebP below the 8 MiB per-image limit. Add text explaining where the photos were taken. Switch between Paper and Night to check contrast.

**Check the result.** Review the crop at both preview widths. Resize a card if important detail disappears. Undo and redo the change once. Remove private location metadata from source files before distributing them.

## 3. A musician's listening page

Add a music card for a supported public track. Put a short note about the release beside it and add a separate link to the album. Check the outbound destination before relying on playback.

**Check the result.** The title, release note and destination should still be useful when the third-party player cannot load. Test the link separately. An offline export cannot guarantee an external stream.

## 4. A speaker's conference page

Lead with the talk title and abstract. Add a link to slides, a place card for the venue and a short follow-up note. Switch to mobile preview. Move the slides above venue directions after the session.

**Check the result.** Export a static website, unpack it into an empty directory and inspect the page, assets and link destinations together. Share only the intended site files. This is a snapshot. Later edits require another export.

## 5. A creator moving a draft to another device

Export a page backup ZIP. Before importing it elsewhere, back up any existing destination draft. Use a disposable destination first. Confirm replacement only after checking which draft will be replaced.

**Check the result.** Compare card order, type choice, media and mobile layout against the original. Import should leave the page unpublished. The backup carries content. A separate recovery file controls a cloud page and must stay private.

Consult the [implementation contract](../implementation-contract.md) for the supported formats, size limits and publishing boundary.
