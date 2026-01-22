# OCR Solutions Schema.org Implementation Guide

## File Structure

This folder contains Schema.org structured data organized by page for easy Webflow maintenance.

### Files:

1. **organization-global.json** - Organization schema for ALL pages
2. **homepage-specific.json** - Additional schemas ONLY for homepage
3. **Software/medical-claims-page.json** - Schema for Medical Claims product page

---

## Implementation in Webflow

### Step 1: Global Organization Schema (ALL PAGES)

**Location:** Webflow Project Settings → Custom Code → Footer Code

```html
<!-- Organization Schema - Global (appears on all pages) -->
<script type="application/ld+json">
[Paste entire content from organization-global.json]
</script>
```

**Why:** This appears on every page, establishing your brand identity across the entire site.

---

### Step 2: Homepage Specific Schema

**Location:** Homepage Page Settings → Custom Code → Before </body> tag

**IMPORTANT:** This is a SEPARATE `<script>` tag from the Organization schema. Both will work together on the homepage.

```html
<!-- Homepage Specific Schema - WebSite, Software Apps, FAQ -->
<script type="application/ld+json">
[Paste entire content from homepage-specific.json]
</script>
```

**Why:** Adds WebSite, SoftwareApplication entities, and FAQPage specific to homepage.

**Result on Homepage:** Two separate `<script type="application/ld+json">` tags. Google will parse both and understand they're related via the `@id` references.

---

### Step 3: Product Page Schema (Medical Claims)

**Location:** Medical Claims Page Settings → Custom Code → Before </body> tag

```html
<!-- Medical Claims Product Page Schema -->
<script type="application/ld+json">
[Paste entire content from Software/medical-claims-page.json]
</script>
```

**Why:** Adds product-specific SoftwareApplication schema, FAQs, and breadcrumbs for the medical claims page.

---

## Schema Strategy Summary

### Global (All Pages):
- ✅ Organization
- ✅ Corporation
- ✅ Contact information
- ✅ Team members
- ✅ Service catalog

### Homepage Only:
- ✅ WebSite with SearchAction
- ✅ SoftwareApplication (IDMax, CaptureMax, Scan2Web, VirtualScan)
- ✅ FAQPage (medical claims processing)

### Medical Claims Page (/software/medical-claims):
- ✅ SoftwareApplication (Medical Claims OCR)
- ✅ FAQPage (medical claims specific)
- ✅ BreadcrumbList

---

## Validation

After implementation, validate your schemas:

1. **Google Rich Results Test:** https://search.google.com/test/rich-results
2. **Schema.org Validator:** https://validator.schema.org/
3. **Structured Data Testing Tool:** Use Google Search Console

---

## Future Additions

### For Product Pages (/software/*)
Add SoftwareApplication schema specific to each product page using the Software/ folder structure.

### For Blog Posts (/blog/*)
Add BlogPosting or Article schema with proper author, datePublished, etc.

### For Solution Pages (/solution/*)
Add Service schema specific to each industry solution.

---

## Notes

- All URLs use non-www format: `https://ocrsolutions.com`
- Organization @id is referenced in other schemas via: `{"@id": "https://ocrsolutions.com/#organization"}`
- The `owns` property in Organization links to SoftwareApplication entities
- FAQPage can be duplicated/modified for different product pages
- All JSON files are clean and ready to paste directly into Webflow

---

## Maintenance

When updating:
1. Edit the JSON files in this folder
2. Copy updated content directly to Webflow
3. Validate with Google Rich Results Test
4. Keep this folder as source of truth for all schema markup
