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
- Current working docs:
  - `QR_VERIFICATION.md`
  - `SHOP_REFERENCE.md`
  - `FTP_DEPLOY.md`
