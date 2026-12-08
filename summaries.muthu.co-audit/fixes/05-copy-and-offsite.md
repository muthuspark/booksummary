# Copy and Template Changes

## 1. Post title template (`layouts/_partials/head.html:2`)

Current:

```go-html-template
{{ $title = printf "%s – Summary" .Title }}
```

Here `.Title` is "Book by Authors", so titles often run to 80-93 characters.

Proposed: use a separate book-title field if one exists. Otherwise, trim at " by ":

```go-html-template
{{ $book := index (split .Title " by ") 0 }}
{{ $title = printf "%s: Book Summary & Key Ideas" $book }}
```

Then check that no titles collide. A `pagetitle` set in front matter still wins over this template.

## 2. /about sources sentence

Current: "Each summary lists its sources at the end of the page."

Proposed until coverage is complete: "Newer summaries list their sources at the end of the page. We are adding sources to older summaries."

## 3. Diana: Her True Story, new section

Add a section titled "About Andrew Morton and the Diana tapes". Base it on verified facts only: who Morton is, the role of James Colthurst, and the 1997 revised edition. TO CONFIRM: check each fact against the publisher's page before you publish.

## 4. Off-site entity (TO CONFIRM)

List the profiles you control, such as GitHub, LinkedIn and muthu.co. For each one:

- Link it back to https://summaries.muthu.co/.
- Use the same name form ("Muthu").

Then add the URLs to the Person `sameAs` in `fixes/01`.
