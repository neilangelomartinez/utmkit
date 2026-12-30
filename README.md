# UTMKit

[Open the campaign URL builder](https://neilangelomartinez.github.io/utmkit/)

UTMKit helps marketers create, check and share campaign links. It runs in a browser with no sign-in or application backend.

![UTMKit builder with link comparison and QR preview](docs/preview.png)

## Try a workflow

- Open **Campaign naming** to save a pattern such as `{region}_{product}`. Use **Compare links** to review the original and final destinations.
- Pick **Meta dynamic** for a copyable parameter string. The resolved preview uses fictional values. Paste the original parameters into the platform.
- Try `https://example.org/?utm_sorce=email&utm_medium=email&utm_campaign=launch` in **Validate**. Review the suggested spelling, unexpected keys, spacing, mixed separators and possible double encoding.
- Edit flagged CSV rows in place. Duplicate standard tags block generation until resolved. Transfer templates between browsers using JSON export and import. Only import files you trust.

Select **Quick tour** for a walkthrough or **Filipino** for translated controls and instructions. Some technical messages and exported fields stay in English.

[Release history](CHANGELOG.md) · [Roadmap](ROADMAP.md) · [Contribute](CONTRIBUTING.md) · [Security](SECURITY.md)

## Make a link

1. Replace the sample destination with a full HTTP or HTTPS URL. If the URL already has campaign tags, choose **Import tags** to load them into the form. Otherwise the form replaces those six standard tags.
2. Choose Meta, Google, TikTok or Email, then adjust the source and medium to match your reporting conventions. Fill in a campaign name. Content, term and campaign ID are optional.
3. Keep original spelling or convert to lowercase with underscores or hyphens. Review the preview, then copy the link, export a CSV or download a PNG QR code.

**Validate** flags duplicate UTM keys, unexpected capitalization and missing source, medium or campaign. Editing imports the first value of each supported key. The validator checks link structure only. It does not visit a destination or verify analytics delivery.

**Bulk CSV** accepts a header row and up to 5,000 records in a 2 MB file. Download the sample to start. The results include the original URL, a generated URL or error, and a one-based data row number.

```csv
url,utm_source,utm_medium,utm_campaign,utm_content,utm_term,utm_id
https://example.org/shop,google,cpc,spring_launch,banner,shoes,123
https://example.org/shop,google,cpc,"Café, launch",poster,shoes,456
```

Save the example as UTF-8 and import it in **Bulk CSV** with **Naming** set to **Original**. The quotes keep the comma inside the campaign name. Choose **Export results**, then paste the second `campaign_url` into **Validate**. Look for `utm_campaign = Café, launch` and `utm_content = poster` in the decoded fields. The second line confirms the next column stayed intact.

**Templates** saves the current form and naming preference. **History** keeps up to 50 recent links copied or downloaded from the builder. Disable history or remove entries in that tab. Bulk files are not stored. Templates and history live in browser local storage, shared by pages on the same origin. Avoid entering credentials or sensitive links. QR generation and CSV processing happen locally.

## Run locally

Use Node.js 22.12+ and npm.

```sh
npm ci
npm run dev
npm test
npm run build
npm run preview
```

Open the URL printed by Vite under `/utmkit/`. The production website is in `dist/`. Adjust `base` in `vite.config.ts` and the favicon path if deploying under a different path.

## Reuse the library

Install the [versioned SDK from GitHub Releases](sdk/README.md) or run `npm run test:sdk` to check a local build. For browser tests, start `npm run preview -- --host 127.0.0.1 --port 5249` and run `npm run test:browser` with Chrome installed.

The standalone [TypeScript helpers](src/utm.ts) have no third-party dependencies. Build to produce ESM and declarations in `lib/`, then import them locally.

```js
import { build, inspect } from './lib/utm.js'

const link = build('https://example.org/?color=blue#offers', {
  source: 'Research & Development',
  medium: 'email',
  campaign: 'C++ launch'
})
console.log(inspect(link).fields.source) // Research & Development
```

`build` preserves unrelated query values and fragments, rejects embedded credentials and throws on missing required fields. Its optional third argument accepts `Original`, `snake_case` or `kebab-case`. URL serialization can change percent encoding. Avoid modifying signed links.

## Contributing

Use synthetic examples, explain the expected result and include a regression test for behavior changes. Check both themes on mobile and desktop. Run the tests and build before opening a pull request.

MIT license.
