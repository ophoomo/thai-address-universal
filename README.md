<p align="center">
  <img src="https://github.com/ophoomo/thai-address-universal/raw/master/thai-address-universal.svg" width="100%" />
</p>

<p align="center">
    <a href="https://www.npmjs.com/package/thai-address-universal">
    <img src="https://img.shields.io/npm/v/thai-address-universal" alt="NPM Version">
    </a>
    <a href="https://github.com/ophoomo/thai-address-universal/actions">
    <img src="https://img.shields.io/github/actions/workflow/status/ophoomo/thai-address-universal/publish.yaml" alt="GitHub Actions Workflow Status">
    </a>
    <a href="https://codecov.io/github/ophoomo/thai-address-universal/graph/badge.svg?token=POBBK8A3FD">
    <img src="https://codecov.io/github/ophoomo/thai-address-universal/graph/badge.svg?token=POBBK8A3FD" alt="codecov">
    </a>
</p>

Thai Address Universal is a library developed from [thai-address-database](https://github.com/Sellsuki/thai-address-database), rewritten to fully support usage with TypeScript 🖥️✨. This allows for efficient use and ensures accurate type-checking ✅.

This library includes various functions that assist in searching for address data in Thailand 🇹🇭 from multiple types, and it can also extract address information from a full address string conveniently and accurately 🏠🔍.

<p align="center">
<a href="https://ophoomo.github.io/thai-address-universal/">📄 Documentation</a>
</p>

## 🛠️ Installation

```bash
npm install thai-address-universal --save
```

```html
<script src="https://cdn.jsdelivr.net/npm/thai-address-universal/dist/umd/index.js"></script>
```

## 👨‍💻 Example

```typescript
import { getProvinceAll } from 'thai-address-universal';
const getProvince = async () => {
    const provinces = await getProvinceAll();
    console.log(provinces);
};
getProvince();
```

```html
<script src="https://cdn.jsdelivr.net/npm/thai-address-universal/dist/umd/index.js"></script>
<script>
    const getProvince = async () => {
        const provinces = await ThaiAddressUniversal.getProvinceAll();
        console.log(provinces);
    };
    getProvince();
</script>
```

## ✨ Features

```typescript
getDatabase (): IExpanded[]
```

```typescript
getGeoMode (): boolean
```

```typescript
setGeoMode (status: boolean): Promise<void>
```

```typescript
getEngMode (): boolean
```

```typescript
setEngMode (status: boolean): Promise<void>
```

```typescript
getProvinceAll (): Promise<string[]>
```

```typescript
getDistrictByProvince (province: string): Promise<string[]>
```

```typescript
getSubDistrictByDistrict (district: string): Promise<string[]>
```

```typescript
getPostalCodeBySubDistrict (sub_district: string): Promise<string[]>
```

```typescript
searchAddressByProvince (searchStr: string, maxResult?: number): Promise<IExpanded[]>
```

```typescript
searchAddressByDistrict (searchStr: string, maxResult?: number): Promise<IExpanded[]>
```

```typescript
searchAddressBySubDistrict (searchStr: string, maxResult?: number): Promise<IExpanded[]>
```

```typescript
searchAddressByPostalCode (searchStr: string | number, maxResult?: number): Promise<IExpanded[]>
```

```typescript
splitAddress (fullAddress: string): Promise<IExpanded | null>
```

```typescript
translateWord (word: string): Promise<string>
```

## ⚠️ Breaking changes in v3.0.0

v3.0.0 replaces the address dataset. Earlier versions used the raw database
from [earthchie/jquery.Thailand.js](https://github.com/earthchie/jquery.Thailand.js/).
It had many errors in its codes, names and postal codes. The data is now
rebuilt from
[thailand-geography-json](https://github.com/thailand-geography-data/thailand-geography-json)
(MIT):

- administrative codes and Thai names follow the Department of Provincial
  Administration (DOPA): 77 provinces, 928 districts, 7,436 sub-districts;
- postal codes follow the Thailand Post list
  "รหัสไปรษณีย์ทั่วประเทศ จำแนกตามท้องที่".

Claude (Anthropic's AI assistant) helped check the old data, compare it with
the new source, and review the English names. Where the new source looked
wrong, its spelling was not used (e.g. `Ratchathewi` is kept).

What may affect your code:

- **Geocodes changed.** Every sub-district now has a unique 6-digit code
  that starts with its district code. Codes that were missing (`""`),
  duplicated, or under the wrong district are fixed. Bueng Kan is now `38`
  (was `97`). If you stored codes from v2, look them up again.
- **Thai names corrected.** For example: จักรวรรดิ์ → จักรวรรดิ, วังหงษ์ → วังหงส์,
  ไผ่จำศีล → ไผ่จำศิล, สวก → บ่อสวก, โพธิ์ไพศาล → โพธิไพศาล.
- **Sub-districts added and removed.** New Bangkok khwaeng (รัชดาภิเษก, พญาไท,
  พระโขนงใต้, บางบอนเหนือ, บางบอนใต้, คลองบางบอน) replace the old ones. The 43
  island entries in Chumphon (เกาะ…) were removed because they are not
  sub-districts and had no postal code.
- **Postal codes updated for 131 sub-districts.** Missing codes were added and
  old codes were replaced. Some codes are no longer listed for a
  sub-district, so a lookup with them no longer finds it, e.g.
  `77160` for ปราณบุรี, `10250` for หัวหมาก, `10303` for สวนจิตรลดา.
- **English names corrected (338 names).** Badly romanised names now use the
  official spelling, e.g. `Nam` → `Nam Pat`, `Satn` → `Sathon`,
  `Snam Chai Khet` → `Sanam Chai Khet`, `Lumpini` → `Lumphini`,
  `Nakhonratchasima` → `Nakhon Ratchasima`, `Suphanburi` → `Suphan Buri`.
  Searches and `splitAddress` calls that use the old spelling may no longer
  match.
- **Result order changed.** Results are now ordered by geocode. Do not depend
  on the order of search results.

## 🆕 New in v2.2.0

### Structured directory

Returns entries carrying **both languages and the official geocode**
(`AddressEntry = { nameTh, nameEn, code, postalCode? }`), independent of the
global `setEngMode` / `setGeoMode` switches. Every function accepts the
parent's Thai name, English name, or numeric code.

```typescript
getProvinces (): Promise<AddressEntry[]>
```

All 77 provinces — e.g. `{ nameTh: 'เชียงใหม่', nameEn: 'Chiang Mai', code: '50' }`.

```typescript
getDistricts (province: string): Promise<AddressEntry[]>
```

Districts of `province` (given as a name in either language, or a 2-digit code).

```typescript
getSubDistricts (district: string): Promise<AddressEntry[]>
```

Sub-districts of `district`, each including its `postalCode`.

```typescript
getByGeocode (code: string): Promise<AddressEntry | null>
```

Looks up a single unit by its exact geocode; the length of `code` (2 / 4 / 6)
selects the level. `null` for an unknown code.

### Validation

```typescript
validateAddress (
    input: { province?; district?; subDistrict?; postalCode? },
    options?: { language?: 'thai' | 'eng' },
): Promise<{ valid: boolean; errors: Record<string, string>; match?: IExpanded }>
```

Checks that the given parts exist **and belong together** (a district that sits
in the province, a postal code that serves the sub-district, …). Only the
fields you pass are checked, so it works on a partially filled form; the chain
stops at the first inconsistent field and names it in `errors`.
`sub_district` / `postal_code` are accepted too, so a `splitAddress` result can
be passed straight in. `language` defaults to the script the names are written
in (Latin-only → English, otherwise Thai).

```typescript
await validateAddress({ province: 'เชียงใหม่', district: 'หาดใหญ่' });
// { valid: false, errors: { district: 'District "หาดใหญ่" is not in province "เชียงใหม่"' } }
```

### Formatting

```typescript
formatAddress (
    parts: { address?; subDistrict?; district?; province?; postalCode? },
    options?: { language?: 'thai' | 'eng'; prefix?: boolean; separator?: string },
): string
```

The inverse of `splitAddress` — assembles one address string (synchronous, no
data load). Blank parts are skipped; Bangkok automatically switches to
แขวง / เขต and drops the province word. `prefix` defaults to `true` in Thai and
`false` in English, where addresses conventionally list the bare names.
`language` defaults to the script the names are written in (Latin-only →
English, otherwise Thai), and `sub_district` / `postal_code` are accepted as
aliases, so `formatAddress(await splitAddress(text))` works in either mode.
`splitAddress` reads back every style `formatAddress` writes, including the
English `Tambon` / `Amphoe` / `Changwat` (`Khwaeng` / `Khet`) words.

```typescript
formatAddress({
    address: '99/9',
    subDistrict: 'ศรีภูมิ',
    district: 'เมืองเชียงใหม่',
    province: 'เชียงใหม่',
    postalCode: '50200',
});
// "99/9 ตำบลศรีภูมิ อำเภอเมืองเชียงใหม่ จังหวัดเชียงใหม่ 50200"
```

### Warm-up

```typescript
preload (options?: { language?: 'thai' | 'eng' | 'both'; geo?: boolean }): Promise<void>
```

Fetches the data chunks ahead of time so the first real lookup does not wait on
the network. Never changes the active language or geo mode — e.g. call it when
an address form mounts.

> Full per-symbol API reference (generated from the source): <https://ophoomo.github.io/thai-address-universal/>
> — see also [`llms.txt`](./llms.txt) for a condensed, example-heavy overview.

## 🙏 Acknowledgements

I would like to extend my deepest thanks to:

- **Sellsuki** [thai-address-database](https://github.com/Sellsuki/thai-address-database)

- **Bangmod Cloud** [thai-address-database](https://github.com/bangmodcloud/thai-address-database)

- **Earthchie** [jquery.Thailand.js](https://github.com/earthchie/jquery.Thailand.js/) — the address data used up to v2.x

- **thailand-geography-data** [thailand-geography-json](https://github.com/thailand-geography-data/thailand-geography-json) — the address data used from v3.0.0

Your contributions, whether big or small, have made this project what it is today. Thank you for your support and inspiration! 🎉

## 🤝 Contact

📧 For questions or support, please reach out to us at [me@thanaphoom.dev](mailto:me@thanaphoom.dev).

Thank you for using Thai Address Universal!
We hope you find it useful and look forward to your contributions. 🙌
