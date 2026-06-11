# Soul Clinic Specification

## Purpose
Soul Clinic is a static product and marketing site for Sol Clinic / Soul Clinic programs and QR-linked LifePlus product pages.

This repository currently serves as the working source for:
- the public site at `https://soulclinic.peterestela.com`
- LifePlus QR destinations for customers
- reference documentation for product catalogs, QR verification, and FTP deployment

## Current System

The project is a single-page static site built from `index.html` with supporting asset folders:
- `assets/` for photos, product images, and generated QR codes
- `LOGO/` for brand assets
- `PDF MUESTRA/` for reference material

The site uses an editorial landing-page layout with:
- a hero section
- program and pack listings
- product images linked to LifePlus detail pages
- QR codes for customer-facing product access

## Requirements

### Requirement: Static site delivery
The site MUST remain deployable as a static document root with `index.html` as the entry file.

#### Scenario: FTP deployment
- GIVEN the site is built locally
- WHEN the files are uploaded to the captive FTP document root
- THEN the live site loads from `index.html`
- AND no server-side application runtime is required

### Requirement: LifePlus customer links
Customer-facing product links MUST use the Shop `S` / `shopper` LifePlus path for `SHF7Q6`.

#### Scenario: QR destination for a customer
- GIVEN a product QR is generated for a customer
- WHEN the QR is opened
- THEN the URL MUST resolve under `https://ww1.lifeplus.com/SHF7Q6/S/es/es/product-details/<code>`
- AND the link MUST not use the member path `M`

### Requirement: Verified shop identity
The project MUST treat `SHF7Q6` as the source shop ID for Soul Clinic customer flows.

#### Scenario: Shop validation
- GIVEN the site references LifePlus products
- WHEN a product page is prepared or verified
- THEN the shop ID MUST remain `SHF7Q6`
- AND customer flows MUST resolve through the Soul Clinic shop context

#### Scenario: Manual colon pack exception
- GIVEN the `Limpieza Colon Basica` pack does not exist as a native LifePlus pack
- WHEN the site links that pack for customers
- THEN the link MAY use the verified saved-cart URL under `https://ww1.lifeplus.com/SHF7Q6/S/es/es/view-cart?cart=341801342601348301340301353801340001348001`
- AND the documented 7-product composition MUST remain the source of truth for that exception

#### Scenario: Adapting a saved cart to Soul Clinic
- GIVEN a LifePlus saved-cart URL exists with `view-cart?cart=<id>`
- WHEN the saved cart is used for this site
- THEN the `cart` parameter MUST be preserved exactly
- AND only the Shop ID in the URL path may be changed to `SHF7Q6`
- AND the adapted URL MUST be checked against LifePlus before publishing
- AND the QR image for the manual pack MUST point to the adapted saved-cart URL, not to the generic shop URL

### Requirement: QR catalog integrity
The QR catalog MUST only include product codes that resolve to real detail pages in Shop `S`.

#### Scenario: Valid product code
- GIVEN a QR code is listed on the site
- WHEN the QR is checked against LifePlus
- THEN the destination MUST open a real product detail page
- AND discarded or non-resolving codes MUST not be used

### Requirement: Pack references
Manual pack references MUST preserve the documented composition and must not invent new product contents.

#### Scenario: Colon cleansing pack
- GIVEN the `Limpieza Colon Basica` pack is shown in the project docs
- WHEN the pack is referenced in the site or OpenSpec
- THEN the documented 7-product composition MUST be preserved
- AND the customer CTA MAY point to the verified `SHF7Q6` saved cart when the native pack is unavailable

### Requirement: ADAR program labelling
MR and MR Light packs MUST show the `Programa ADAR` note in the same product-note position used by the shared LifePlus catalog pattern.

#### Scenario: MR pack ADAR display
- GIVEN the catalog renders product codes `3490`, `3520`, `3521`, `3522`, and `3523`
- WHEN a customer views those rows
- THEN each row MUST display the note `Programa ADAR`
- AND the note MUST not be misspelled as `Programa DAR` or `Programa DART`

