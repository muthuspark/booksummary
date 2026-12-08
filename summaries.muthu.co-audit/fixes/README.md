# Fix Kit: summaries.muthu.co

| File | Target | Status |
|---|---|---|
| 01-organization-person-schema.jsonld | `layouts/_partials/head.html`: replace the separate Organization and Person blocks with one `@graph` | Facts are verified. `sameAs` and the bio are TO CONFIRM. |
| 02-article-book-schema.jsonld | `head.html`: pattern for each post. Use the book title as `headline`, and add `datePublished` after the dates are backfilled. | This is a template example. |
| 03-llms.txt | `static/llms.txt` | Optional. Extend the categories to all 36 first. |
| 03-robots.txt | `static/robots.txt` | The Content-Signal `ai-train` value is a placeholder. The owner must choose it. |
| 04-titles-and-descriptions.csv | Front matter `pagetitle` and `description` | Trim titles over 60 characters. Check the claims marked TO CONFIRM. |
| 05-copy-and-offsite.md | Title template, the /about page, the Diana post, profiles | Ready, apart from the items marked TO CONFIRM. |

## TO CONFIRM

- `sameAs` profile URLs for Muthu, and their job title.
- Whether to state the `founder` relation in the schema.
- Whether `/profile.jpg` is the owner's photo, so it can be used as the Person image.
- Original publish dates. The first git commit is only a proxy.
- The AI-training policy, which sets the Content-Signal value.
- The facts flagged inside the CSV rows.

## Verify after deploy

```sh
hugo && grep -o '<title>[^<]*' docs/posts/*/*/index.html | awk -F'<title>' 'length($2)>65' | wc -l   # expect 0
python3 -c "import json;[json.load(open(f)) for f in ['01-organization-person-schema.jsonld','02-article-book-schema.jsonld']]"
```
