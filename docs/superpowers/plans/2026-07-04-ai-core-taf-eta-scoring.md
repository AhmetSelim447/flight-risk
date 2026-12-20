# AI Core v2 — TAF Zaman-Pencereli Parse + ETA-Bazlı Skorlama Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Uçuş risk raporunu "şu anki DEP METAR'ı"nı skorlayan bir sistemden, ETD anındaki kalkış koşullarını VE ETA anındaki varış koşullarını (TAF zaman pencerelerinden) skorlayan iki-bacaklı bir sisteme dönüştürmek.

**Architecture:** TAF ham metni `metar-taf-parser` kütüphanesiyle tarihli koşul pencerelerine çevrilir (`apps/api/src/lib/taf.ts`). ETA, great-circle mesafe + sabit seyir hızından hesaplanır (`apps/api/src/lib/eta.ts`). Mevcut kural motoru (`riskScore`) değiştirilmeden iki kez çağrılır (DEP bacağı, ARR bacağı); yeni `combineLegRisks` en-kötü-bacak-baskın birleştirme yapar. Tüm orkestrasyon, `index.ts`'teki `buildBrief`'ten çıkarılan saf ve test edilebilir `computeRouteRisk` fonksiyonunda toplanır (`apps/api/src/lib/brief-risk.ts`). Sınıf eşikleri tek kaynağa (shared constants, 40/70) indirilir ve tek-faktör sınıf tabanları (crosswind limit aşımı, çok düşük görüş, TS) eklenir.

**Tech Stack:** TypeScript (CommonJS, Node 22), Express, npm workspaces monorepo, `metar-taf-parser` (yeni bağımlılık), Vitest (yeni test runner), Zod (mevcut).

## Global Constraints

- Monorepo npm workspaces kullanır; workspace adları: `api` (apps/api), `mobile` (apps/mobile), `@flight-risk/shared` (packages/shared). Kök dizinden `npm install <pkg> -w api` ile kur.
- `apps/api` **CommonJS**'tir (`"type": "commonjs"`). ESM-only paket kullanılamaz; Task 3'te doğrulama adımı var.
- `packages/shared` değişikliklerinden sonra `npm run build --workspace @flight-risk/shared` çalıştırılmalı (api, `dist/` üzerinden tüketir).
- Kural motoru **açıklanabilir kalmalı**: her puan katkısının Türkçe bir `reason` karşılığı olmalı. LLM hiçbir koşulda skoru değiştiremez (PROJECT_BRAIN kuralı).
- Mevcut `BriefResponse` alanları **kaldırılamaz veya yeniden adlandırılamaz** — web ve mobil istemciler tüketiyor. Tüm tip değişiklikleri additive (yeni opsiyonel alanlar) olmalı.
- Risk sınıf eşikleri kanonik değerleri: `yellow >= 40`, `red >= 70` (index.ts'in mevcut davranışı; shared'daki 30/70 buna hizalanacak).
- Testler `apps/api` içinde Vitest ile koşar: `npm test -w api`. Her task kendi test döngüsünü içerir; test yazmadan implementasyon yazma (TDD).
- Commit mesajları İngilizce, conventional-commit formatında (`feat:`, `test:`, `refactor:`, `docs:`).
- `services/nlp` (FastAPI/Python) bu planda **değiştirilmez**. `/ai/risk/predict`'e giden `ruleScore` alanı zaten `riskFinal.score`'dan beslendiği için yeni birleşik skor otomatik akar.
- Ağ çağrısı yapan kod test edilmez; testler yalnızca saf fonksiyonları hedefler. `buildBrief` içindeki fetch zinciri olduğu gibi kalır.

---

### Task 1: Vitest test altyapısı + mevcut kural motoru için karakterizasyon testleri

Mevcut `riskScore` davranışını değiştirmeden önce kilitle. Bu testler Task 2'de eşik değişince bilinçli olarak güncellenecek — o yüzden önce mevcut davranışı belgeliyoruz.

**Files:**
- Modify: `apps/api/package.json` (test script + vitest devDependency)
- Test: `apps/api/test/risk.test.ts`

**Interfaces:**
- Consumes: `riskScore`, `windComponents` from `apps/api/src/lib/risk.ts` (mevcut)
- Produces: çalışan `npm test -w api` komutu; sonraki tüm task'lar buna dayanır.

- [ ] **Step 1: Vitest'i kur**

Kök dizinden:

```bash
npm install -D vitest -w api
```

`apps/api/package.json` scripts bloğuna ekle:

```json
"test": "vitest run",
"test:watch": "vitest"
```

Not: mevcut `test:notam` / `test:notam:live` scriptlerine dokunma; onlar ts-node smoke scriptleri olarak kalır.

- [ ] **Step 2: Karakterizasyon testlerini yaz**

`apps/api/test/risk.test.ts`:

```typescript
import { describe, it, expect } from "vitest";
import { riskScore, windComponents } from "../src/lib/risk";

describe("windComponents", () => {
  it("computes pure headwind when wind aligned with runway", () => {
    const { head, cross } = windComponents(270, 270, 20);
    expect(head).toBe(20);
    expect(cross).toBe(0);
  });

  it("computes pure crosswind at 90 degrees", () => {
    const { head, cross } = windComponents(270, 180, 20);
    expect(head).toBe(0);
    expect(cross).toBe(20);
  });

  it("returns zeros when wind data missing", () => {
    expect(windComponents(270, undefined, undefined)).toEqual({ head: 0, cross: 0 });
  });
});

describe("riskScore (characterization)", () => {
  it("scores CAVOK calm conditions as green with score 0", () => {
    const r = riskScore({ vis: 9999, ceiling: undefined, wx: [], head: 10, cross: 2, notamCritical: 0 });
    expect(r.score).toBe(0);
    expect(r.class).toBe("green");
  });

  it("scores low vis + low ceiling + fog heavily", () => {
    const r = riskScore({ vis: 800, ceiling: 200, wx: ["FG"], head: 5, cross: 3, notamCritical: 0 });
    // vis<1500 → 28, ceiling<600 → 24, wx present → 2, combo vis<3000+ceiling<1000 → 6
    expect(r.score).toBe(60);
    expect(r.reasons).toContain("Düşük görüş");
    expect(r.reasons).toContain("Düşük tavan");
  });

  it("scores crosswind above limit", () => {
    const r = riskScore({ vis: 9999, wx: [], head: 0, cross: 18, crossLimit: 15, notamCritical: 0 });
    // ratio 1.2 → "> 1.0" branch → 22
    expect(r.score).toBe(22);
    expect(r.reasons.some((x) => x.includes("Crosswind limit üstünde"))).toBe(true);
  });

  it("scores convective weather", () => {
    const r = riskScore({ vis: 9999, wx: ["TS", "RA"], head: 10, cross: 0, notamCritical: 0 });
    expect(r.score).toBe(18);
    expect(r.reasons).toContain("Konvektif hava olayı");
  });

  it("uses default crosswind limit 15 when not provided", () => {
    const a = riskScore({ vis: 9999, wx: [], head: 0, cross: 13, notamCritical: 0 });
    // 13/15 = 0.867 → ">= 0.85" branch → 12
    expect(a.score).toBe(12);
  });
});
```

- [ ] **Step 3: Testleri koş, hepsinin geçtiğini doğrula**

Run: `npm test -w api`
Expected: 8 test PASS. (Bunlar karakterizasyon testleri — mevcut davranışı doğruluyorlar, kırmızı-yeşil döngüsü yok.) Eğer bir beklenti tutmuyorsa `risk.ts`'i değil, testteki beklenen sayıyı gerçek çıktıya göre düzelt ve neden farklı olduğunu commit mesajına yaz.

- [ ] **Step 4: Commit**

```bash
git add apps/api/package.json apps/api/test/risk.test.ts package-lock.json
git commit -m "test: add vitest and characterization tests for rule engine"
```

---

### Task 2: Sınıf eşiklerini tek kaynağa indir + tek-faktör sınıf tabanları

Bugün `apps/api/src/lib/risk.ts:160` sınıfları 30/70 ile, `apps/api/src/index.ts:1363-1364` ise 40/70 ile hesaplıyor ve index.ts'inki kazanıyor. Shared'daki `RISK_THRESHOLDS` da 30/70. Kanonik: **40/70**, tek kaynak shared. Ayrıca toplama-doygunluğu sorununa karşı: tek başına uçuş kararını etkileyecek faktörler skor toplamından bağımsız sınıf tabanı koyar.

**Files:**
- Modify: `packages/shared/src/constants.ts`
- Modify: `apps/api/src/lib/risk.ts`
- Modify: `apps/api/test/risk.test.ts` (yeni davranış testleri ekle)

**Interfaces:**
- Consumes: `RISK_THRESHOLDS` from `@flight-risk/shared`
- Produces: `riskScore` artık `{ score, class, reasons, floors: string[] }` döner. `classifyScore(score: number): "green" | "yellow" | "red"` export edilir. Task 5 ve 6 bunları kullanır.

- [ ] **Step 1: Yeni davranış için failing testleri yaz**

