<h1 align="center">Resume Builder</h1>

<p align="center">
  <strong>One Markdown file in, four formats out.</strong><br>
  Builds a CV from <code>cv.md</code> into HTML, PDF, DOCX and Markdown. GitHub Actions builds and publishes all four on every push to <code>main</code>.
</p>

<p align="center">
  <a href="https://github.com/mm-camelcase/resume/actions/workflows/build-cv.yml"><img alt="Build Resume" src="https://github.com/mm-camelcase/resume/actions/workflows/build-cv.yml/badge.svg"></a>
  <img alt="Pandoc" src="https://img.shields.io/badge/Pandoc-555555?logo=pandoc&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white">
  <img alt="GitHub Pages" src="https://img.shields.io/badge/GitHub_Pages-555555?logo=githubpages&logoColor=white">
</p>

<p align="center">
  <a href="#run-it">Run it</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#limits">Limits</a> ·
  <a href="AGENTS.md">For agents</a>
</p>

**Status:** working. The CV is live at [camelcase.club/resume](https://camelcase.club/resume/). There is no local build: see [Limits](#limits).

**Stack:** Pandoc, headless Chrome, GitHub Actions, GitHub Pages, AWS S3 with OIDC.

## What it shows

- **One source, four formats.** Only `cv.md` is edited. [`build-cv.yml`](.github/workflows/build-cv.yml) makes every format from it again on each push.
- **The PDF is printed from the styled HTML.** Pandoc makes the HTML with [`styles/cv.css`](styles/cv.css), and headless Chrome prints that page to PDF, for better control of the styling.
- **A Word file with its own styles.** The DOCX takes its styles from a Word reference file, [`templates/style.docx`](templates/style.docx).
- **A Markdown copy for AI agents and crawlers.** The workflow publishes `cv.md` with the Pandoc-only syntax removed.
- **An AWS upload with no stored keys.** The workflow signs in with GitHub Actions OIDC. The role in [`aws/github-oidc-cv-upload-role.yml`](aws/github-oidc-cv-upload-role.yml) can write one S3 object and nothing else.

## Run it

Edit `cv.md`, commit, and push to `main`. The workflow publishes these files:

| Format | Published at |
| --- | --- |
| HTML | [camelcase.club/resume/resume.html](https://camelcase.club/resume/resume.html) |
| PDF | [camelcase.club/resume/resume.pdf](https://camelcase.club/resume/resume.pdf) |
| DOCX | [camelcase.club/resume/resume.docx](https://camelcase.club/resume/resume.docx) |
| Markdown | [camelcase.club/resume/resume.md](https://camelcase.club/resume/resume.md) |

## How it works

On every push to `main`, [`build-cv.yml`](.github/workflows/build-cv.yml) does this:

1. Checks out the repository with `actions/checkout` and installs Pandoc.
2. Makes the DOCX from `cv.md` with Pandoc, using the Word template `templates/style.docx`.
3. Makes the HTML from `cv.md` with Pandoc, styled with `styles/cv.css`.
4. Makes the PDF from that HTML with headless Chrome, with no browser header or footer.
5. Adds the script in [`templates/analytics.html`](templates/analytics.html) to the HTML page. This runs after the PDF is made, so the PDF is not affected.
6. Makes the Markdown copy: `cv.md` with the Pandoc-only syntax removed.
7. Stores the generated files as a GitHub Actions artifact.
8. Uploads the raw `cv.md` to the camelcase-agent knowledge base in S3, if the secret `AWS_ROLE_TO_ASSUME` is set. See [Knowledge-base sync](#knowledge-base-sync).
9. Publishes `resume.html`, `resume.pdf`, `resume.docx` and `resume.md` to GitHub Pages, under `resume/` in `mm-camelcase/mm-camelcase.github.io`. It also publishes `cv.css` and an `index.html` copy of the HTML page, and keeps the other files in that repository.

The script on the HTML page counts a visit in Google Analytics only when the visitor has already chosen "Allow" on camelcase.club. With no choice, a refusal or a browser privacy signal, it loads and sends nothing.

## Configuration

| Name | Kind | What it is for |
| --- | --- | --- |
| `PERSONAL_ACCESS_TOKEN` | Secret | A personal access token with `repo` permissions, for publishing to GitHub Pages |
| `AWS_ROLE_TO_ASSUME` | Secret | The ARN of the upload role. Without it the S3 upload is skipped. |
| `AWS_REGION` | Variable | The bucket's AWS region. Set it if the bucket is not in `eu-west-1`. |

## Knowledge-base sync

On every push to `main`, the workflow uploads the source CV Markdown file to:

```text
s3://camelcase-agent-kb-966412459053/cv.md
```

Only the raw UTF-8 Markdown from `cv.md` is uploaded to this bucket. The generated HTML, PDF, DOCX and Markdown files are not.

The workflow uses GitHub Actions OIDC through `aws-actions/configure-aws-credentials`. The role ARN is stored in the repository secret `AWS_ROLE_TO_ASSUME`.

The role's trust policy lets only this repository's `main` branch assume it:

```text
repo:mm-camelcase/resume:ref:refs/heads/main
```

The role's inline policy allows only:

```text
s3:PutObject arn:aws:s3:::camelcase-agent-kb-966412459053/cv.md
```

> [!WARNING]
> Before enabling production use, back up the existing agent-side CV. This repo should not delete or overwrite anything in the camelcase-agent repository.

<details>
<summary><strong>AWS setup: create the upload role with CloudFormation</strong></summary>

The template is [`aws/github-oidc-cv-upload-role.yml`](aws/github-oidc-cv-upload-role.yml).

First, confirm whether this AWS account already has a GitHub Actions OIDC provider:

```bash
aws iam list-open-id-connect-providers
```

If `token.actions.githubusercontent.com` is not listed, create it:

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com
```

Then capture the provider ARN:

```bash
GITHUB_OIDC_PROVIDER_ARN="$(aws iam list-open-id-connect-providers \
  --query "OpenIDConnectProviderList[?contains(Arn, 'token.actions.githubusercontent.com')].Arn | [0]" \
  --output text)"
```

Deploy the limited upload role:

```bash
aws cloudformation deploy \
  --stack-name resume-cv-s3-upload-github-oidc \
  --template-file aws/github-oidc-cv-upload-role.yml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides GitHubOidcProviderArn="$GITHUB_OIDC_PROVIDER_ARN"
```

Get the role ARN:

```bash
aws cloudformation describe-stacks \
  --stack-name resume-cv-s3-upload-github-oidc \
  --query "Stacks[0].Outputs[?OutputKey=='RoleArn'].OutputValue | [0]" \
  --output text
```

Store that ARN as the repository secret `AWS_ROLE_TO_ASSUME`.

</details>

## Limits

- **No automated check.** Nothing tests the built files. The workflow builds and publishes, and that is all.
- **No local build.** The build commands are only in the workflow. The repo has no script that runs them on your machine.
- **No preview.** A push to `main` goes straight to the live pages.
- **The S3 upload can be skipped.** If the secret `AWS_ROLE_TO_ASSUME` is not set, the workflow logs a note and skips the upload.

## Work on it

There is no check command. To see the result of a change, look at the workflow run and at the published pages.

Coding agents: read [`AGENTS.md`](AGENTS.md) first. It has the rules for archiving CV versions, deploying and keeping the formatting.

## Related

- [camelcase.club/resume](https://camelcase.club/resume/): the published CV.
- [mm-camelcase.github.io](https://github.com/mm-camelcase/mm-camelcase.github.io): the GitHub Pages repository the files are published to.
- camelcase-agent: the agent whose knowledge base receives `cv.md`.

## Licence

[MIT](LICENSE)

© 2025 Camelcase Ltd. All rights reserved.
