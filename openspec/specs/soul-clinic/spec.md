# Dra. Yusimy LifePlus Specification

## Purpose
This project is being adapted from the previous Soul Clinic static catalog into a Dra. Yusimy / Medicina Estetica Integral product and marketing site for QR-linked LifePlus product pages.

This repository currently serves as the working source for:
- a first Netlify preview for the Dra. Yusimy LifePlus catalog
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
Customer-facing product links MUST use the Shop `S` / `shopper` LifePlus path for `sh6kvj`.

#### Scenario: QR destination for a customer
- GIVEN a product QR is generated for a customer
- WHEN the QR is opened
- THEN the URL MUST resolve under `https://ww1.lifeplus.com/sh6kvj/S/es/es/product-details/<code>`
- AND the link MUST not use the member path `M`

### Requirement: Verified shop identity
The project MUST treat `sh6kvj` as the source shop ID for Dra. Yusimy customer flows.

#### Scenario: Shop validation
- GIVEN the site references LifePlus products
- WHEN a product page is prepared or verified
- THEN the shop ID MUST remain `sh6kvj`
- AND customer flows MUST resolve through the Dra. Yusimy shop context

#### Scenario: Manual colon pack exception
- GIVEN the `Limpieza Colon Basica` pack does not exist as a native LifePlus pack
- WHEN the site links that pack for customers
- THEN the link MAY use the adapted saved-cart URL under `https://ww1.lifeplus.com/sh6kvj/S/es/es/view-cart?cart=341801342601348301340301353801340001348001`
- AND the documented 7-product composition MUST remain the source of truth for that exception
- AND the adapted cart MUST be checked in LifePlus before being treated as finally verified

#### Scenario: Adapting a saved cart to Dra. Yusimy
- GIVEN a LifePlus saved-cart URL exists with `view-cart?cart=<id>`
- WHEN the saved cart is used for this site
- THEN the `cart` parameter MUST be preserved exactly
- AND only the Shop ID in the URL path may be changed to `sh6kvj`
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
- AND the customer CTA MAY point to the adapted `sh6kvj` saved cart when the native pack is unavailable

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
- AND the image MUST remain compatible with the Dra. Yusimy visual theme

### Requirement: Dra. Yusimy visual identity
The static site MUST use visual cues from `medicinaesteticaintegral.com`: the Yusimy logo, the Dra. Yusimy hero image, a white/turquoise clinical palette, and copy aligned with medicina estetica integral.

#### Scenario: First viewport identity
- GIVEN a visitor opens the catalog
- WHEN the first viewport renders
- THEN the page MUST clearly show the Dra. Yusimy / Medicina Estetica Integral brand
- AND it MUST NOT show Soul Clinic as the active brand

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

### Requirement: Multi-project LifePlus change tracking
LifePlus catalog changes shared across related projects MUST be tracked per project so updates, shop IDs, prices, QR files, and deploy targets are not mixed.

#### Scenario: Shared catalog update across projects
- GIVEN a LifePlus catalog update affects multiple related sites
- WHEN the update is applied to this Dra. Yusimy adaptation
- THEN this OpenSpec MUST record the Yusimy-specific values and deploy status
- AND the update MUST NOT be assumed to be live on `lifepluspacks.vitallinkplus.com` or Centro de Salud Integral 360 until those projects are separately updated and deployed

#### Scenario: Deploy target separation
- GIVEN `soulclinic.peterestela.com` and `lifepluspacks.vitallinkplus.com` both show LifePlus packs
- WHEN a deploy succeeds for this repository
- THEN only `soulclinic.peterestela.com` should be considered updated
- AND `lifepluspacks.vitallinkplus.com` MUST receive its own deploy to the specific `Life Plus Packs` folder/directory on the hosting account
- AND that separate deploy MUST be documented in the OpenSpec or operational notes for the Life Plus Packs project

## Reference Facts

- Active shop ID: `sh6kvj`
- Customer path: `S`
- Member path: `M`
- Preview target: Netlify first, custom subdomain later
- Entry file: `index.html`
- GitHub repository: `https://github.com/peterestelaweb/soulcliniic.peterestela.com.git`
- FTP deployment: GitHub Actions workflow `.github/workflows/deploy-ftp.yml`
- Manual colon cart URL: `https://ww1.lifeplus.com/sh6kvj/S/es/es/view-cart?cart=341801342601348301340301353801340001348001`
- Manual colon pack pricing currently inherited from Soul Clinic and pending Yusimy verification:
  - normal `330,35 €`
  - ASAP `311,25 €`
  - IP `190`
- Shared improvements imported from Centro de Salud Integral 360:
  - `Programa ADAR` labels for MR/MR Light
  - clean colon cleanse product image
  - saved-cart QR for the manual colon pack
- Related LifePlus pack projects that must not be conflated:
  - Dra. Yusimy / Medicina Estetica Integral: this current adaptation, shop `sh6kvj`
  - Soul Clinic: historical source for this repository, shop `SHF7Q6`
  - Life Plus Packs: `https://lifepluspacks.vitallinkplus.com`, separate deploy target, specific `Life Plus Packs` folder/directory
  - Centro de Salud Integral 360: separate source project used as a reference for shared catalog improvements
- Current working docs:
  - `QR_VERIFICATION.md`
  - `SHOP_REFERENCE.md`
  - `FTP_DEPLOY.md`

## Operational History

### 2026-06-27 — Dra. Yusimy adaptation

The user requested that this project be adapted for Medicina Estetica Integral / Dra. Yusimy using LifePlus shop `sh6kvj`.

Actions applied:
- Preserved the static catalog structure and route mode `S`.
- Changed the active customer shop base to `https://ww1.lifeplus.com/sh6kvj/S/es/es`.
- Downloaded local brand assets from `medicinaesteticaintegral.com`: `assets/yusimy/doctor-yusimy.jpg` and `assets/yusimy/yusimy-logo.png`.
- Updated the first viewport to show the Dra. Yusimy visual identity and removed active Soul Clinic copy from `index.html`.
- Regenerated product QR PNGs in `assets/qrs/` for the `sh6kvj` product URLs.
- Added `assets/qrs/qr-colon-cleanse-sh6kvj-cart.png` for the adapted saved-cart URL.

Pending:
- Validate all product pages and the saved cart in the live LifePlus shop context.
- Deploy the first preview to Netlify.
- Decide the final custom subdomain and update FTP/deploy docs if production moves away from Netlify.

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

### 2026-06-12 — Deploy target clarification

The user clarified that three related LifePlus projects can share the same catalog/program changes, but they are separate deploy targets. A successful deploy for Soul Clinic does not update `lifepluspacks.vitallinkplus.com`.

Facts recorded:
- `https://soulclinic.peterestela.com` was checked publicly and contains the Soul Clinic update.
- `https://lifepluspacks.vitallinkplus.com` was checked publicly and still served an older version dated `Mon, 08 Jun 2026 06:46:45 GMT`.
- The Life Plus Packs site requires a separate deploy to its specific `Life Plus Packs` folder/directory.
- Future LifePlus catalog changes should update each project's OpenSpec/operational notes before closing the work.