`apps/api/test/risk.test.ts` dosyasına ekle:

```typescript
import { classifyScore } from "../src/lib/risk";

describe("classifyScore (canonical thresholds 40/70)", () => {
  it("maps 39 to green, 40 to yellow, 69 to yellow, 70 to red", () => {
    expect(classifyScore(39)).toBe("green");
    expect(classifyScore(40)).toBe("yellow");
    expect(classifyScore(69)).toBe("yellow");
    expect(classifyScore(70)).toBe("red");
  });
});

describe("riskScore single-factor class floors", () => {
  it("floors class to yellow when crosswind exceeds limit even if total score is green", () => {
    const r = riskScore({ vis: 9999, wx: [], head: 5, cross: 18, crossLimit: 15, notamCritical: 0 });
    // score 22 (< 40) ama limit aşımı → en az yellow
    expect(r.score).toBeLessThan(40);
    expect(r.class).toBe("yellow");
    expect(r.floors.some((f) => f.includes("Crosswind"))).toBe(true);
  });

  it("floors class to yellow when visibility is below 800 m", () => {
    const r = riskScore({ vis: 700, wx: [], head: 10, cross: 0, notamCritical: 0 });
    expect(r.class === "yellow" || r.class === "red").toBe(true);
    expect(r.floors.some((f) => f.includes("görüş"))).toBe(true);
  });

  it("floors class to yellow when thunderstorm present", () => {
    const r = riskScore({ vis: 9999, wx: ["TS"], head: 10, cross: 0, notamCritical: 0 });
    expect(r.class === "yellow" || r.class === "red").toBe(true);
  });

  it("does not floor a clean flight", () => {
    const r = riskScore({ vis: 9999, wx: [], head: 10, cross: 2, notamCritical: 0 });
    expect(r.class).toBe("green");
    expect(r.floors).toEqual([]);
  });
});
```

- [ ] **Step 2: Testlerin fail ettiğini doğrula**

Run: `npm test -w api`
Expected: FAIL — `classifyScore` export edilmiyor, `floors` alanı yok.

- [ ] **Step 3: Shared constants'ı güncelle**

`packages/shared/src/constants.ts` — ilk satırı değiştir:

```typescript
// Kanonik risk sınıf eşikleri: score < GREEN_MAX → green, < RED_MIN → yellow, aksi red
export const RISK_THRESHOLDS = { GREEN: 40, YELLOW: 70 } as const;
```

Sonra shared'ı derle:

```bash
npm run build --workspace @flight-risk/shared
```

- [ ] **Step 4: risk.ts'i güncelle**

`apps/api/src/lib/risk.ts` — dosyanın başına import ekle:

```typescript
import { RISK_THRESHOLDS } from "@flight-risk/shared";

export function classifyScore(score: number): "green" | "yellow" | "red" {
  if (score >= RISK_THRESHOLDS.YELLOW) return "red";
  if (score >= RISK_THRESHOLDS.GREEN) return "yellow";
  return "green";
}
```

`riskScore` fonksiyonunun sonundaki şu bloğu:

```typescript
  score = Math.max(0, Math.min(100, score));

  const cls = score <= 30 ? "green" : score <= 70 ? "yellow" : "red";

  return {
    score,
    class: cls as "green" | "yellow" | "red",
    reasons,
  };
```

şununla değiştir:

```typescript
  score = Math.max(0, Math.min(100, score));

  let cls = classifyScore(score);

  // Tek-faktör sınıf tabanları: toplam skor düşük olsa bile tek başına
  // operasyonel karar gerektiren faktörler sınıfı en az yellow yapar.
  const floors: string[] = [];

  if (crossRatio > 1.0) {
    floors.push(`Crosswind limit aşımı tek başına dikkat gerektirir (${inp.cross}kt > ${effectiveCrossLimit}kt)`);
  }
  if (inp.vis != null && inp.vis < 800) {
    floors.push(`Çok düşük görüş tek başına dikkat gerektirir (${inp.vis} m)`);
  }
  if (/(^|\s)(TS|CB)(\s|$)/.test(` ${wxStr} `)) {
    floors.push("Konvektif aktivite tek başına dikkat gerektirir");
  }

  if (floors.length > 0 && cls === "green") {
    cls = "yellow";
  }

  return {
    score,
    class: cls,
    reasons,
    floors,
  };
```

Not: `crossRatio` fonksiyon içinde zaten tanımlı (satır ~90). `inp.wx` zaten `wxStr`'a normalize edilmiş durumda.

- [ ] **Step 5: index.ts'teki mükerrer eşiği tek kaynağa bağla**

`apps/api/src/index.ts` — import satırlarına ekle (satır 21 civarı, mevcut `./lib/risk` importunu genişlet):

```typescript
import { windComponents, riskScore, classifyScore } from "./lib/risk";
```

(Mevcut import neyi içeriyorsa koru, `classifyScore`'u ekle.)

Satır 1363-1364'teki:

```typescript
  const finalClass: "green" | "yellow" | "red" =
    finalScore >= 70 ? "red" : finalScore >= 40 ? "yellow" : "green";
```

şununla değiştir:

```typescript
  const finalClass = classifyScore(finalScore);
```

- [ ] **Step 6: Testleri koş**

Run: `npm test -w api`
Expected: Tüm testler PASS. Task 1'deki karakterizasyon testlerinden `riskScore` dönüş şekli değişmediği için (yalnızca `floors` eklendi) hiçbiri kırılmamalı. Kırılan varsa dönüş şeklini bozmuşsun demektir — düzelt.

- [ ] **Step 7: Commit**

```bash
git add packages/shared/src/constants.ts apps/api/src/lib/risk.ts apps/api/src/index.ts apps/api/test/risk.test.ts
git commit -m "feat: unify risk class thresholds at 40/70 and add single-factor class floors"
```

---

### Task 3: TAF zaman-penceresi parser'ı (`lib/taf.ts`)

TAF ham metnini `metar-taf-parser` ile parse edip, verilen bir UTC anındaki beklenen koşulları mevcut `ParsedMet` şemasına (vis metre, ceiling feet, wx kodları, rüzgar) indirger. TEMPO/PROB pencereleri **kötümser birleştirme** ile uygulanır: min görüş, min tavan, wx birleşimi, max rüzgar — risk aracı için doğru varsayım budur.

**Files:**
- Create: `apps/api/src/lib/taf.ts`
- Test: `apps/api/test/taf.test.ts`
- Modify: `apps/api/package.json` (yeni dependency)

**Interfaces:**
- Consumes: `ParsedMet` type from `apps/api/src/lib/met.ts` (mevcut, export ediliyor)
- Produces:
  - `parseTafConditionsAt(rawTaf: string, issuedAtIso: string, whenIso: string): TafConditions | null`
  - `type TafConditions = ParsedMet & { window: { fromIso: string; toIso: string }; pessimistic: boolean }`
  - Task 5 (`brief-risk.ts`) bu fonksiyonu çağırır.

- [ ] **Step 1: Kütüphaneyi kur ve CJS uyumluluğunu doğrula**

```bash
npm install metar-taf-parser -w api
```

Doğrulama (zorunlu): `node_modules/metar-taf-parser/package.json` dosyasını aç ve `exports` alanında `require` girdisi olduğunu VEYA `main` alanının `.cjs`/CommonJS bir dosyayı gösterdiğini kontrol et. Ayrıca `node -e "const m = require('metar-taf-parser'); console.log(typeof m.parseTAFAsForecast, typeof m.getCompositeForecastForDate)"` çalıştır — çıktı `function function` olmalı.

Eğer `require` başarısız olursa (ESM-only): bu task'ı durdur ve wrapper'ı şu şekilde kur: kütüphaneyi lazy-load eden `let libPromise = new Function("s", "return import(s)")("metar-taf-parser")` deseniyle async bir `parseTafConditionsAtAsync` yaz, aşağıdaki tüm fonksiyon gövdesi aynı kalır; Task 5'te çağrı `await` ile yapılır. (TS'in CJS modunda `import()`'u `require`'a çevirmesini bu desen engeller.)

Ayrıca `node_modules/metar-taf-parser/dist/**/*.d.ts` içinden şu tiplerin gerçek adlarını doğrula: `parseTAFAsForecast`, `getCompositeForecastForDate`, forecast öğelerindeki `visibility`, `clouds`, `weatherConditions`, `wind`, `verticalVisibility` alan adları. Aşağıdaki wrapper defensive yazıldı ama alan adı farklıysa wrapper'ı d.ts'e göre uyarla — testler gerçek TAF stringleriyle pinlendiği için sapma anında yakalanır.

- [ ] **Step 2: Failing testleri yaz**

`apps/api/test/taf.test.ts`:

