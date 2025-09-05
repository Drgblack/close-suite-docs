# RealtyClose — Developer Specification (v1.1)

## 1. Architecture
- **Chrome Extension (MV3)**  
  - Service worker (`background.js`), content script (`content.js`), sidebar panel (`panel.html` + bundled app).  
  - Permissions: `storage`, `clipboardWrite`, `offscreen`; host: `https://mail.google.com/*`.
- **Web Companion**: React app (Vite).  
- **API Layer**: Node/Express (or equivalent) behind `/api/*`. Stub available for local dev.  
- **Analytics**: event sink (Segment/GA4 or custom) with privacy toggles.

### 1.1 Panel App (React)
- Components: **ThemeToggle**, **ShareMenu**, **ZaraPanel (Explain)**, **EntityChip**, **FactBadge**, **Meter**.
- State: Zustand store (ui + entities + draft meta).  
- Theming: CSS variables with light/dark; brand tokens (RC).

## 2. Data Model
```ts
type Property = {
  id: string;
  address: { line1: string; city: string; state: string; postal: string; country: string; };
  normalized: string; price?: number; status?: string;
  beds?: number; baths?: number; sqft?: number; type?: string;
  photos?: string[]; description?: string; canonical_url?: string;
  created_by: string; updated_at: string;
};

type ListingSource = {
  id: string; property_id: string;
  source_type: "manual"|"csv"|"email"|"url"|"mls";
  source_ref?: string; fetched_at: string; fields: Record<string, unknown>;
};

type Contact = { id:string; name:string; email?:string; phone?:string; role?:"buyer"|"seller"|"agent"|"other"; stage?:string; };

type ThreadLink = { thread_id: string; property_id?: string; contact_id?: string; confidence: number; };

type Draft = { id:string; thread_id:string; body:string; facts: Array<{key:string; value:string; verified:boolean; source_type:string;}>;
  compliance: { brokerage:string; fair_housing:string; }; meta: { tone:string; intent:string; variant:"short"|"long"; latency_ms:number; };
};
