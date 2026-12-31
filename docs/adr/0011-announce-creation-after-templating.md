# Announce a new note after templating

We index a new note straight away and wait for any template work to finish before sending `periodic-notes:resolve`. A listener can then read the file. The event says we recognised the note. It can still follow a failed template write.

When another writer creates an empty file we check again inside Obsidian's `vault.process` before filling it. Anything Sync wrote while we read the template stays. A later metadata edit can change the index quietly, without another template or announcement.

## Considered Options

- **Announce on indexing.** A listener could read the empty file while we were still fetching its template.
- **Check once and write later.** The file was empty when we looked, but we could overwrite everything that arrived in the meantime.