```typescript
import { describe, it, expect } from "vitest";
import { parseTafConditionsAt } from "../src/lib/taf";

// Gerçekçi LTFM tarzı TAF: gündüz iyi, akşam BECMG ile bozulma, gece TEMPO sis
const TAF_FOG =
  "TAF LTFM 040800Z 0409/0515 24012KT 9999 SCT035 " +
  "BECMG 0418/0420 VRB03KT 4000 BR BKN008 " +
  "TEMPO 0500/0506 0800 FG VV002 " +
  "BECMG 0508/0510 15008KT 9999 SCT030";
const ISSUED = "2026-07-04T08:00:00Z";

const TAF_TS =
  "TAF LTAC 041000Z 0412/0518 21010KT 9999 SCT040 " +
  "TEMPO 0415/0420 VRB15G25KT 3000 TSRA BKN010CB";
const TS_ISSUED = "2026-07-04T10:00:00Z";

describe("parseTafConditionsAt", () => {
  it("returns base conditions during the initial clean period", () => {
    const c = parseTafConditionsAt(TAF_FOG, ISSUED, "2026-07-04T12:00:00Z");
    expect(c).not.toBeNull();
    expect(c!.vis).toBe(9999);
    expect(c!.ceiling).toBeUndefined(); // SCT tavan sayılmaz
    expect(c!.wind_spd).toBe(12);
    expect(c!.wind_dir).toBe(240);
  });

  it("applies BECMG deterioration after the change window", () => {
    const c = parseTafConditionsAt(TAF_FOG, ISSUED, "2026-07-04T22:00:00Z");
    expect(c).not.toBeNull();
    expect(c!.vis).toBe(4000);
    expect(c!.ceiling).toBe(800); // BKN008
    expect(c!.wx).toContain("BR");
  });

  it("merges TEMPO pessimistically inside its window (fog + vertical visibility)", () => {
    const c = parseTafConditionsAt(TAF_FOG, ISSUED, "2026-07-05T03:00:00Z");
    expect(c).not.toBeNull();
    expect(c!.vis).toBe(800);      // min(4000, 800)
    expect(c!.ceiling).toBe(200);  // min(BKN008=800, VV002=200)
    expect(c!.wx).toContain("FG");
    expect(c!.pessimistic).toBe(true);
  });

  it("does not apply TEMPO outside its window", () => {
    const c = parseTafConditionsAt(TAF_FOG, ISSUED, "2026-07-05T08:00:00Z");
    expect(c).not.toBeNull();
    expect(c!.vis).toBe(4000); // hâlâ BECMG-sonrası dönem; TEMPO bitti (ikinci BECMG 08-10 arasında tamamlanır)
  });

  it("captures thunderstorm TEMPO with gusting wind", () => {
    const c = parseTafConditionsAt(TAF_TS, TS_ISSUED, "2026-07-04T17:00:00Z");
    expect(c).not.toBeNull();
    expect(c!.vis).toBe(3000);
    expect(c!.wx?.join(" ")).toMatch(/TS/);
    expect(c!.gust).toBe(25);
    expect(c!.ceiling).toBe(1000); // BKN010CB
  });

  it("returns null when the requested time is outside TAF validity", () => {
    const c = parseTafConditionsAt(TAF_FOG, ISSUED, "2026-07-06T12:00:00Z");
    expect(c).toBeNull();
  });

  it("returns null for garbage input instead of throwing", () => {
    expect(parseTafConditionsAt("NOT A TAF", ISSUED, "2026-07-04T12:00:00Z")).toBeNull();
  });
});
```

- [ ] **Step 3: Testlerin fail ettiğini doğrula**

Run: `npm test -w api`
Expected: FAIL — `../src/lib/taf` modülü yok.

- [ ] **Step 4: Wrapper'ı implemente et**

`apps/api/src/lib/taf.ts`:

```typescript
// apps/api/src/lib/taf.ts
// TAF ham metnini zaman-pencereli koşullara çevirir ve verilen UTC anındaki
// beklenen koşulları ParsedMet şemasına indirger.
// TEMPO/PROB pencereleri kötümser birleştirilir: min görüş, min tavan,
// wx birleşimi, max rüzgar. Risk değerlendirmesi için doğru varsayım budur.
import { parseTAFAsForecast, getCompositeForecastForDate } from "metar-taf-parser";
import type { ParsedMet } from "./met";

export type TafConditions = ParsedMet & {
  window: { fromIso: string; toIso: string };
  pessimistic: boolean;
};

const SM_TO_M = 1609.34;
const CEILING_QUANTITIES = new Set(["BKN", "OVC"]);

function visToMeters(visibility: any): number | undefined {
  if (!visibility) return undefined;
  const value = Number(visibility.value);
  if (!Number.isFinite(value)) return undefined;

  const unit = String(visibility.unit ?? "m").toUpperCase();
  const meters = unit.includes("SM") ? Math.round(value * SM_TO_M) : Math.round(value);
  return Math.min(9999, meters);
}

function ceilingFromClouds(period: any): number | undefined {
  const candidates: number[] = [];

  for (const cloud of period?.clouds ?? []) {
    const quantity = String(cloud?.quantity ?? "").toUpperCase();
    const height = Number(cloud?.height);
    if (CEILING_QUANTITIES.has(quantity) && Number.isFinite(height) && height > 0) {
      candidates.push(height);
    }
  }

  const vv = Number(period?.verticalVisibility);
  if (Number.isFinite(vv) && vv > 0) candidates.push(vv);

  return candidates.length ? Math.min(...candidates) : undefined;
}

function wxCodes(period: any): string[] {
  const out = new Set<string>();

  for (const cond of period?.weatherConditions ?? []) {
    const descriptive = cond?.descriptive ? String(cond.descriptive).toUpperCase() : "";
    if (descriptive) out.add(descriptive);
    for (const p of cond?.phenomenons ?? []) {
      if (p) out.add(String(p).toUpperCase());
    }
  }

  // CB bulutları da konvektif sinyaldir
  for (const cloud of period?.clouds ?? []) {
    const t = String(cloud?.type ?? "").toUpperCase();
    if (t === "CB" || t === "TCU") out.add("CB");
  }

  return Array.from(out);
}

function periodToParsed(period: any): ParsedMet {
  const out: ParsedMet = {};

  const wind = period?.wind;
  if (wind) {
    const dir = Number(wind.degrees);
    if (Number.isFinite(dir)) out.wind_dir = dir;
    const spd = Number(wind.speed);
    if (Number.isFinite(spd)) out.wind_spd = spd;
    const gust = Number(wind.gust);
    if (Number.isFinite(gust)) out.gust = gust;
  }

  const vis = visToMeters(period?.visibility);
  if (vis != null) out.vis = vis;

  const ceiling = ceilingFromClouds(period);
  if (ceiling != null) out.ceiling = ceiling;

  const wx = wxCodes(period);
  if (wx.length) out.wx = wx;

  return out;
}

function mergePessimistic(base: ParsedMet, overlay: ParsedMet): ParsedMet {
  const out: ParsedMet = { ...base };

  if (overlay.vis != null) {
    out.vis = base.vis != null ? Math.min(base.vis, overlay.vis) : overlay.vis;
  }
  if (overlay.ceiling != null) {
    out.ceiling = base.ceiling != null ? Math.min(base.ceiling, overlay.ceiling) : overlay.ceiling;
  }
  if (overlay.wx?.length) {
    out.wx = Array.from(new Set([...(base.wx ?? []), ...overlay.wx]));
  }

  const baseWind = base.wind_spd ?? 0;
  const overlayWind = overlay.wind_spd ?? 0;
  if (overlayWind > baseWind) {
    out.wind_spd = overlay.wind_spd;
    if (overlay.wind_dir != null) out.wind_dir = overlay.wind_dir;
  }
  if ((overlay.gust ?? 0) > (out.gust ?? 0)) out.gust = overlay.gust;

  return out;
}

export function parseTafConditionsAt(
  rawTaf: string,
  issuedAtIso: string,
  whenIso: string
): TafConditions | null {
  try {
    const issued = new Date(issuedAtIso);
    const when = new Date(whenIso);
    if (Number.isNaN(issued.getTime()) || Number.isNaN(when.getTime())) return null;

    const forecastReport = parseTAFAsForecast(String(rawTaf).trim(), { issued });

    const start = (forecastReport as any).start ? new Date((forecastReport as any).start) : null;
    const end = (forecastReport as any).end ? new Date((forecastReport as any).end) : null;
    if (start && when < start) return null;
    if (end && when > end) return null;

    const composite = getCompositeForecastForDate(when, forecastReport);
    const prevailing = composite?.prevailing;
    if (!prevailing) return null;

    let parsed = periodToParsed(prevailing);
    let pessimistic = false;

    for (const supplemental of composite?.supplemental ?? []) {
      parsed = mergePessimistic(parsed, periodToParsed(supplemental));
      pessimistic = true;
    }

    const fromIso = new Date((prevailing as any).start ?? issued).toISOString();
    const toIso = new Date((prevailing as any).end ?? (end ?? when)).toISOString();

    return { ...parsed, window: { fromIso, toIso }, pessimistic };
  } catch {
    return null;
  }
}
```

- [ ] **Step 5: Testleri koş ve kütüphane davranış farklarını çöz**

Run: `npm test -w api`
Expected: taf.test.ts testleri PASS.

