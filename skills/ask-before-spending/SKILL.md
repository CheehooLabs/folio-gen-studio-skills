---
name: ask-before-spending
description: The money rule for Folio Gen Studio, and the short path from a request to a saved video or picture with the folio-gen-studio command. Use whenever the person asks for a video or a picture with Folio Gen Studio, and before any folio-gen-studio command that spends credits (video, image). Tell the price, wait for a yes, then spend no more than that price.
---

# Ask before spending

Every video and picture made with `folio-gen-studio` costs the person credits, and credits cost them money. This skill is the rule for every paid command, and the shortest path from a request to a saved file. The other Folio Gen Studio skills (short drama, product ad, same characters) follow the same rule.

## The rule

1. **Price first.** Run `folio-gen-studio price video ...` or `folio-gen-studio price image ...` with exactly the options you will use. It starts nothing and charges nothing. It prints the price in credits and how many credits the person has.
2. **Tell the person and wait.** In one message, give the price in credits, what it buys, and the credits they have. Ask, and wait for their yes.
   - A yes to a plan that showed no price is not a yes to spend.
   - If the person named a budget earlier ("up to 200 credits"), a price inside it needs no new yes, but say the price before you start.
3. **Spend no more than the agreed price.** Run `folio-gen-studio video` or `folio-gen-studio image` with the same options, `--max-credits <the price>` and an `--idempotency-key` (below). The tool will not start without `--max-credits`. If the price went up since, the app refuses with `price_changed` and charges nothing: show the new price and ask again. If it went down, the lower price is charged.
4. **A changed setting is a new price.** Never change the length, resolution, count, model or files without pricing again and asking again. Never change a setting without telling the person.
5. **Trying again.** A job that failed has already returned all its credits. If it failed on the model's side (`vendor_failed` or `timed_out`), you may try once more with the same `--max-credits` without asking. For anything else, or a second failure, stop and tell the person.

Give each paid command an `--idempotency-key`, such as `k7q2-1-try-1` (a short random tag you make once, then a number per video and per try). If an answer is lost (a timeout, a closed terminal) and you run the same command with the same key, nothing is started or charged twice. A deliberate new try gets a new key.

## Before the first paid command

- `folio-gen-studio whoami`: are you signed in? If not, ask the person to run `folio-gen-studio login` in their terminal. It opens their browser to sign in with Google. Do not sign in for them.
- `folio-gen-studio balance`: credits and plan. With 0 credits, give the person the link the command prints; they start the free trial or a plan in their browser.
- `folio-gen-studio models --kind video` (or `--kind image`): the models, their modes, allowed settings and prices. Use only values listed there.

## One video, start to finish

```bash
folio-gen-studio price video "A lighthouse in a storm, waves over the rocks" --duration 5 --resolution 480p
# Price: 15 credits (480p, no video supplied: 5 s at 3 credits a second).
# You have 100 credits. Nothing was started or charged.
```

Tell the person "This video costs 15 credits; you have 100. Shall I make it?" After their yes:

```bash
folio-gen-studio video "A lighthouse in a storm, waves over the rocks" --duration 5 --resolution 480p --max-credits 15 --idempotency-key k7q2-1-try-1 --download
```

`--download` waits for the video (a few minutes) and saves it as `./folio-gen-studio/<job ID>.mp4`. Without it, the command prints the job ID at once; then run `folio-gen-studio jobs wait <job ID>` and `folio-gen-studio download <job ID>`.

## One picture

```bash
folio-gen-studio price image "A red bicycle on a white background" --aspect-ratio 1:1
folio-gen-studio image "A red bicycle on a white background" --aspect-ratio 1:1 --max-credits 1 --idempotency-key k7q2-2-try-1 --download
```

Pictures come back in the same answer; `--download` saves them as `./folio-gen-studio/<job ID>.png`.

## Using the person's files

`folio-gen-studio upload ./photo.png` sends a file, checks it and prints its file ID (`med_...`) and whether it is ready or refused, and why. Then use the ID:

- `--start-image med_...` (and `--end-image med_...`): the video starts (or ends) on this picture.
- `--ref-image med_...`, repeated: reference pictures. In the prompt the first is `@Image 1`, the next `@Image 2`.
- `--ref-video med_...`, `--ref-audio med_...`: reference clips and sounds.

Pictures: PNG, JPEG or WebP, under 30 MB, 300 to 6,000 pixels a side. Clips: MP4 or MOV, 2 to 30 seconds. Sounds: MP3 or WAV, 2 to 30 seconds. A picture of a real person is refused by the video model.

## Commands

| Command | Spends credits | What it does |
|---|---|---|
| `folio-gen-studio whoami` | no | Signed in or not, plan, credits |
| `folio-gen-studio balance` | no | Credits and plan |
| `folio-gen-studio models --kind video` | no | Models, modes, settings and prices |
| `folio-gen-studio price video ...` / `price image ...` | no | The exact price; starts nothing |
| `folio-gen-studio video ... --max-credits <n> --idempotency-key <key>` | yes | Makes a video |
| `folio-gen-studio image ... --max-credits <n> --idempotency-key <key>` | yes | Makes pictures |
| `folio-gen-studio jobs`, `jobs status <job ID>`, `jobs wait <job ID>...` | no | Your jobs, one job, or wait for some |
| `folio-gen-studio download <job ID>...` | no | Saves results into `./folio-gen-studio/` |
| `folio-gen-studio upload <file>...` | no | Sends files to use as references |
| `folio-gen-studio elements`, `elements save <med_...> --name <name> --type character` | no | Saved characters, places and props |
| `folio-gen-studio projects`, `projects create <name>` | no | Projects (folders on the app) |

Add `--json` to any command to read its answer as JSON. Every command has `--help`. The options for a video or a picture: `--model`, `--mode`, `--duration`, `--resolution`, `--aspect-ratio`, `--audio` or `--no-audio`, `--count`, `--draft`, `--option name=value`, the file options above, and `--project`.

## When a command is refused

A refused command starts nothing and charges nothing. It ends with a message (and with `--json`, an `error` with a `code`).

| Code | What it means | What to do |
|---|---|---|
| `insufficient_credits` | Not enough credits. | Say how many are needed and how many the person has, and give the link it prints. Wait until they say to go on. |
| `price_changed` | The price went up since you showed it. | Show the new price and ask. After a yes, run again with the new `--max-credits` and a new key. |
| `invalid_params` | A setting is not allowed. | Fix it from the allowed values it lists. If the fix changes the price, price again and ask. |
| `media_not_ready` | A file is unknown, not checked yet, or refused. | Upload it again, or use another file. |
| `too_many_jobs` | Too many jobs running at once. | Wait with `folio-gen-studio jobs wait <job ID>`, then run the same command with the same key. |
| `rate_limited` | Too many commands in a minute. | Wait the seconds it says, then run the same command with the same key. |
| `not_signed_in`, `signed_out`, `unauthorized` | The sign-in is missing or has ended. | Ask the person to run `folio-gen-studio login`. |
| `internal` | Something went wrong on the app's side. | Run the same command once more with the same key. If it happens again, stop and give the person the request ID. |

A job that started can still fail later: `jobs wait` shows `failed` with a reason. `content_refused`: tell the person in plain words, offer a change, then price and ask again. `vendor_failed` or `timed_out`: one try again is allowed (rule 5). `invalid_input`: check the files and settings, fix them, then price and ask again.
