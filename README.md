# Graceward

**A local-first Christian journal for iOS.** Record a thought by voice or text, come back to it in a timeline, and choose which suggestions to keep as prayers, lessons, or moments of gratitude.

[Mobile app](apps/mobile) · [Fastify API](apps/api) · [Shared AI schemas](packages/ai-schemas) · [Architecture](docs/04_ARCHITECTURE.md) · [Testing strategy](docs/12_TESTING_STRATEGY.md)

## What happens when the model makes up a quote?

A journal entry can be deeply personal. If the app offers a Scripture passage or quotation, the reader should be able to trust the wording and attribution.

For the suggestion cards, the model selects an ID from a [curated Scripture collection](apps/api/src/ai/scripture-pack.ts) or [quote collection](apps/api/src/ai/quote-pack.ts). The API validates the response, looks up the ID, and supplies the stored text and attribution. If the lookup fails, it leaves the card out.

| Example model selection | What the reader sees |
| --- | --- |
| `scriptureId: "john-14-27"` | John 14:27 with the text and translation from the collection |
| `quoteId: "made-up-quote"` | No quote card |
| `scriptureId: null` | No Scripture card |

The trade-off is a smaller selection of passages. The lookup protects the text on these cards. Whether a passage fits a person's situation is a separate question.

[Read the resolver](apps/api/src/ai/openai-provider.ts) · [See the regression tests](apps/api/test/scripture-quote.test.ts)

## Follow a reflection through the app

1. **Save the entry.** The Expo app stores the journal locally in [SQLite](apps/mobile/lib/db/client.ts). After saving, it [checks the user's preference](apps/mobile/lib/reflection-save.ts) before opening an automatic AI reflection. If the preference check fails, the user returns to the journal.
2. **Request help.** AI features use the Fastify API. The server [checks access](apps/api/src/ai/access-guard.ts) and [daily quotas](apps/api/src/ai/quota.ts) before paid provider calls. The [voice entry route](apps/api/src/routes/structure-voice-entry.ts) handles transcription and structuring.
3. **Validate the response.** [Shared Zod schemas](packages/ai-schemas/src/index.ts) define the response shapes. The API limits suggestion counts and resolves references before returning results.
4. **Let the user decide.** The user can [edit and save a suggestion](apps/mobile/components/ai/SuggestionCard.tsx). A [local record](apps/mobile/lib/db/ai-saved-suggestions.ts) tracks saved suggestions so reopening the result does not create duplicates.

Local journaling and remote AI processing have different privacy boundaries. An AI request sends the relevant content to the server and can involve an external provider. Provider keys belong on the server.

## Run locally

Use a current Node.js 22 release and pnpm 9.15.9. Run commands from the repository root.

```sh
pnpm install
pnpm exec vitest run scripture-quote
pnpm test
pnpm typecheck
```

The citation tests run without an API key. The [Vitest configuration](vitest.config.ts) covers the API, shared packages, and mobile helper functions. UI flows and device storage need separate testing.

### API and mobile app

For a fresh checkout, copy the example configuration if needed. Keep any existing local settings.

```sh
cp -n apps/api/.env.example apps/api/.env
cp -n apps/mobile/.env.example apps/mobile/.env
pnpm dev:api
```

In a second terminal, check the API and start Expo.

```sh
curl http://localhost:3000/health
pnpm dev:mobile
```

The health endpoint returns `{"status":"ok","service":"api"}`. Press **i** to start the iOS Simulator on macOS with Xcode, or run `pnpm --filter @graceward/mobile ios`. A physical device needs an API address it can reach in `EXPO_PUBLIC_API_URL`. Live AI features require server configuration.

## Design and project notes

**Graceward: Daily Reflection** · *Pause. Reflect. Remember God's faithfulness.*

The app is built around Scripture, quiet reflection, and the user's control over their journal. Suggestions should invite reflection and leave room for the reader's judgment.

| Area | Guides |
| --- | --- |
| Product | [Overview](docs/00_PROJECT_OVERVIEW.md) · [Requirements](docs/01_PRODUCT_REQUIREMENTS.md) · [User flows](docs/02_USER_FLOWS.md) · [Design system](docs/03_DESIGN_SYSTEM.md) |
| Data and services | [Local-first strategy](docs/05_LOCAL_FIRST_STRATEGY.md) · [Data model](docs/06_DATABASE_SCHEMA.md) · [API](docs/07_API_SPEC.md) |
| AI and content | [AI system](docs/08_AI_SYSTEM.md) · [Retrieval](docs/09_RAG_AND_WISDOM_LAYER.md) · [Theological tone](docs/10_THEOLOGICAL_TONE_GUIDE.md) |
| Operations | [Security and privacy](docs/11_SECURITY_AND_PRIVACY.md) · [Observability](docs/13_OBSERVABILITY.md) · [Deployment](docs/14_DEPLOYMENT.md) · [Support](docs/15_ADMIN_AND_SUPPORT.md) |
| Planning | [Monetization](docs/16_MONETIZATION.md) · [App Store checklist](docs/17_APP_STORE_CHECKLIST.md) · [Roadmap](docs/18_ROADMAP.md) · [Build instructions](docs/19_CURSOR_BUILD_INSTRUCTIONS.md) · [Pre-release checks](docs/20_PRE_RELEASE_CHECKLIST.md) · [Privacy draft](docs/21_PRIVACY_POLICY_DRAFT.md) |

Some guides describe planned work. For current behavior, start with the [mobile code](apps/mobile), [API routes](apps/api/src/routes), and [tests](apps/api/test).