Fail olursa izlenecek yöntem: `console.log(JSON.stringify(getCompositeForecastForDate(...), null, 2))` ile gerçek yapıyı bir kez incele; farklılık **yalnızca wrapper'daki alan erişimlerinde** giderilir (ör. `verticalVisibility` alanının adı farklıysa). Test beklentileri havacılık gerçeğini yansıtıyor (BKN008 → 800 ft, 0800 → 800 m); bunları değiştirme. Tek istisna: kütüphane TAF validity bitişini farklı yorumluyorsa "outside TAF validity" testindeki tarihi TAF bitişinden (0515Z = 2026-07-05T15:00Z) kesin sonraya kaydırabilirsin.

- [ ] **Step 6: Commit**

```bash
git add apps/api/src/lib/taf.ts apps/api/test/taf.test.ts apps/api/package.json package-lock.json
git commit -m "feat: add time-windowed TAF parser with pessimistic TEMPO merge"
```

---

### Task 4: ETA hesaplayıcı (`lib/eta.ts`)

ETD (verilmezse şimdi) + great-circle mesafeden tahmini uçuş süresi → ETA. Model bilinçli olarak basit: 250 kt yer hızı (463 km/h) + 20 dk taksi/tırmanış tamponu. Amaç dakika hassasiyeti değil, doğru TAF penceresine düşmek (TAF pencereleri saatliktir).

**Files:**
- Create: `apps/api/src/lib/eta.ts`
- Test: `apps/api/test/eta.test.ts`

**Interfaces:**
- Consumes: `haversineKm(a, b)` from `apps/api/src/lib/geo.ts` (mevcut)
- Produces:
  - `computeEtaPlan(depCoords, arrCoords, etdIso?): EtaPlan`
  - `type EtaPlan = { etdUtc: string; etaUtc: string; distanceKm: number; estFlightMin: number }`
  - Task 5 bunu çağırır; `EtaPlan` shared tipine Task 6'da yansır.

- [ ] **Step 1: Failing testleri yaz**

`apps/api/test/eta.test.ts`:

```typescript
import { describe, it, expect } from "vitest";
import { computeEtaPlan } from "../src/lib/eta";

describe("computeEtaPlan", () => {
  const dep = { lat: 0, lng: 0 };
  const arr = { lat: 0, lng: 3 }; // ekvatorda 3° boylam ≈ 333.58 km

  it("computes flight time from distance at 463 km/h plus 20 min buffer", () => {
    const plan = computeEtaPlan(dep, arr, "2026-07-04T10:00:00Z");
    expect(plan.distanceKm).toBeCloseTo(333.58, 0);
    expect(plan.estFlightMin).toBe(63); // round(333.58/463*60 + 20)
    expect(plan.etdUtc).toBe("2026-07-04T10:00:00.000Z");
    expect(plan.etaUtc).toBe("2026-07-04T11:03:00.000Z");
  });

  it("defaults ETD to now when not provided", () => {
    const before = Date.now();
    const plan = computeEtaPlan(dep, arr);
    const etd = new Date(plan.etdUtc).getTime();
    expect(etd).toBeGreaterThanOrEqual(before - 1000);
    expect(etd).toBeLessThanOrEqual(Date.now() + 1000);
  });

  it("falls back to now for an invalid ETD string", () => {
    const plan = computeEtaPlan(dep, arr, "not-a-date");
    expect(Number.isNaN(new Date(plan.etdUtc).getTime())).toBe(false);
  });

  it("handles zero distance (same airport) with buffer only", () => {
    const plan = computeEtaPlan(dep, dep, "2026-07-04T10:00:00Z");
    expect(plan.estFlightMin).toBe(20);
  });
});
```

- [ ] **Step 2: Fail'i doğrula**

Run: `npm test -w api`
Expected: FAIL — modül yok.

- [ ] **Step 3: Implemente et**

`apps/api/src/lib/eta.ts`:

```typescript
// apps/api/src/lib/eta.ts
// Basit ETA modeli: great-circle mesafe / sabit yer hızı + sabit tampon.
// Amaç dakika hassasiyeti değil, ARR koşullarını doğru TAF saat penceresinde
// değerlendirmek.
import { haversineKm } from "./geo";

const CRUISE_KMH = 463; // ~250 kt yer hızı
const BUFFER_MIN = 20;  // taksi + tırmanış/alçalma tamponu

export type EtaPlan = {
  etdUtc: string;
  etaUtc: string;
  distanceKm: number;
  estFlightMin: number;
};

export function computeEtaPlan(
  depCoords: { lat: number; lng: number },
  arrCoords: { lat: number; lng: number },
  etdIso?: string
): EtaPlan {
  let etd = etdIso ? new Date(etdIso) : new Date();
  if (Number.isNaN(etd.getTime())) etd = new Date();

  const distanceKm = haversineKm(depCoords, arrCoords);
  const estFlightMin = Math.round((distanceKm / CRUISE_KMH) * 60 + BUFFER_MIN);
  const eta = new Date(etd.getTime() + estFlightMin * 60_000);

  return {
    etdUtc: etd.toISOString(),
    etaUtc: eta.toISOString(),
    distanceKm: Math.round(distanceKm * 100) / 100,
    estFlightMin,
  };
}
```

- [ ] **Step 4: Testleri koş**

Run: `npm test -w api`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add apps/api/src/lib/eta.ts apps/api/test/eta.test.ts
git commit -m "feat: add ETA estimation from great-circle distance"
```

---

### Task 5: İki-bacaklı rota riski (`lib/brief-risk.ts`) — saf orkestrasyon çekirdeği

Bu, planın kalbi. `buildBrief`'ten skorlamayı çıkarıp saf bir fonksiyona taşır: DEP bacağı = ETD anındaki kalkış koşulları (METAR temel, TAF-ETD penceresiyle kötümser birleştirilmiş), ARR bacağı = ETA anındaki varış koşulları (TAF-ETA öncelikli, yoksa ARR METAR). Birleştirme en-kötü-bacak-baskın: `combined = min(100, worst + round(0.25 * other))`.

**Files:**
- Create: `apps/api/src/lib/brief-risk.ts`
- Test: `apps/api/test/brief-risk.test.ts`

**Interfaces:**
- Consumes:
  - `riskScore`, `classifyScore`, `windComponents` from `./risk` (Task 2 sonrası hali)
  - `parseTafConditionsAt` from `./taf` (Task 3)
  - `computeEtaPlan`, `EtaPlan` from `./eta` (Task 4)
  - `ParsedMet` from `./met`
- Produces:
  - `computeRouteRisk(input: RouteRiskInput): RouteRisk` — Task 6'da `buildBrief` bunu çağırır.
  - `type LegRisk = { score: number; class: "green"|"yellow"|"red"; reasons: string[]; floors: string[]; conditions: ParsedMet; conditionsSource: "metar"|"taf"|"metar+taf"|"none"; head: number; cross: number }`
  - `type RouteRisk = { score: number; class: "green"|"yellow"|"red"; reasons: string[]; legs: { dep: LegRisk; arr: LegRisk }; plan: EtaPlan; degraded: boolean }`
  - `degraded: true` → ARR için ne TAF penceresi ne METAR bulunabildi; skor yalnızca DEP bacağına dayanıyor.

- [ ] **Step 1: Failing testleri yaz**

`apps/api/test/brief-risk.test.ts`:

```typescript
import { describe, it, expect } from "vitest";
import { computeRouteRisk } from "../src/lib/brief-risk";

const DEP = { icao: "LTFM", coords: { lat: 41.26, lng: 28.74 }, runways: [{ id: "16L", heading: 160 }] };
const ARR = { icao: "LTAC", coords: { lat: 40.13, lng: 32.99 }, runways: [{ id: "03R", heading: 30 }] };

const TAF_ARR_FOG =
  "TAF LTAC 040800Z 0409/0515 24005KT 9999 SCT035 " +
  "BECMG 0418/0420 VRB02KT 4000 BR BKN008 " +
  "TEMPO 0500/0506 0800 FG VV002";

function baseInput(overrides: Partial<Parameters<typeof computeRouteRisk>[0]> = {}) {
  return {
    dep: DEP,
    arr: ARR,
    depMetar: { parsed: { wind_dir: 160, wind_spd: 8, vis: 9999, wx: [] as string[] }, issuedAtIso: "2026-07-04T09:20:00Z" },
    arrMetar: { parsed: { wind_dir: 30, wind_spd: 5, vis: 9999, wx: [] as string[] }, issuedAtIso: "2026-07-04T09:20:00Z" },
    depTafRaw: null as string | null,
    depTafIssuedIso: null as string | null,
    arrTafRaw: null as string | null,
    arrTafIssuedIso: null as string | null,
    depCriticalNotams: 0,
    arrCriticalNotams: 0,
    crossLimit: 15,
    etdIso: "2026-07-04T10:00:00Z",
    ...overrides,
  };
}

