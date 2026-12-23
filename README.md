# diary-store-data

Signed place-candidate packs built from Korea's public store directory, for a
personal diary app. The repository holds no code and no personal data: only
this notice and the release files.

## Source

- **Data:** 소상공인시장진흥공단 상가(상권)정보 (Small Enterprise and Market
  Service, commercial district store information), published on the Public
  Data Portal as dataset 15083033: <https://www.data.go.kr/data/15083033/fileData.do>
- **Licence:** 이용허락범위 제한 없음 (no restriction on use). See
  [ATTRIBUTION.md](ATTRIBUTION.md).

The packs keep each store's id, its name with the branch name, a coarse
business category and its position. Every other column (addresses, building
and lot numbers, and so on) is dropped, and stores are grouped by map region.

## Releases

| Release tag     | What it holds                                                    |
|-----------------|------------------------------------------------------------------|
| `sbiz-YYYY-MM`  | One data release: `root.json`, `root.sig.json`, `shard-*.json`, `region-*.sbz` |
| `sbiz-latest`   | `latest.json`: a signed pointer to the newest data release      |

A data release is never changed after upload. A new quarter gets a new tag,
and `latest.json` is replaced to point at it.

Every file is checked before use: `latest.json` and `root.json` carry Ed25519
signatures, and each shard and region file is pinned by its length and
SHA-256 in the file above it. The app downloads anonymously over HTTPS and
sends nothing about the person or where they are beyond which region files it
asks for.
