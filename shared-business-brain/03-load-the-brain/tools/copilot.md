# Microsoft Copilot

**Shape:** standing instructions plus files in SharePoint or OneDrive.

## The usual setup

Keep the brain folder in SharePoint or OneDrive where Copilot can reach it,
and reference it in your prompt. Where your tenant allows agent building,
create an agent with the folder as its knowledge source and
`01-standing-instructions.md` as its instructions - that gives the whole
business one shared brain without anyone re-uploading anything.

## Without agents

Paste `01b-instructions-for-a-single-chat.md` and point at the files in the
prompt, or attach them directly.

## Notes

- Live folder access is the advantage here: no re-upload step, and everyone
  reads the current version by default.
- Check what your tenant permits before assuming a shared agent is available.
