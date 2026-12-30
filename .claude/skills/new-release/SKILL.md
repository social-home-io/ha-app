---
name: new-release
description: Cut a new CalVer release of the socialhome / socialhome_early add-ons — branch off `main`, bump the add-on version and the pinned upstream versions, draft both changelogs, open the PR, and tidy up the local branch once the user has merged it.
---

# new-release

Releases both add-ons together with the same CalVer. Merging the PR
into `main` *is* the release (`builder.yml` publishes both images) —
never cut a git tag.

Needs a clean working tree and `gh` authenticated for `social-home-io`.
Shell variables below are shared between steps; set them again if your
shell doesn't persist them.

## Steps

### 1 — Cut the branch

```sh
CALVER=$(date +%Y.%-m.%-d)   # no `v` prefix, no leading zeros
git fetch origin main
git checkout -b release/${CALVER} origin/main
```

If the branch already exists, either resume it or, for a same-day
re-cut, agree on a different CalVer with the user. Don't clobber it.

### 2 — Bump the versions

Look up the latest published upstream releases (drafts and
pre-releases excluded — their tags may not exist yet):

```sh
latest() { gh release list --repo "social-home-io/$1" --exclude-drafts \
  --exclude-pre-releases --limit 1 --json tagName --jq '.[0].tagName'; }
LATEST_SH=$(latest socialhome)
LATEST_INT=$(latest ha-integration)
CUR_SH=$(grep -oP '(?<=SOCIALHOME_VERSION: ")[^"]+' socialhome/build.yaml)
CUR_INT=$(grep -oP '(?<=CUSTOM_COMPONENT_VERSION: ")[^"]+' socialhome/build.yaml)
echo "socialhome ${CUR_SH} -> ${LATEST_SH}, ha-integration ${CUR_INT} -> ${LATEST_INT}"
```

If both look right (non-empty, not older than the current pins), apply
them to both add-ons. An unchanged pin is a no-op:

```sh
sed -i "s/^version: \".*\"/version: \"${CALVER}\"/" \
  socialhome/config.yaml socialhome_early/config.yaml
sed -i -e "s/^  SOCIALHOME_VERSION: \".*\"/  SOCIALHOME_VERSION: \"${LATEST_SH}\"/" \
       -e "s/^  CUSTOM_COMPONENT_VERSION: \".*\"/  CUSTOM_COMPONENT_VERSION: \"${LATEST_INT}\"/" \
  socialhome/build.yaml socialhome_early/build.yaml
```

If `SOCIALHOME_VERSION` moved, check that the tag ships its dependency
lock and that our uv is not older than the one socialhome uses:

```sh
base="https://raw.githubusercontent.com/social-home-io/socialhome/${LATEST_SH}"
curl -fsI "${base}/uv.lock" >/dev/null && echo "uv.lock: ok" || echo "uv.lock: MISSING"
echo "socialhome uv: $(curl -fsSL "${base}/Dockerfile.sh" | sed -n 's#.*ghcr.io/astral-sh/uv:\([0-9.]*\).*#\1#p')"
echo "add-on uv:     $(sed -n 's#.*ghcr.io/astral-sh/uv:\([0-9.]*\)@.*#\1#p' socialhome/Dockerfile)"
```

- Lock missing: the image build will fail — stop and tell the user.
- socialhome's uv is newer: bump tag *and* index digest in **both**
  Dockerfiles (`docker buildx imagetools inspect
  ghcr.io/astral-sh/uv:<version>` prints the `Digest:`).

### 3 — Draft the changelogs

Read the upstream notes for each pin that moved:

```sh
gh release view ${LATEST_SH} --repo social-home-io/socialhome
gh release view ${LATEST_INT} --repo social-home-io/ha-integration
```

Add one short paragraph (no bullets) on top of each `CHANGELOG.md`.

Stable:

```markdown
## <CalVer>

Bumps the bundled Social Home server from `<CUR_SH>` to
[`<LATEST_SH>`](https://github.com/social-home-io/socialhome/releases/tag/<LATEST_SH>);
HA integration stays at `<CUR_INT>`. <One sentence, max ~30 words, on
the main user-visible change.>
```

Early:

```markdown
## <CalVer>

Mirrors stable `socialhome` <CalVer> — see its changelog for the
feature summary. <Same version-pin sentence as stable, links included.>
```

- If the integration moved, write "HA integration moves from
  `<CUR_INT>` to [`<LATEST_INT>`](https://github.com/social-home-io/ha-integration/releases/tag/<LATEST_INT>)".
  Only versions that moved get a link.
- Lead with the server change; mention the integration's changes only
  if they alter behaviour.
- If neither pin moved, just describe in one line what changed in the
  add-on itself.

### 4 — Confirm with the user

Show the diff and ask whether the version bumps are right and whether
anything else should go into this release. Wait for an explicit
go-ahead.

### 5 — Commit and open the PR

Stage files by name, never `git add -A`. Add any other file changed on
purpose (e.g. the Dockerfiles). Fill in the `<…>` placeholders first:

```sh
git add -- socialhome/{config.yaml,build.yaml,CHANGELOG.md} \
           socialhome_early/{config.yaml,build.yaml,CHANGELOG.md}
git diff --cached --stat

git commit -m "$(cat <<EOF
release(${CALVER}): socialhome / socialhome_early add-ons

Bumps both add-ons to ${CALVER}. Pins SOCIALHOME_VERSION to
${LATEST_SH}; CUSTOM_COMPONENT_VERSION <stays at | moves to> ${LATEST_INT}.

<one line per other change, if any>
EOF
)"
git push -u origin release/${CALVER}

gh pr create --base main --head release/${CALVER} \
  --title "release(${CALVER}): socialhome / socialhome_early add-ons" \
  --body "$(cat <<EOF
## Summary
- Bumps both add-ons to \`${CALVER}\`.
- \`SOCIALHOME_VERSION\` <stays at | →> \`${LATEST_SH}\`.
- \`CUSTOM_COMPONENT_VERSION\` <stays at | →> \`${LATEST_INT}\`.
- <other changes, if any>
EOF
)"
```

Give the user the PR URL and stop. Merging publishes the release, so
that is the user's call — don't merge for them.

### 6 — Clean up after the merge

Once the user says it is merged, verify before deleting anything:

```sh
gh pr view release/${CALVER} --json state --jq .state   # must print MERGED
git checkout main
git pull --ff-only --prune origin main
git branch -D release/${CALVER}
```

`-D` is needed because squash merges leave the branch looking unmerged;
only use it after the `MERGED` check. If the remote branch still
exists, delete it with `git push origin --delete release/${CALVER}`.
