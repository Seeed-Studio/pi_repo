Seeed deb Package Repository for Embedded Linux Platform
==============================================

<https://seeed-studio.github.io/pi_repo/>

| Codename  | Architecture    | Status                                   | Signed with   |
| :-------: | :-------------: | :--------------------------------------: | :-----------: |
| stretch   | armhf           | frozen (2019, legacy)                    | 4A3BF8AC      |
| bionic    | arm64           | frozen (2019, legacy)                    | 4A3BF8AC      |
| mendel    | arm64           | frozen (2019, legacy)                    | 4A3BF8AC      |
| bookworm  | arm64, armhf    | **active** (since 2026-12)               | 266A668B2BF2698C |
| trixie    | arm64, armhf    | **active** (since 2026-12)               | 266A668B2BF2698C |

Active suites currently provide `libbmi088` and `libbma456` (native C
libraries loaded at runtime by `grove_6_axis_accel_gyro_bmi088.py` and
`grove_step_counter_bma456.py` in [grove.py]). The packages are built
against old glibc and are forward-compatible: `libbmi088` needs only
`libc6 >= 2.17` (arm64) / `>= 2.4` (armhf), `libbma456` has no
dependencies beyond libc.

## Usage (Bookworm / Trixie)

```shell
# 1. Add the signing key (new key, signs bookworm + trixie)
sudo install -d /etc/apt/keyrings
curl -fsSL https://seeed-studio.github.io/pi_repo/seeed-pi-repo-2026.gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/seeed-pi-repo-2026.gpg

# 2. Add the repository (pick your OS codename: bookworm or trixie)
echo "deb [arch=arm64,armhf signed-by=/etc/apt/keyrings/seeed-pi-repo-2026.gpg] \
https://seeed-studio.github.io/pi_repo/ bookworm main" \
  | sudo tee /etc/apt/sources.list.d/seeed.list

# 3. Install
sudo apt update
sudo apt install libbmi088 libbma456
```

Notes:
- Do **not** use `apt-key add` — it was deprecated in Bookworm and removed
  in Trixie (apt 3.0).
- The legacy `stretch` / `bionic` / `mendel-beaker` suites are frozen.
  Their `InRelease` files keep verifying against the old key
  (`public.key`, RSA-4096, created 2017, no expiry), so existing legacy
  users are unaffected. New installs should use the active suites above.
- `public.key` (old key) is kept for the frozen suites; the active suites
  are signed with `seeed-pi-repo-2026.gpg` (key `266A668B2BF2698C`,
  fingerprint `31C187880FFB20E29D54BFFA266A668B2BF2698C`).

## How to publish (maintainers)

The repo is served by GitHub Pages straight from the `master` branch, so
publishing = regenerate `dists/` with aptly, commit, push.

```shell
# Import the signing key (backup: Seeed internal, also in GitHub Secrets)
gpg --import <private key of 266A668B2BF2698C>

W=<workdir>                          # any dir, see aptly.conf below
mkdir -p $W
cat > $W/aptly.conf <<EOF
{ "rootDir": "$W", "architectures": ["arm64","armhf"],
  "dependencyFollowSuggests": false, "dependencyFollowRecommends": false,
  "dependencyFollowAllVariants": false, "dependencyFollowSource": false,
  "gpgDisableSign": false, "gpgDisableVerify": true,
  "skipContents": false, "skipBz2": false }
EOF

# Add packages (e.g. new .debs built elsewhere or picked from pool/)
aptly -config=$W/aptly.conf repo create -distribution=bookworm \
  -component=main -architectures="arm64,armhf" seeed-pi
aptly -config=$W/aptly.conf repo add seeed-pi <dir-with-debs>

# Publish each suite with the new key
for dist in bookworm trixie; do
  aptly -config=$W/aptly.conf -batch -gpg-key=266A668B2BF2698C \
    publish repo -distribution=$dist -component=main \
    -architectures="arm64,armhf" -origin="seeed-studio.github.io" \
    -label="seeed-studio.github.io" seeed-pi
done

# Sync back into this clone and commit
cp -a $W/public/dists/bookworm $W/public/dists/trixie dists/
# (if packages are new: also sync $W/public/pool/ entries)
git add dists pool db conf README.md
git commit -m "publish: <what changed>"
git push origin master        # GitHub Pages updates within minutes
```

Sign the old suites with the old key only if you deliberately republish
them; otherwise leave `dists/stretch`, `dists/bionic` and
`dists/mendel-beaker` untouched so legacy signatures stay valid.

## History

- 2019-04/10: original aptly publishes (stretch, mendel-beaker, bionic),
  signed with key `BB8F40F3` (signing subkey `4A3BF8AC`), private key
  kept on the maintainer's machine and since lost.
- 2026-12: resumed publishing with a new key `266A668B2BF2698C` —
  added `bookworm` and `trixie` suites (arm64 + armhf) for current
  Raspberry Pi OS, in response to
  [Seeed-Studio/grove.py#84](https://github.com/Seeed-Studio/grove.py/issues/84).
