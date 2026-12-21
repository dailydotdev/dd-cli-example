# dailydev — daily.dev from your terminal

A tiny CLI for reading your [daily.dev](https://daily.dev) feed, built on the [public API](https://docs.daily.dev/public-api/). Human-readable by default, `--json` for your coding agent.

This is the companion project for the daily.dev API series — [Read daily.dev from your terminal](https://daily.dev/blog/daily-dev-from-your-terminal) builds the CLI, and [Build your own morning briefing](https://daily.dev/blog/build-your-own-morning-briefing) and [Organize your daily.dev bookmarks from the terminal](https://daily.dev/blog/organize-your-bookmarks) add the briefing inputs and the bookmark commands. The posts quote the parts worth talking through; this repo holds the complete code.

It covers a slice of the API, not all of it. Everything else follows the same pattern, and extending it is the point — see [Going further](#going-further).

## Setup

```bash
pnpm install
export DAILY_DEV_TOKEN="dda_your_token_here"
```

Generate a Personal Access Token at [daily.dev/settings/api](https://daily.dev/settings/api). It's shown once, so store it somewhere durable — a gitignored `.env`, your password manager, or your OS credential store.

## Usage

```bash
pnpm dailydev feed                  # your personalized For You feed
pnpm dailydev popular               # what's trending platform-wide
pnpm dailydev discussed             # posts with the most active discussions
pnpm dailydev comments <id>         # the comment thread on a post
```

Bookmarks have two namespaces with the same actions. `bookmarks` talks to daily.dev, where folders need Plus; `local-bookmarks` keeps the grouping in a file on your machine:

```bash
pnpm dailydev bookmarks                        # list your saves (= bookmarks list)
pnpm dailydev bookmarks list --unread          # only what you haven't read
pnpm dailydev bookmarks list -f "Rust async"   # only that folder
pnpm dailydev bookmarks folders                # your folders
pnpm dailydev bookmarks add <id> -f "Rust async"    # save into a folder
pnpm dailydev bookmarks move <id> -f "Rust async"   # move a saved post
pnpm dailydev bookmarks move <id>              # out of any folder
pnpm dailydev bookmarks remove <id>            # unbookmark

pnpm dailydev local-bookmarks                  # your groups and their post ids
pnpm dailydev local-bookmarks folders          # groups and their sizes
pnpm dailydev local-bookmarks add <id> -f "Rust async"
pnpm dailydev local-bookmarks move <id> -f "Postgres"
pnpm dailydev local-bookmarks remove <id>      # -f to leave one group only
```

Add `--json` to any of them for the raw response or the raw store file.


Use `pnpm`, which forwards flags straight through. With npm you need `npm run dailydev -- feed -n 5`; without the `--` it swallows the flags and you silently get the defaults.

## How it fits together

| File | Responsibility |
|---|---|
| `src/schema.ts` | zod schemas for the API response and the CLI's own arguments |
| `src/api.ts` | authenticated `fetch` (URL assembly, rate-limit errors, pagination), returning the untouched payload |
| `src/store.ts` | the local bookmark store — a JSON file of group name to post ids |
| `src/utils.ts` | rendering posts and comments for human eyes |
| `src/dailydev.ts` | argument parsing, validation, and dispatch |

Two details worth knowing before you extend it:

- **`fetchFeed` and `fetchBookmarks` return `unknown` on purpose.** Validation happens only on the render path, so `--json` stays byte-for-byte what the API sent. Parse on the way through and zod's default behaviour strips every field your schema doesn't mention — `source`, `createdAt`, anything added later — which is exactly the data an agent wants.
- **`parseArgs` handles mechanics, zod decides correctness.** A bad `--limit` fails with a readable message instead of an `undefined` three functions later.
- **Two namespaces, one set of actions.** `bookmarks` and `local-bookmarks` both take `list`, `folders`, `add`, `move` and `remove`, so switching sides means changing one word. daily.dev's bookmark folders need Plus; local bookmarks map a group name to daily.dev post ids, so the file is a view over your library rather than a copy of it. The file lives at `~/.dailydev/local-bookmarks.json` (override with `DAILYDEV_LOCAL_BOOKMARKS`), and everything reads and writes through `readLocalBookmarks`/`writeLocalBookmarks`, so pointing the store at Firebase, Supabase, SQLite, or a KV store is a two-function change.
- **Failed requests throw an `ApiError` carrying the status.** That's what lets `save -f` turn a `403` on folder creation into "folders need Plus, group it locally instead" rather than leaking a JSON body.
- **A `429` throws a `RateLimitError`.** It carries the API's own message plus `retryAfter` and `reset`, so a script or an agent can back off programmatically instead of parsing prose.

## Rate limits

Free accounts get 200 requests a month; [Plus](https://daily.dev/plus) is counted per minute instead. Nothing here hardcodes either number — every response carries `x-ratelimit-limit`, `x-ratelimit-remaining`, and `x-ratelimit-reset`, and a `429` adds `retry-after`, which is what `RateLimitError` reports. See the [API docs](https://docs.daily.dev/public-api/) for the current numbers.

## Going further

| Command | Endpoint | What's new about it |
|---|---|---|
| `dailydev tag <tag>` | `GET /feeds/tag/{tag}` | a second positional argument to validate |
| `dailydev read <id>` | `GET /posts/{id}` | a single-post schema, with the AI summary |
| `dailydev search <query>` | `GET /search/posts?q=` | URL-encoding a multi-word query |
| `dailydev search <query> --saved` | `GET /bookmarks/search?q=` | the same command against your own saves |
| `dailydev tags` | `GET /tags` | the tags available to filter by |

Since your agent already knows how to run the tool, every command you add is a capability it picks up for free.

## Letting an agent drive it

```
I have a CLI in this directory for reading daily.dev (my developer news
feed). Run `pnpm dailydev feed` for my personalized feed and `pnpm dailydev popular`
for what's trending. Add --json to any command for machine-readable
output, and -n <count> to change how many posts come back.
```

Never send your token anywhere other than `api.daily.dev`.

## Scripts

```bash
pnpm dailydev <command>   # run the CLI
pnpm typecheck      # tsc --noEmit
```

## License

[MIT](LICENSE)
