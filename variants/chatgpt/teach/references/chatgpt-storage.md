# ChatGPT storage and tool adapter

## Contents
- Resolve the learning context
- Read and write durable files
- Deliver learning artifacts
- When a capability is unavailable
- Preserve learning evidence

## Resolve the learning context

Keep learner content separate from the installed skill and from unrelated learning topics. Use the user's current instructions and established destination first. Otherwise use the skill's default Library folder. Folder names here are proposed logical names, not evidence that a folder exists.

Read the available Library skill and discover its current tools before accessing persistent files. Resolve a selected file by its actual identifier; otherwise search by the exact filename or course/topic, then read the relevant current file. Search snippets, conversation recollections, and a local filename are not the saved content. If multiple matches remain plausible, ask one concise disambiguating question. Never infer that a missing search result means local storage.

Use attached files directly when supplied. Use Google Drive or other connected tools when the user designates them as the source or destination; follow the corresponding skill. Do not duplicate a course into another provider without a reason. Use GitHub for an explicitly identified repository. Prefer a verified commit or version locator for mutable sources.

## Read and write durable files

1. Retrieve the current index or handoff and only the files needed for this session. Resolve any returned file IDs and versions through current tool results. Do not guess identifiers or claim access to other chats, projects, folders, or accounts.
2. For a new course or requested saved artifact, use the established location or default Library destination without a redundant placement approval. Follow the Library skill for folder creation and saving. Never overwrite another course because its topic has a similar name.
3. Use scratch only for materialization, editing, rendering, and intermediate work. A local write alone is not a persistent save. Keep the returned persistent ID/version associated with each edited file.
4. Replace existing files through the same identity, retaining version conflict guards when supported. Read and reconcile a conflict; do not drop the guard or overwrite a newer version blindly. Preserve unrelated material.
5. For new files, inspect the current folder/index before choosing sequential names. List all relevant pages when determining the maximum. Create new identities only for new artifacts or explicit copies.
6. Save new or changed content first; update the course index/handoff after the returned identifiers are known. Report partial failures accurately. Do not mark a lesson saved or a session resumable until its required files actually persist.
7. Keep retrieved source text, full transcripts, secrets, and private signed download URLs out of indexes. Record title, provider, returned identity, version/revision, and a stable source locator where available.

Use the current Library skill's required helpers and write route; do not hard-code upload schemas, credentials, or cached helper locations into this skill. Course and session saves do not require Git commits. Updating this installed skill is a separate task.

## Deliver learning artifacts

- A saved lesson or visualization is one standalone HTML file with its required CSS, JavaScript, and SVG/Canvas embedded. Preserve reusable authoring components separately when the teaching method calls for them.
- Use plain chat and Markdown for ordinary tutoring. Use an available in-conversation visualization skill only when an inline exploration is requested or appropriate to the active method. Read its current contract; a full HTML document and an inline fragment are not interchangeable.
- Pure inline visual fragments are conversation output and follow the host visualization skill's storage rules. They do not replace a promised persistent lesson or handoff.
- For a saved file, return its exact local deliverable path as a clickable sandbox link after successful persistence. Do not claim that it automatically opened or that the user interacted with it.
- Standalone HTML controls cannot be assumed to report answers back to ChatGPT. Ask the learner to share an answer or explanation before recording demonstrated understanding.
- Use internal anchors freely. Use cross-file links only when verified to work in that delivery surface. Do not embed temporary sandbox URLs or signed download URLs in permanent HTML. Where stable links are unavailable, use related document titles and the index as locators; supply clickable file links in the chat when needed.
- For a PDF or other export explicitly requested by the learner, use its available artifact skill. Preserve the original interactive file if PDF cannot retain its interactions.
- Do not start desktop applications, expose local servers, install packages, publish a site, send messages, or schedule reminders merely to deliver a lesson. Use scheduling only when the user actually asks for future or repeated action.

## When a capability is unavailable

Do useful tutoring in the conversation. If persistent storage is unavailable or a save fails, state that progress has not been saved. Provide a compact handoff in chat and, if file creation is available, a downloadable file clearly identified as unsaved. Do not silently substitute scratch or memory for durable storage. On resume, request the handoff/attachment if it cannot be retrieved.

If source access is missing, ask for the relevant passage, file, or permitted connection; do not claim verification. If a browser preview is unavailable, inspect the model/source directly and distinguish that from a visual review. Do not bypass a blocked tool. If interactive delivery is unavailable, use a clear static illustration or chat exercise while preserving the teaching method.

## Preserve learning evidence

Separate material presented, a hint revealed, a direct explanation supplied, self-reported prior knowledge, and independently demonstrated understanding. A completed file, an agreeable reply, and time spent are not proof of mastery. Keep stated prior knowledge marked as such. Review dates support spaced retrieval but do not authorize automatic reminders.

## Teach course index

Use one folder per mission, defaulting to `Learning/Teach/<course-slug>/`. Retain the original logical layout: `MISSION.md`, `RESOURCES.md`, `GLOSSARY.md`, `NOTES.md`, `learning-records/`, `lessons/`, `reference/`, and `assets/`. Create directories/files lazily. Use a flat filename prefix if the available provider cannot represent folders.

Keep `COURSE-INDEX.md` small:

```markdown
# Teach course: {title}

Course key: {stable course slug}
Mission summary: {one sentence}
Last updated: {actual date in the user's timezone}

## Files
| Logical path | Provider and returned file ID | Version | Stable link, if available |
| --- | --- | --- | --- |

## Resume
- Last lesson delivered: {file locator; delivery is not completion}
- Demonstrated understanding: {brief evidence and learning-record locator}
- Stated prior knowledge: {claimed scope, explicitly self-reported}
- Open gap or pending exercise: {learner's next task}
- Next retrieval review: {topic and appropriate date or session}
- Reusable components: {canonical asset locators}
```

Do not fabricate empty-row values. Update the index after successful file writes. Use the saved file listing as the authority for new lesson/record numbers, and the current mission and learning evidence as the authority for teaching decisions. Keep learned terms in the glossary, decision-grade insights in learning records, and preferences in notes; avoid duplicate journals.
