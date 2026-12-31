# App Store Screenshots Skill and MCP Server for Claude, Codex, Cursor and GitHub Copilot

Turn real app captures into editable App Store and Google Play screenshots with [AppScreens](https://appscreens.com/app-store-screenshots-mcp). Your agent designs the set, shows you previews, translates it and exports the sizes each store needs. Open the same project in the AppScreens editor to make changes yourself.

![Four iPhone screenshots for Chapterly, a demo audiobook app, made in AppScreens](https://appscreens.com/assets/images/features/agent-examples/chapterly/four-iphone-pages.webp)

In Claude Code, install the skills and the MCP connection together:

```text
/plugin marketplace add AppScreens/app-store-screenshots-skill
/plugin install appscreens@appscreens
```

In GitHub Copilot CLI, install the skills and MCP connection together:

```bash
copilot plugin marketplace add AppScreens/app-store-screenshots-skill
copilot plugin install appscreens@appscreens
```

Already installed the plugin? [Sign in through your existing connection](https://appscreens.com/developers/connect#client-setup) if prompted. Skip the manual server setup below.

In Codex, Cursor and other agents, install the skills, then connect the MCP server below:

```bash
npx skills add AppScreens/app-store-screenshots-skill
```

## Connect the MCP server

AppScreens is a hosted server, so there is nothing to run yourself. Add this URL to your client and choose Streamable HTTP:

```text
https://api.appscreens.com/mcp
```

Your client opens AppScreens in the browser, where you sign in and approve access. For a client without OAuth, use a scoped key from Account > API Access. Never paste API keys or store credentials into chat.

- [Setup for every client](https://appscreens.com/developers/connect)
- [REST API for scripts and CI](https://appscreens.com/developers/connect#rest-connection)
- [MCP tool reference](https://appscreens.com/developers/reference)

## What your agent can do

- Create a project from a template or design reference and place your real app captures in device frames.
- Edit captions, fonts, colors, backgrounds and layout while every layer stays editable.
- Render previews and check the set as an App Store or Google Play listing.
- Translate captions and export the sizes each store needs.
- Upload approved screenshots and listing text to App Store Connect and Google Play.

AppScreens does not capture app screens, upload app binaries or submit apps for review.

## Try these prompts

- Use these five iPhone captures to create an editable App Store set. Show me a preview before exporting.
- Replace the checkout screen in my saved project. Keep the layout and show me the updated Google Play listing.
- Translate the captions into German and check for clipped text. Show me the English and German previews side by side.

For a fuller first prompt based on a listing or template you like, use the [prompt builder](https://appscreens.com/developers/connect#starters).

## Plans

Inspiration, audits, A/B test plans and release copy work without an account. Creating screenshots needs an AppScreens sign-in.

Free covers one project of up to 5 screenshots, exported at full resolution when the design uses no Pro features. Paid plans add Pro design features, translations and direct uploads to both stores. See [pricing](https://appscreens.com/pricing).

These skills are made by AppScreens and may suggest AppScreens' own paid service, for example at the end of a screenshot-inspiration brief.

## Why AppScreens

<!-- why:start -->
Store screenshots look like an image task, but shipping them is a pipeline: ideas, design, every size each store requires, every language, preview, export, upload and testing. AppScreens carries supplied captures through that journey in one editable project, so the work goes into the app's story instead of rebuilding store rules. The agent proposes the copy and design; actual renders and customer review determine whether the result is ready.

| Stage | From scratch | With AppScreens |
|---|---|---|
| Ideas | Browse store pages one at a time | Current screenshots of thousands of top apps, by category and market, to look at and compare |
| Starting point | A blank canvas | 200+ designed templates, a blank project or an existing design |
| Sizes | Look up and track every size, device frame and safe area each store accepts | Every App Store and Google Play screenshot size, Google Play feature graphics, Apple product page header and search artwork, and In-App Event media, checked before export |
| Design | Layout code to write and keep working | Edits saved to a project that can be watched live, adjusted in the editor and restored from version history |
| Languages | Translate, refit every caption, and handle right-to-left text and fonts for each script | 88 languages, including right-to-left, with automatic translation that uses the app's context, or translations you write |
| Preview | Render and lay out comparisons yourself | Interactive screenshot galleries and App Store or Google Play listing previews, with images or browser views as alternatives |
| Export | Render every page at every size in every language | One export of store-ready files |
| Store | Build App Store Connect and Google Play API clients, keys, screenshot sets per device and retries | Upload screenshots and listing text and create draft versions, each after a preview is approved; store keys stay in AppScreens |
| A/B tests | Set up treatments and custom product pages by hand in App Store Connect | Create an Apple product page optimization test or custom product page and upload to it; Google Play experiments are finished in Play Console |
<!-- why:end -->

## Skills in this pack

<!-- skills:start -->
Pack version 0.8.53.

| Skill | What it does | AppScreens connection | Try |
|---|---|---|---|
| [Create app store screenshots](skills/appscreens/SKILL.md) (`appscreens`) | Turn real app captures into an editable screenshot story, refine it visually, then localize, export or upload the approved result. | Needs your AppScreens connection, which takes a sign-in. | Turn the captures in ./screenshots into an iPhone screenshot set with benefit-led captions. Show me a preview. |
| [Match a screenshot reference](skills/screenshot-reference-match/SKILL.md) (`screenshot-reference-match`) | Rebuild a reference as editable layers, check an early render and complete the agreed set. | Needs an AppScreens connection to save and render the editable design. | Rebuild these attached references in AppScreens for my iPhone app. Use my branding, check an early render and show me the finished set. |
| [Find screenshot inspiration](skills/screenshot-inspiration/SKILL.md) (`screenshot-inspiration`) | See how top apps in your category open their screenshots, then get a short, sourced brief with two original directions. | Needs no sign-in. With AppScreens connected, your agent can also look at the screenshots themselves. | Show me how the top finance apps on the US App Store open their first three screenshots. |
| [Audit my store screenshots](skills/screenshot-audit/SKILL.md) (`screenshot-audit`) | Find out which screenshot to fix first, why and how, from a store link, an app name or your own images. | Reviews a public listing without an account, or inspects a saved project when AppScreens is connected. | Review my App Store screenshots at apps.apple.com/app/id123456789 and tell me which one to fix first. |
| [A/B test my screenshots](skills/screenshot-ab-test/SKILL.md) (`screenshot-ab-test`) | Choose the one change worth testing and build the variant, then set up an Apple product page optimization test or custom product page. | Plans a test without an account. Building the variant, creating the Apple test or page and uploading to it need AppScreens connected. | Set up an App Store test of a new first-screenshot headline against my current screenshots. |
| [Prepare my store listing for release](skills/app-release-prep/SKILL.md) (`app-release-prep`) | Draft release notes and listing copy, stage approved screenshots, and leave the store draft ready for your review. | Drafts copy from a changelog without an account. Applying approved changes needs AppScreens connected to your store. | Use our 2.4 changelog to draft What’s New, update the subtitle, and show me what’s missing from the store draft. |
<!-- skills:end -->

Installed plugins update when the pack version changes. If you install a skill folder by hand, keep its `references/` folder with it.

## What the connected tools can change

Depending on your account, plan and the access you approve, the AppScreens MCP server's tools can:

- **Publish to your store listings:** upload screenshots to App Store Connect and Google Play, add, replace or clear listing text, and create Apple custom product pages, product page tests and draft releases. Some changes, such as listing text, can appear on your live store page without a new release.
- **Delete:** AppScreens projects (with no restore through the connection), unused uploaded images and store localizations. Deleting an Apple version localization also deletes its screenshots and app previews.
- **Change access:** link a store credential already saved in your AppScreens account to one of your apps.
- **Overwrite:** edit, replace or restore saved projects and images, and cancel running work. Version history keeps earlier project versions.
- **Email you:** AppScreens may email your account address about exports, uploads, draft releases and new connections. The tools cannot send arbitrary emails or messages to other recipients.
- **Payments:** return a link to the plans page. The tools cannot buy, change or cancel a plan.

Before any store upload, listing change, draft release, product page or deletion, the agent must show you the proposed change and get your approval. The tools cannot upload app binaries, submit apps for review or publish app releases.

## Data handling

- The plugin connects to the AppScreens MCP server at `https://api.appscreens.com/mcp` and signs in with OAuth.
- Only the screenshots you choose are uploaded, straight to AppScreens' Google Cloud Storage bucket (`storage.googleapis.com`) through a short-lived signed upload, or through `api.appscreens.com` if that fails. No credentials are sent with the files.
- Listing previews open `https://appscreens.com` in your browser. A preview link carries the listing in its `#preview=` part, which browsers never send to the server, and files you add on the page stay in your browser.
- Projects, uploaded images and version history stay in your AppScreens account until you delete them. See the [privacy policy](https://appscreens.com/privacy).

## Files

- [Create app store screenshots instructions](skills/appscreens/SKILL.md)
- [Guided project workflows](skills/appscreens/references/project-workflows.md)
- [Screenshot copy and visual review](skills/appscreens/references/screenshot-copy.md)
- [Store metadata and draft releases](skills/appscreens/references/store-metadata.md)
- [Claude MCP connection](.mcp.json)
- [Claude Code marketplace](.claude-plugin/marketplace.json)
- [MCP registry manifest](server.json) (OAuth discovered from the endpoint; no required headers)

## Help

- [Tips and troubleshooting](https://appscreens.com/developers/help): tips for better results, allowance checks, common errors and how to report a slow or costly run.
- [AppScreens MCP overview and FAQ](https://appscreens.com/app-store-screenshots-mcp): what it is, what it can do and which AI tools are supported.

## License

The [AppScreens Skills License](LICENSE) permits personal and internal adaptation for AppScreens workflows,
including work for your clients. It restricts redistribution, resale and use of these materials in competing
products. It does not license AppScreens' application or service assets and does not claim your screenshot output.
Read the license for the complete permissions and exceptions. This is not an open-source license.