### Requirement: Colon cleanse image quality
The manual colon cleanse row MUST use the clean product-composition image instead of a screenshot with embedded QR or price text.

#### Scenario: Clean colon image
- GIVEN the catalog renders `Limpieza Colon Basica`
- WHEN the product image is loaded
- THEN it MUST use `assets/lifeplus-products/colon-cleanse-pack-clean.png`
- AND the row MUST not rely on nested visual overlays such as `overlayImage`, `.base-image`, or `.overlay-card`
- AND the image MUST remain compatible with the Soul Clinic visual theme

### Requirement: Operational reference docs
The project MUST keep the deployment and verification notes as authoritative operational references.

#### Scenario: New contributor onboarding
- GIVEN a contributor needs the live setup details
- WHEN they read the project references
- THEN they MUST find the FTP deploy values, QR verification notes, and shop reference information
- AND they MUST be able to work without guessing environment values

### Requirement: Context persistence
Key project knowledge MUST be recorded in OpenSpec so future work can rely on it.

#### Scenario: Starting a new feature
- GIVEN a new feature or correction is requested
- WHEN the agent inspects OpenSpec
- THEN the project context, verified shop ID, catalog constraints, and deploy rules MUST already be available
- AND the work SHOULD start from the documented source of truth instead of chat history

## Reference Facts

- Verified shop ID: `SHF7Q6`
- Customer path: `S`
- Member path: `M`
- Live site: `https://soulclinic.peterestela.com`
- Entry file: `index.html`
- GitHub repository: `https://github.com/peterestelaweb/soulcliniic.peterestela.com.git`
- FTP deployment: GitHub Actions workflow `.github/workflows/deploy-ftp.yml`
- Last verified deploy for this migration: commit `a8cc564`, Actions run `27380832708`, status `success`
- Manual colon cart URL: `https://ww1.lifeplus.com/SHF7Q6/S/es/es/view-cart?cart=341801342601348301340301353801340001348001`
- Manual colon pack pricing in Soul Clinic context:
  - normal `330,35 €`
  - ASAP `311,25 €`
  - IP `190`
- Shared improvements imported from Centro de Salud Integral 360:
  - `Programa ADAR` labels for MR/MR Light
  - clean colon cleanse product image
  - saved-cart QR for the manual colon pack
- Current working docs:
  - `QR_VERIFICATION.md`
  - `SHOP_REFERENCE.md`
  - `FTP_DEPLOY.md`

## Operational History

### 2026-06-12 — Migration from Centro de Salud Integral 360

The user requested that improvements made in `/Users/maykacenteno/Development/CENTRO DE SALUD INTEGRAL 360` be transferred to this separate Soul Clinic project while preserving Soul Clinic branding and its different LifePlus shop ID.

Actions applied:
- Preserved shop `SHF7Q6` and customer path `S`.
- Added `Programa ADAR` to MR/MR Light product rows: `3490`, `3520`, `3521`, `3522`, `3523`.
- Added clean colon image `assets/lifeplus-products/colon-cleanse-pack-clean.png`.
- Removed the previous nested overlay approach (`overlayImage`, `.base-image`, `.overlay-card`) from the colon row rendering.
- Added/used saved-cart QR `assets/qrs/qr-colon-cleanse-shf7q6-cart.png`.
- Documented the manual pack exception in `QR_VERIFICATION.md` and `SHOP_REFERENCE.md`.
- Kept Soul Clinic colon values distinct from Centro de Salud:
  - Soul Clinic: normal `330,35 €`, ASAP `311,25 €`, IP `190`.
  - Centro de Salud: normal `406,00 €`, ASAP `383,00 €`, IP `238,75`.

Verification performed:
- `index.html` parsed successfully with Python `HTMLParser`.
- Local render served at `http://localhost:4175`.
- Chrome/Playwright verified `Programa ADAR` was present and `Limpieza Colon Basica` used `colon-cleanse-pack-clean.png` with `nestedVisuals = 0`.
- Git commit `a8cc564 Add Soul Clinic ADAR labels and colon cleanse updates` was pushed to `main`.
- GitHub Actions deploy run `27380832708` completed with `success`.