describe("computeRouteRisk", () => {
  it("scores a clean route green with two green legs", () => {
    const r = computeRouteRisk(baseInput());
    expect(r.class).toBe("green");
    expect(r.legs.dep.class).toBe("green");
    expect(r.legs.arr.class).toBe("green");
    expect(r.legs.arr.conditionsSource).toBe("metar");
    expect(r.degraded).toBe(false);
  });

  it("uses arrival TAF window at ETA instead of current arrival METAR", () => {
    // ETD 04 Temmuz 23:30Z → LTFM-LTAC ~360km → ETA ~00:37Z, TEMPO sis penceresinin (0500-0506) içinde
    const r = computeRouteRisk(
      baseInput({
        arrTafRaw: TAF_ARR_FOG,
        arrTafIssuedIso: "2026-07-04T08:00:00Z",
        etdIso: "2026-07-04T23:30:00Z",
      })
    );
    expect(r.legs.arr.conditionsSource).toBe("taf");
    expect(r.legs.arr.conditions.vis).toBe(800);
    expect(r.legs.arr.conditions.ceiling).toBe(200);
    // ARR bacağı ağır: vis 28 + ceiling 24 + wx 2-6 + combo 6 → red bölgesi
    expect(r.legs.arr.class).toBe("red");
    expect(r.class).toBe("red");
    // Sebepler ARR önekiyle gelmeli
    expect(r.reasons.some((x) => x.startsWith("ARR:"))).toBe(true);
  });

  it("worst leg dominates the combined score", () => {
    const r = computeRouteRisk(
      baseInput({
        depMetar: { parsed: { wind_dir: 250, wind_spd: 20, vis: 2500, wx: ["RA"] }, issuedAtIso: "2026-07-04T09:20:00Z" },
      })
    );
    const worst = Math.max(r.legs.dep.score, r.legs.arr.score);
    const other = Math.min(r.legs.dep.score, r.legs.arr.score);
    expect(r.score).toBe(Math.min(100, worst + Math.round(other * 0.25)));
    expect(r.score).toBeGreaterThanOrEqual(worst);
  });

  it("splits NOTAM counts per leg instead of double-counting", () => {
    const r = computeRouteRisk(baseInput({ depCriticalNotams: 0, arrCriticalNotams: 2 }));
    expect(r.legs.dep.reasons.every((x) => !x.includes("NOTAM"))).toBe(true);
    expect(r.legs.arr.reasons.some((x) => x.includes("NOTAM"))).toBe(true);
  });

  it("propagates single-factor floors to the combined class", () => {
    const r = computeRouteRisk(
      baseInput({
        // DEP pist 160, rüzgar 250'den 18kt → cross ≈ 18kt > 15 limit, skor yellow eşiğin altında kalabilir
        depMetar: { parsed: { wind_dir: 250, wind_spd: 18, vis: 9999, wx: [] }, issuedAtIso: "2026-07-04T09:20:00Z" },
      })
    );
    expect(r.legs.dep.floors.length).toBeGreaterThan(0);
    expect(r.class === "yellow" || r.class === "red").toBe(true);
  });

  it("marks route degraded when arrival has neither TAF nor METAR", () => {
    const r = computeRouteRisk(baseInput({ arrMetar: null }));
    expect(r.degraded).toBe(true);
    expect(r.legs.arr.conditionsSource).toBe("none");
    expect(r.reasons.some((x) => x.includes("ARR koşul verisi eksik"))).toBe(true);
  });

  it("merges DEP METAR with DEP TAF at ETD pessimistically", () => {
    const depTaf =
      "TAF LTFM 040800Z 0409/0515 24012KT 9999 SCT035 TEMPO 0409/0415 3000 SHRA BKN012";
    const r = computeRouteRisk(
      baseInput({ depTafRaw: depTaf, depTafIssuedIso: "2026-07-04T08:00:00Z" })
    );
    // METAR vis 9999 ama ETD 10:00Z TEMPO içinde → kötümser vis 3000
    expect(r.legs.dep.conditionsSource).toBe("metar+taf");
    expect(r.legs.dep.conditions.vis).toBe(3000);
    expect(r.legs.dep.conditions.wx).toContain("SHRA");
  });
});
```

- [ ] **Step 2: Fail'i doğrula**

Run: `npm test -w api`
Expected: FAIL — modül yok.

- [ ] **Step 3: Implemente et**

`apps/api/src/lib/brief-risk.ts`:

```typescript
// apps/api/src/lib/brief-risk.ts
// İki-bacaklı rota risk çekirdeği. Ağ erişimi yok; buildBrief'in topladığı
// veriyle çalışır. DEP bacağı ETD anını (METAR + TAF penceresi), ARR bacağı
// ETA anını (TAF penceresi öncelikli, METAR fallback) skorlar.
import { riskScore, classifyScore, windComponents } from "./risk";
import { parseTafConditionsAt } from "./taf";
import { computeEtaPlan, EtaPlan } from "./eta";
import type { ParsedMet } from "./met";

type AirportLike = {
  icao: string;
  coords?: { lat: number; lng: number };
  runways?: { id: string; heading: number }[];
};

type MetarLike = { parsed?: ParsedMet; issuedAtIso?: string } | null;

export type RouteRiskInput = {
  dep: AirportLike;
  arr: AirportLike;
  depMetar: MetarLike;
  arrMetar: MetarLike;
  depTafRaw: string | null;
  depTafIssuedIso: string | null;
  arrTafRaw: string | null;
  arrTafIssuedIso: string | null;
  depCriticalNotams: number;
  arrCriticalNotams: number;
  crossLimit: number;
  etdIso?: string;
};

export type LegRisk = {
  score: number;
  class: "green" | "yellow" | "red";
  reasons: string[];
  floors: string[];
  conditions: ParsedMet;
  conditionsSource: "metar" | "taf" | "metar+taf" | "none";
  head: number;
  cross: number;
};

export type RouteRisk = {
  score: number;
  class: "green" | "yellow" | "red";
  reasons: string[];
  legs: { dep: LegRisk; arr: LegRisk };
  plan: EtaPlan;
  degraded: boolean;
};

function mergePessimistic(base: ParsedMet, overlay: ParsedMet): ParsedMet {
  const out: ParsedMet = { ...base };

  if (overlay.vis != null) {
    out.vis = base.vis != null ? Math.min(base.vis, overlay.vis) : overlay.vis;
  }
  if (overlay.ceiling != null) {
    out.ceiling = base.ceiling != null ? Math.min(base.ceiling, overlay.ceiling) : overlay.ceiling;
  }
  if (overlay.wx?.length) {
    out.wx = Array.from(new Set([...(base.wx ?? []), ...overlay.wx]));
  }
  if ((overlay.wind_spd ?? 0) > (base.wind_spd ?? 0)) {
    out.wind_spd = overlay.wind_spd;
    if (overlay.wind_dir != null) out.wind_dir = overlay.wind_dir;
  }
  if ((overlay.gust ?? 0) > (out.gust ?? 0)) out.gust = overlay.gust;

  return out;
}

function bestRunwayFor(airport: AirportLike, windDir?: number) {
  const runways = airport.runways ?? [];
  if (!runways.length) return undefined;
  if (windDir == null) return runways[0];

  // Rüzgara en yakın başlı pisti seç (headwind maksimize)
  let best = runways[0];
  let bestDiff = 999;
  for (const rwy of runways) {
    let diff = Math.abs(((windDir - rwy.heading + 540) % 360) - 180);
    diff = 180 - diff; // 0 = tam karşı rüzgar hizası
    if (diff < bestDiff) {
      bestDiff = diff;
      best = rwy;
    }
  }
  return best;
}

function scoreLeg(
  airport: AirportLike,
  conditions: ParsedMet | null,
  conditionsSource: LegRisk["conditionsSource"],
  criticalNotams: number,
  crossLimit: number
): LegRisk {
  const parsed = conditions ?? {};
  const runway = bestRunwayFor(airport, parsed.wind_dir);
  const { head, cross } = windComponents(
    runway?.heading ?? 0,
    parsed.wind_dir,
    // Hamle: gust varsa rüzgar bileşenlerinde gust'ı kullan (kötümser)
    parsed.gust != null && parsed.wind_spd != null
      ? Math.max(parsed.wind_spd, parsed.gust)
      : parsed.wind_spd
  );

  const base = riskScore({
    vis: parsed.vis,
    ceiling: parsed.ceiling,
    wx: parsed.wx ?? [],
    head,
    cross,
    crossLimit,
    notamCritical: criticalNotams,
  });

  return {
    score: base.score,
    class: base.class,
    reasons: base.reasons,
    floors: base.floors,
    conditions: parsed,
    conditionsSource,
    head,
    cross,
  };
}

