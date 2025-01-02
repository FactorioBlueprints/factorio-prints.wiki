Firebase databases are basically giant json documents. The easiest way to demonstrate the schema is to show real snippets of the database. Let's look at a nightly backup of the database.

```console
❯ cp /Volumes/Public/NAS/Factorio/facorio-blueprints-backups/2025-01-01T04:18:30Z_facorio-blueprints_data.json.gz .
❯ gunzip 2025-01-01T04:18:30Z_facorio-blueprints_data.json.gz
```

The entire database is too big to share here and includes a few secrets. Let's write a few jq files to scrub and trim the example.

sample-entries.jq

```jq
# Function to get first and last entries of an object
def take_sample:
  to_entries | .[:1] + .[-1:] | from_entries;

# Function to get first, last, and specific key entries
def take_sample_with_key(key):
  to_entries | 
  (.[:1] + .[-1:] + (. | map(select(.key == key)))) | 
  unique_by(.key) |
  from_entries;

# Function to get first, last, and entries matching author ID
def take_sample_with_author(author_id):
  to_entries | 
  (.[:1] + .[-1:] + (. | map(select(.value.author.userId == author_id)))) |
  unique_by(.key) |
  from_entries;

# Function to sample nested objects at any depth
def sample_nested:
  if type == "object" then
    to_entries |
    map(.value |= if type == "object" then sample_nested else . end) |
    .[:1] + .[-1:] |
    from_entries
  else
    .
  end;

.byTag |= map_values(sample_nested) |
.blueprints |= take_sample_with_author("H3QlaVpvadfVuTpGGxs7016oR2K3") |
.blueprintSummaries |= take_sample |
.blueprintsPrivate |= take_sample |
.thumbnails |= take_sample |
.users |= take_sample_with_key("H3QlaVpvadfVuTpGGxs7016oR2K3")
```

truncate.jq

```jq
walk(
  if type == "object" then
    with_entries(
      if .key == "blueprintString" or .key == "thumbnail" then
        .value |= (
          if type == "string" then
            if length > 80 then
              .[0:80] + "<truncated>..."
            else
              .
            end
          else
            .
          end
        )
      else
        .
      end
    )
  else
    .
  end
)
```

truncate2.jq

```jq
.thumbnails |= with_entries(
  if .value | type == "string" and length > 80 then
    .value |= .[0:80] + "<truncated>..."
  else
    .
  end
)
```

redact.jq

```jq
walk(
  if type == "object" then
    with_entries(
      if .key == "deletehash" or .key == "email" then
        .value = "<redacted>"
      else
        .
      end
    )
  else
    .
  end
)
```

Next we'll apply the jq script to the database backup.

```console
❯ ❯ jq -f sample-entries.jq 2025-01-01T04:18:30Z_facorio-blueprints_data.json | jq -f truncate.jq | jq -f truncate2.jq | jq -f redact.jq > example.json
```

Finally, we see the example schema:

```json
// TODO
```