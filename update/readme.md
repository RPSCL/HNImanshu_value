# update/

Drop a `.zip` here (Add file → Upload files). The **Apply update zip** action then:

1. unzips it into the repo, each file to its own path (`fundamentals.py` → root, `public/builder.html` → `public/` …);
2. deletes the zip from this folder;
3. commits, then starts **Smart Build & Deploy** with mode **-1** (build + deploy).

A zip that holds one outer folder (e.g. `v93/…`) is unpacked without that folder.
Files under `.github/workflows/` are not applied by the bot: upload those by hand.
Progress: the Actions tab → "Apply update zip", then "Smart Build & Deploy".