export function computeRouteRisk(input: RouteRiskInput): RouteRisk {
  const depCoords = input.dep.coords ?? { lat: 0, lng: 0 };
  const arrCoords = input.arr.coords ?? { lat: 0, lng: 0 };
  const plan = computeEtaPlan(depCoords, arrCoords, input.etdIso);

  // --- DEP bacağı: ETD anı. METAR temel; TAF'ın ETD penceresi kötümser eklenir.
  let depConditions: ParsedMet | null = input.depMetar?.parsed ?? null;
  let depSource: LegRisk["conditionsSource"] = depConditions ? "metar" : "none";

  if (input.depTafRaw && input.depTafIssuedIso) {
    const tafAtEtd = parseTafConditionsAt(input.depTafRaw, input.depTafIssuedIso, plan.etdUtc);
    if (tafAtEtd) {
      depConditions = depConditions ? mergePessimistic(depConditions, tafAtEtd) : tafAtEtd;
      depSource = input.depMetar?.parsed ? "metar+taf" : "taf";
    }
  }

  // --- ARR bacağı: ETA anı. TAF penceresi öncelikli; yoksa mevcut ARR METAR.
  let arrConditions: ParsedMet | null = null;
  let arrSource: LegRisk["conditionsSource"] = "none";

  if (input.arrTafRaw && input.arrTafIssuedIso) {
    const tafAtEta = parseTafConditionsAt(input.arrTafRaw, input.arrTafIssuedIso, plan.etaUtc);
    if (tafAtEta) {
      arrConditions = tafAtEta;
      arrSource = "taf";
    }
  }
  if (!arrConditions && input.arrMetar?.parsed) {
    arrConditions = input.arrMetar.parsed;
    arrSource = "metar";
  }

  const depLeg = scoreLeg(input.dep, depConditions, depSource, input.depCriticalNotams, input.crossLimit);
  const arrLeg = scoreLeg(input.arr, arrConditions, arrSource, input.arrCriticalNotams, input.crossLimit);

  const degraded = arrSource === "none";

  // --- Birleştirme: en kötü bacak baskın, diğeri %25 katkı.
  const worst = Math.max(depLeg.score, arrLeg.score);
  const other = Math.min(depLeg.score, arrLeg.score);
  let combinedScore = Math.min(100, worst + Math.round(other * 0.25));

  let combinedClass = classifyScore(combinedScore);

  // Bacak taban/sınıfları birleşik sınıfı da bağlar
  const legWorstClass =
    depLeg.class === "red" || arrLeg.class === "red"
      ? "red"
      : depLeg.class === "yellow" || arrLeg.class === "yellow"
        ? "yellow"
        : "green";

  if (legWorstClass === "red" && combinedClass !== "red") combinedClass = "red";
  if (legWorstClass === "yellow" && combinedClass === "green") combinedClass = "yellow";

  const reasons: string[] = [
    ...depLeg.reasons.map((r) => `DEP: ${r}`),
    ...arrLeg.reasons.map((r) => `ARR: ${r}`),
    ...depLeg.floors.map((f) => `DEP: ${f}`),
    ...arrLeg.floors.map((f) => `ARR: ${f}`),
  ];

  if (arrSource === "taf") {
    reasons.push(`ARR koşulları ETA (${plan.etaUtc.slice(11, 16)}Z) TAF penceresinden değerlendirildi`);
  } else if (arrSource === "metar") {
    reasons.push("ARR için TAF penceresi bulunamadı; mevcut METAR kullanıldı");
  } else {
    reasons.push("ARR koşul verisi eksik; skor yalnızca kalkış bacağına dayanıyor");
    if (combinedClass === "green") combinedClass = "yellow"; // veri yokluğu yeşil gösterilmez
  }

  return {
    score: combinedScore,
    class: combinedClass,
    reasons,
    legs: { dep: depLeg, arr: arrLeg },
    plan,
    degraded,
  };
}
```

- [ ] **Step 4: Testleri koş**

Run: `npm test -w api`
Expected: brief-risk.test.ts dahil tüm testler PASS. "worst leg dominates" testinde skor formülü birebir doğrulanıyor; sapma varsa implementasyondaki formülü düzelt, testi değil.

- [ ] **Step 5: Commit**

```bash
git add apps/api/src/lib/brief-risk.ts apps/api/test/brief-risk.test.ts
git commit -m "feat: add two-leg route risk core with ETA-windowed arrival scoring"
```

---

### Task 6: `buildBrief` entegrasyonu + `etd` query param + shared tipler

Saf çekirdeği gerçek `/brief` akışına bağla. Response'a additive alanlar ekle; mevcut alanların hiçbirini kırma.

**Files:**
- Modify: `packages/shared/src/index.ts` (additive tipler)
- Modify: `apps/api/src/index.ts` (buildBrief + /brief route + /brief/pdf route)

**Interfaces:**
- Consumes: `computeRouteRisk`, `RouteRisk`, `LegRisk` from `./lib/brief-risk` (Task 5)
- Produces: `BriefResponse.risk.legs`, `BriefResponse.risk.plan`, `BriefResponse.risk.degraded` (hepsi opsiyonel); `/brief?...&etd=<ISO>` query param. Mobil Task 7'de bunları tüketir.

- [ ] **Step 1: Shared tiplerini genişlet**

`packages/shared/src/index.ts` — `Risk` tipinin üstüne ekle:

```typescript
export type LegRiskSummary = {
  score: number;
  class: "green" | "yellow" | "red";
  reasons: string[];
  floors: string[];
  conditionsSource: "metar" | "taf" | "metar+taf" | "none";
  headwind: number;
  crosswind: number;
  vis?: number;
  ceiling?: number;
  wx?: string[];
};

