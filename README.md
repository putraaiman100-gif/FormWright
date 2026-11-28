# FormWright (Android APK)

```
formwright-apk/
├── .github/
│   └── workflows/
│       └── build.yml        <- the build recipe (GitHub reads it from here)
├── app/                      <- the app itself
│   ├── www/index.html        <- the whole FormWright web app
│   ├── package.json
│   ├── capacitor.config.json
│   └── icon-512.png
├── WORKFLOW-build.yml.txt    <- spare copy of build.yml (see Option B)
└── README.md
```

## Get it onto GitHub

**Option A: the whole folder at once (recommended).** Use **GitHub Desktop** (desktop.github.com): File > Add local repository, choose this folder, then **Publish repository**. GitHub Desktop uploads the hidden `.github` folder correctly. The same works with `git push` on the command line.

**Option B: the website upload (it cannot upload `.github`).**
1. Create a repository, then **Add file > Upload files**. Drag in the `app` folder and `README.md`. Commit.
2. Click **Add file > Create new file**. In the name box type `.github/workflows/build.yml` (each `/` makes a folder).
3. Open `WORKFLOW-build.yml.txt`, copy everything, paste it into the big box, and commit.

## Build the APK

1. Open the repository's **Actions** tab. If asked, click **I understand my workflows, enable them**.
2. Choose **Build Android APK** on the left, then **Run workflow**.
3. Wait about 8 to 12 minutes until the run shows a green tick.
4. Open the run, scroll to **Artifacts** and download **FormWright-apk**. Unzip it to get `app-debug.apk`.
5. Send the APK to your phone, open it and allow **Install unknown apps**.

For a permanent download link: **Releases > Draft a new release**, create the tag `v1.0.0` and publish. The workflow runs again and attaches the APK to the release.

## Notes

- This is a debug APK: it installs and runs, but it is not for the Play Store.
- Word, PDF and ZIP downloads open the phone's share sheet, where you choose Save to Files or Drive.
- Share links and collected responses need the Claude-hosted version and are hidden here. Use Save project (.zip) and send the file; the other person picks Just answer a form.
- The app needs internet at first use for its PDF, Word and font libraries.
- If the build fails, open the failed run, copy the red error lines and send them to me.