export type FlightPlanSummary = {
  etdUtc: string;
  etaUtc: string;
  distanceKm: number;
  estFlightMin: number;
};
```

`Risk` tipine (satır 111-119) üç opsiyonel alan ekle:

```typescript
export type Risk = {
  score: number;
  class: "green" | "yellow" | "red";
  headwind: number;
  crosswind: number;
  reasons: string[];
  alternates: string[];
  ml?: AiRiskModel;
  legs?: { dep: LegRiskSummary; arr: LegRiskSummary };
  plan?: FlightPlanSummary;
  degraded?: boolean;
};
```

Derle: `npm run build --workspace @flight-risk/shared`

- [ ] **Step 2: buildBrief imzasını ve skorlamayı güncelle**

`apps/api/src/index.ts`:

(a) Import ekle (dosya başı, diğer lib importlarının yanına):

```typescript
import { computeRouteRisk } from "./lib/brief-risk";
```

(b) Satır 1214'teki imzayı güncelle:

```typescript
async function buildBrief(depIcao: string, arrIcao: string, opts?: { crossLimit?: number; etd?: string }) {
```

(c) Satır 1246-1254'teki `riskBase` hesaplamasını (mevcut `const riskBase = riskScore({...});` bloğu) şununla değiştir:

```typescript
  const routeRisk = computeRouteRisk({
    dep: { icao: dep.icao, coords: dep.coords, runways: dep.runways },
    arr: { icao: arr.icao, coords: arr.coords, runways: arr.runways },
    depMetar: mDep ? { parsed: mDep.parsed, issuedAtIso: mDep.issued_at_utc } : null,
    arrMetar: mArr ? { parsed: mArr.parsed, issuedAtIso: mArr.issued_at_utc } : null,
    depTafRaw: tDep?.raw ?? null,
    depTafIssuedIso: tDep?.issued_at_utc ?? null,
    arrTafRaw: tArr?.raw ?? null,
    arrTafIssuedIso: tArr?.issued_at_utc ?? null,
    depCriticalNotams: depCriticalNotamCount,
    arrCriticalNotams: arrCriticalNotamCount,
    crossLimit: chosenCrossLimit,
    etdIso: opts?.etd,
  });

  const riskBase = { score: routeRisk.score, class: routeRisk.class, reasons: routeRisk.reasons };
```

Dikkat: `chosenCrossLimit` tanımı (satır 1241-1244) bu bloğun ÜSTÜNDE kalmalı; `wcDep` hesabı (satır 1235-1239) breakdown bölümünde hâlâ kullanılıyor, silme.

(d) `riskScore` çağrısı artık burada yapılmadığı için `notamCriticalCount`'ın çift sayılması sorunu çözüldü (bacak başına bölünüyor). Satır 1272-1275'teki `notamRiskBump` mantığı kalsın — küçük operasyonel düzeltme olarak hâlâ geçerli.

(e) Satır 1366-1371'deki `riskFinal` tanımını güncelle:

```typescript
  const riskFinal = {
    ...riskBase,
    score: finalScore,
    class: finalClass,
    breakdown,
    legs: {
      dep: {
        score: routeRisk.legs.dep.score,
        class: routeRisk.legs.dep.class,
        reasons: routeRisk.legs.dep.reasons,
        floors: routeRisk.legs.dep.floors,
        conditionsSource: routeRisk.legs.dep.conditionsSource,
        headwind: routeRisk.legs.dep.head,
        crosswind: routeRisk.legs.dep.cross,
        vis: routeRisk.legs.dep.conditions.vis,
        ceiling: routeRisk.legs.dep.conditions.ceiling,
        wx: routeRisk.legs.dep.conditions.wx,
      },
      arr: {
        score: routeRisk.legs.arr.score,
        class: routeRisk.legs.arr.class,
        reasons: routeRisk.legs.arr.reasons,
        floors: routeRisk.legs.arr.floors,
        conditionsSource: routeRisk.legs.arr.conditionsSource,
        headwind: routeRisk.legs.arr.head,
        crosswind: routeRisk.legs.arr.cross,
        vis: routeRisk.legs.arr.conditions.vis,
        ceiling: routeRisk.legs.arr.conditions.ceiling,
        wx: routeRisk.legs.arr.conditions.wx,
      },
    },
    plan: routeRisk.plan,
    degraded: routeRisk.degraded,
  };
```

(f) Satır 1363-1364'teki `finalClass` hesabında (Task 2'de `classifyScore(finalScore)` olmuştu) bacak sınıf tabanını koru — şununla değiştir:

```typescript
  let finalClass = classifyScore(finalScore);
  if (routeRisk.class === "red") finalClass = "red";
  else if (routeRisk.class === "yellow" && finalClass === "green") finalClass = "yellow";
```

(g) Satır 1373-1435 arasındaki elle kurulan `reasons` bloğu artık DEP-METAR'a dayalı ve `routeRisk.reasons` ile büyük ölçüde çakışıyor. Bu bloğu şu şekilde sadeleştir: satır 1373 `const reasons: string[] = [];` satırını `const reasons: string[] = [...routeRisk.reasons];` yap ve satır 1375-1412 arasındaki görüş/tavan/wx/crosswind/tailwind if bloklarını SİL (NOTAM kategori zenginleştirme bloğu 1414-1435 kalsın — o hâlâ tekil bilgi taşıyor). `reasons` değişkeni response'ta nerede kullanılıyorsa aynı kalır.

- [ ] **Step 3: `/brief` ve `/brief/pdf` route'larına `etd` paramı ekle**

`index.ts` içinde `/brief` route handler'ını bul (`app.get("/brief"` araması). Query parse edilen yerde (`crossLimit` nasıl okunuyorsa aynı desenle) ekle:

```typescript
  const etdRaw = String(req.query.etd ?? "").trim();
  const etd =
    etdRaw && !Number.isNaN(new Date(etdRaw).getTime()) ? new Date(etdRaw).toISOString() : undefined;
```

ve `buildBrief(dep, arr, { crossLimit, ... })` çağrısına `etd` ekle:

```typescript
  const brief = await buildBrief(dep, arr, { crossLimit: parsedCrossLimit, etd });
```

(Mevcut değişken adları farklıysa — ör. `parsedCrossLimit` yerine başka ad — mevcut adı koru, sadece `etd`'yi ekle.) Aynı değişikliği `/brief/pdf` route'ında da yap.

Geçersiz `etd` sessizce "şimdi"ye düşer — bu bilinçli: brifing hiçbir zaman parametre hatası yüzünden boş dönmemeli.

- [ ] **Step 4: Derleme ve mevcut testlerle doğrula**

Run: `npx tsc -p apps/api/tsconfig.json --noEmit` (kök dizinden)
Expected: 0 hata.

Run: `npm test -w api`
Expected: Tüm testler PASS.

- [ ] **Step 5: Canlı smoke test**

API'yi başlat (`npm run dev --workspace api` veya mevcut `start-flight-risk.bat` akışı) ve:

```bash
curl "http://localhost:4000/brief?dep=LTFM&arr=LTAC&etd=2026-07-05T02:00:00Z"
```

Expected: JSON içinde `risk.legs.dep`, `risk.legs.arr`, `risk.plan.etaUtc` alanları dolu; `risk.legs.arr.conditionsSource` değeri `"taf"` (canlı TAF varsa) veya `"metar"`. `risk.score` 0-100 arasında, `risk.reasons` içinde `DEP:` / `ARR:` önekli maddeler var. PDF endpoint'i de hata vermeden dönmeli:

```bash
curl -o /dev/null -w "%{http_code}" "http://localhost:4000/brief/pdf?dep=LTFM&arr=LTAC"
```

Expected: `200`.

- [ ] **Step 6: Commit**

```bash
git add packages/shared/src/index.ts apps/api/src/index.ts
git commit -m "feat: wire two-leg ETA-based route risk into /brief with etd param"
```

---

### Task 7: Mobil istemci — `etd` paramı ve bacak verisinin tüketimi (minimal)

Mobil uygulamada davranışsal büyüme bu planın kapsamı dışında; burada sadece API sözleşmesini mobile taşıyoruz ki UI işi ayrı bir planda yapılabilsin.

**Files:**
- Modify: `apps/mobile/lib/api.ts`

**Interfaces:**
- Consumes: `/brief?...&etd=` (Task 6), `BriefResponse.risk.legs/plan` tipleri (Task 6 shared build sonrası otomatik görünür)
- Produces: `fetchBrief(depIcao, arrIcao, crossLimit?, etdIso?)` — UI katmanı ileride `etdIso` geçirebilir.

- [ ] **Step 1: fetchBrief imzasını genişlet**

`apps/mobile/lib/api.ts` — `fetchBrief` fonksiyonunu şu şekilde güncelle (satır 68-93):

```typescript
export async function fetchBrief(
  depIcao: string,
  arrIcao: string,
  crossLimit?: number,
  etdIso?: string
): Promise<BriefResponse> {
  const dep = depIcao.trim().toUpperCase();
  const arr = arrIcao.trim().toUpperCase();

  if (dep.length < 4 || arr.length < 4) {
    throw new Error(`Geçersiz ICAO: DEP=${dep}, ARR=${arr}`);
  }

  let url = `${API_BASE}/brief?dep=${encodeURIComponent(dep)}&arr=${encodeURIComponent(arr)}`;

  if (crossLimit && crossLimit > 0) {
    url += `&crossLimit=${encodeURIComponent(String(crossLimit))}`;
    url += `&crosswindLimitKt=${encodeURIComponent(String(crossLimit))}`;
  }

  if (etdIso && !Number.isNaN(new Date(etdIso).getTime())) {
    url += `&etd=${encodeURIComponent(new Date(etdIso).toISOString())}`;
  }

  const r = await fetch(url);
  return safeJson<BriefResponse>(r);
}
```

(Mevcut `console.log` satırlarını kaldır — production'a log sızdırmayalım.)

- [ ] **Step 2: getBriefPdfUrl'e de ekle**

Aynı dosyada `getBriefPdfUrl` fonksiyonuna opsiyonel `etdIso?: string` parametresi ekle ve geçerliyse `params.set("etd", new Date(etdIso).toISOString())` satırını ekle.

- [ ] **Step 3: Tip kontrolü**

Run: `npx tsc -p apps/mobile/tsconfig.json --noEmit`
Expected: 0 yeni hata (mevcut hatalar varsa dokunma, sadece bu değişiklik hata üretmesin).

- [ ] **Step 4: Commit**

```bash
git add apps/mobile/lib/api.ts
git commit -m "feat(mobile): pass optional etd to brief endpoints"
```

---

### Task 8: Golden-set regresyon testleri

Motor davranışını uçtan uca (saf çekirdek seviyesinde) sabitleyen senaryo seti. Bundan sonraki her motor değişikliği bu sete karşı koşulur; "doğruluk hissi" yerine ölçüm.

**Files:**
- Create: `apps/api/test/golden.test.ts`

**Interfaces:**
- Consumes: `computeRouteRisk` from `../src/lib/brief-risk` (Task 5)
- Produces: regresyon güvencesi; yeni dosya/BM export yok.

- [ ] **Step 1: Golden senaryoları yaz**

`apps/api/test/golden.test.ts`:

```typescript
import { describe, it, expect } from "vitest";
import { computeRouteRisk, RouteRiskInput } from "../src/lib/brief-risk";

const LTFM = { icao: "LTFM", coords: { lat: 41.26, lng: 28.74 }, runways: [{ id: "16L", heading: 160 }, { id: "34R", heading: 340 }] };
const LTAC = { icao: "LTAC", coords: { lat: 40.13, lng: 32.99 }, runways: [{ id: "03R", heading: 30 }, { id: "21L", heading: 210 }] };

type Scenario = {
  name: string;
  input: RouteRiskInput;
  expectClass: "green" | "yellow" | "red";
  expectReasonPattern?: RegExp;
};

const metar = (parsed: any) => ({ parsed, issuedAtIso: "2026-07-04T09:20:00Z" });

const scenarios: Scenario[] = [
  {
    name: "sakin CAVOK rota → green",
    input: {
      dep: LTFM, arr: LTAC,
      depMetar: metar({ wind_dir: 160, wind_spd: 8, vis: 9999, wx: [] }),
      arrMetar: metar({ wind_dir: 30, wind_spd: 6, vis: 9999, wx: [] }),
      depTafRaw: null, depTafIssuedIso: null, arrTafRaw: null, arrTafIssuedIso: null,
      depCriticalNotams: 0, arrCriticalNotams: 0, crossLimit: 15,
      etdIso: "2026-07-04T10:00:00Z",
    },
    expectClass: "green",
  },
  {
    name: "varista ETA'da TEMPO sis → red",
    input: {
      dep: LTFM, arr: LTAC,
      depMetar: metar({ wind_dir: 160, wind_spd: 8, vis: 9999, wx: [] }),
      arrMetar: metar({ wind_dir: 30, wind_spd: 5, vis: 9999, wx: [] }),
      depTafRaw: null, depTafIssuedIso: null,
      arrTafRaw:
        "TAF LTAC 040800Z 0409/0515 24005KT 9999 SCT035 BECMG 0418/0420 VRB02KT 4000 BR BKN008 TEMPO 0500/0506 0800 FG VV002",
      arrTafIssuedIso: "2026-07-04T08:00:00Z",
      depCriticalNotams: 0, arrCriticalNotams: 0, crossLimit: 15,
      etdIso: "2026-07-04T23:30:00Z",
    },
    expectClass: "red",
    expectReasonPattern: /ARR:.*(görüş|tavan)/i,
  },
  {
    name: "ayni rota gunduz ucusu (sis penceresi disi) → green",
    input: {
      dep: LTFM, arr: LTAC,
      depMetar: metar({ wind_dir: 160, wind_spd: 8, vis: 9999, wx: [] }),
      arrMetar: metar({ wind_dir: 30, wind_spd: 5, vis: 9999, wx: [] }),
      depTafRaw: null, depTafIssuedIso: null,
      arrTafRaw:
        "TAF LTAC 040800Z 0409/0515 24005KT 9999 SCT035 BECMG 0418/0420 VRB02KT 4000 BR BKN008 TEMPO 0500/0506 0800 FG VV002",
      arrTafIssuedIso: "2026-07-04T08:00:00Z",
      depCriticalNotams: 0, arrCriticalNotams: 0, crossLimit: 15,
      etdIso: "2026-07-04T10:00:00Z", // ETA ~11:07Z, temiz baz dönem
    },
    expectClass: "green",
  },
  {
    name: "kalkista limit ustu crosswind, dusuk toplam skor → en az yellow (floor)",
    input: {
      dep: LTFM, arr: LTAC,
      depMetar: metar({ wind_dir: 250, wind_spd: 18, vis: 9999, wx: [] }),
      arrMetar: metar({ wind_dir: 30, wind_spd: 5, vis: 9999, wx: [] }),
      depTafRaw: null, depTafIssuedIso: null, arrTafRaw: null, arrTafIssuedIso: null,
      depCriticalNotams: 0, arrCriticalNotams: 0, crossLimit: 15,
      etdIso: "2026-07-04T10:00:00Z",
    },
    expectClass: "yellow",
    expectReasonPattern: /DEP:.*Crosswind/,
  },
  {
    name: "varis verisi tamamen eksik → asla green degil",
    input: {
      dep: LTFM, arr: LTAC,
      depMetar: metar({ wind_dir: 160, wind_spd: 8, vis: 9999, wx: [] }),
      arrMetar: null,
      depTafRaw: null, depTafIssuedIso: null, arrTafRaw: null, arrTafIssuedIso: null,
      depCriticalNotams: 0, arrCriticalNotams: 0, crossLimit: 15,
      etdIso: "2026-07-04T10:00:00Z",
    },
    expectClass: "yellow",
    expectReasonPattern: /ARR koşul verisi eksik/,
  },
  {
    name: "varista ETA'da TEMPO TSRA → en az yellow, konvektif sebep",
    input: {
      dep: LTFM, arr: LTAC,
      depMetar: metar({ wind_dir: 160, wind_spd: 8, vis: 9999, wx: [] }),
      arrMetar: metar({ wind_dir: 30, wind_spd: 5, vis: 9999, wx: [] }),
      depTafRaw: null, depTafIssuedIso: null,
      arrTafRaw:
        "TAF LTAC 041000Z 0412/0518 21010KT 9999 SCT040 TEMPO 0415/0420 VRB15G25KT 3000 TSRA BKN010CB",
      arrTafIssuedIso: "2026-07-04T10:00:00Z",
      depCriticalNotams: 0, arrCriticalNotams: 0, crossLimit: 15,
      etdIso: "2026-07-04T16:00:00Z", // ETA ~17:07Z, TEMPO içinde
    },
    expectClass: "yellow",
    expectReasonPattern: /ARR:.*[Kk]onvektif/,
  },
  {
    name: "her iki bacak agir (dusuk vis + kritik NOTAMlar) → red",
    input: {
      dep: LTFM, arr: LTAC,
      depMetar: metar({ wind_dir: 160, wind_spd: 10, vis: 2000, ceiling: 800, wx: ["BR"] }),
      arrMetar: metar({ wind_dir: 30, wind_spd: 8, vis: 2500, ceiling: 900, wx: ["RA"] }),
      depTafRaw: null, depTafIssuedIso: null, arrTafRaw: null, arrTafIssuedIso: null,
      depCriticalNotams: 2, arrCriticalNotams: 1, crossLimit: 15,
      etdIso: "2026-07-04T10:00:00Z",
    },
    expectClass: "red",
  },
];

describe("golden scenarios", () => {
  for (const s of scenarios) {
    it(s.name, () => {
      const r = computeRouteRisk(s.input);

      // Sınıf sıralaması üzerinden "en az" kontrolü: green < yellow < red
      const order = { green: 0, yellow: 1, red: 2 } as const;
      expect(order[r.class]).toBeGreaterThanOrEqual(order[s.expectClass]);

      // Tam eşleşme beklenen yerlerde bir üst sınıfa sıçrama da kabul —
      // ama green beklenen senaryo yellow/red çıkarsa bu gerçek bir regresyondur:
      if (s.expectClass === "green") {
        expect(r.class).toBe("green");
      }

      if (s.expectReasonPattern) {
        expect(r.reasons.some((x) => s.expectReasonPattern!.test(x))).toBe(true);
      }
    });
  }
});
```

- [ ] **Step 2: Testleri koş**

Run: `npm test -w api`
Expected: Tüm golden senaryolar PASS. Bir senaryo beklenmedik sınıf verirse: önce `console.log(r.score, r.legs.dep.score, r.legs.arr.score, r.reasons)` ile hangi bacağın neden o skoru ürettiğine bak. Skor motoru doğruysa ve beklenti kalibrasyonu yanlışsa (ör. TSRA senaryosu red çıkıyorsa) golden beklentisini gerçeğe göre güncelle ve commit mesajında gerekçelendir; motor hatalıysa motoru düzelt.

- [ ] **Step 3: Commit**

```bash
git add apps/api/test/golden.test.ts
git commit -m "test: add golden scenario regression suite for route risk engine"
```

---

### Task 9: Dokümantasyon — PROJECT_BRAIN.md güncellemesi

PROJECT_BRAIN operating contract'ı gereği davranış değişiklikleri oraya işlenmeli.

**Files:**
- Modify: `PROJECT_BRAIN.md`

**Interfaces:**
- Consumes: bu planda yapılan tüm değişiklikler
- Produces: güncel proje beyni; sonraki oturumlar için doğru bağlam.

- [ ] **Step 1: Current Architecture bölümünü güncelle**

`PROJECT_BRAIN.md` içindeki `Express API (Orchestrator - Port 4000)` bloğuna şu satırı ekle:

```text
  -> Two-leg ETA-based risk core (lib/brief-risk.ts): DEP scored at ETD (METAR merged pessimistically with TAF window), ARR scored at ETA (TAF window first, METAR fallback), worst-leg-dominant combine, single-factor class floors, canonical thresholds 40/70 from @flight-risk/shared
```

- [ ] **Step 2: Known Issues #3'ü güncelle**

"TAF Historical Dataset & Separate ML Model Missing" maddesindeki "TAF is parsed and evaluated only heuristically" cümlesini şu şekilde değiştir:

```text
TAF is now parsed deterministically into time windows (metar-taf-parser) and drives ETA-based arrival scoring in the rule engine. A separate ML model for weather deterioration trends (nowcasting) is still missing and is the next planned AI-core step.
```

- [ ] **Step 3: Next Steps'e ekle**

Next Steps listesine:

```text
5. Nowcasting ML model: predict the T+2/T+3h METAR-derived condition category from METAR trend + TAF features (labels are free from historical METAR sequences). This replaces the current circular proxy-risk logistic regression.
6. Calibration loop: use brief_feedback.jsonl labels to tune thresholds; track Brier score.
```

- [ ] **Step 4: Son doğrulama ve commit**

Run: `npm test -w api`
Expected: Tüm test dosyaları (risk, taf, eta, brief-risk, golden) PASS.

Run: `npx tsc -p apps/api/tsconfig.json --noEmit`
Expected: 0 hata.

```bash
git add PROJECT_BRAIN.md
git commit -m "docs: record ETA-based two-leg risk core in project brain"
```

---

## Kapsam Dışı (bilinçli olarak bu planda YOK — sonraki planlar)

- **Nowcasting ML modeli** (T+3h koşul tahmini) — bu planın golden-set ve TAF altyapısı onun ön koşulu.
- **Kalibrasyon döngüsü** (brief_feedback.jsonl → eşik ayarı, Brier score takibi).
- **Mobil UI'da bacak bazlı risk gösterimi** (DEP/ARR kartları, ETA seçici) — API sözleşmesi Task 7 ile hazır.
- **`services/nlp` değişiklikleri** — Python servisi bu planda dokunulmaz.
- **PDF çıktısında legs/plan gösterimi** — mevcut PDF kırılmaz ama zenginleştirme ayrı iş.
- **Web (apps/web) güncellemeleri** — additive API değişiklikleri mevcut web'i kırmaz.
