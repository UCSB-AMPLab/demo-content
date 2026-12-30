# Changelog

All notable changes to the telar-demo-content repository.

## [Unreleased]

### Demo Content (v1.8.4)
- New bundle for sites on Telar 1.8.4 and later; sites on 1.8.0 to 1.8.3 keep the v1.8.0 bundle
- colonial-landscapes / paisajes: the ten objects now carry their place of production (`place_of_production` in English, `lugar_de_producción` in Spanish), shown on each object's page
- Stories, steps, panels, glossary and the allegorical-woman / mujer-alegorica story are unchanged

### Changed
- The generator carries an objects sheet's own columns into the bundle, under the header the sheet uses and only when filled
- The generator skips the translated header row in objects and glossary sheets
- The generator stops with an error naming the story, step and id when a step or panel refers to an object or glossary term the bundle lacks, or to a panel file that does not exist; no bundle is written

### Demo Content (v1.8.0)
- New bundle for sites on Telar 1.8.0 and later; sites on 0.9.0 to 1.7.x keep the v0.9.0 bundle
- colonial-landscapes / paisajes: replaced by the four chapters of *Colonial Landscapes* as a single story, with a title card for each chapter, taken from the Telar reconstructions of the original site in English and Spanish
- The original site's 14 primary sources and 5 terms as glossary entries, with the sources marked as sources
- The painting and nine source documents hosted here as IIIF, the multi-page documents with page navigation
- allegorical-woman / mujer-alegorica unchanged

### Changed
- The generator carries glossary kinds, alt text, page numbers, medium, show_sections and panel titles, and keeps a panel whose button text is blank

### Demo Content (v0.8.1)
- allegorical-woman / mujer-alegorica: New story with 10 steps
- colonial-landscapes / paisajes: Updated bilingual demo with markdown panels
- Leviathan IIIF: Self-hosted tiles for allegorical woman painting
- Extended demo-objects catalog (51 EN / 100 ES objects)
- Extended glossary terms (21 entries)

### Demo Content (v0.6.0)
- paisajes-demo (EN) / demo-paisajes (ES): Colonial maps and land ownership in 17th-century Bogotá
- telar-tutorial: Bilingual tutorial story with rich media examples
- Step 5 CTA linking to full Colonial Landscapes project
- Self-hosted IIIF for demo-bogota-1614 painting
- Demo-prefixed glossary terms for namespace isolation
- Auto-generated thumbnails for self-hosted IIIF objects

### Changed
- Switched from multiple files to single JSON bundle format (telar-demo-bundle.json)
- Moved from demos.telar.org to content.telar.org subdomain
- Store raw markdown in bundles instead of HTML
- Aligned demo content with story_id feature

### Fixed
- Carousel items in generated bundles declare `width` and `height`, read from the image files in this repository, so a site build no longer downloads each carousel image from content.telar.org to size the carousel. Regenerated for v0.9.0 and v0.8.1
- The three carousels in the v0.6.0 English bundle declare `width` and `height` for all sixteen of their items, read from the image files in this repository, so a site on 0.6.x no longer downloads sixteen images from content.telar.org on every build. The Spanish v0.6.0 bundle carries no stories and is unchanged
- The six panels of the colonial-landscapes / paisajes story in the v0.8.1 bundles, published as the names of their source files, carry the panels' text. The bundles are otherwise identical to the published ones apart from their generation stamp and format version, which no Telar version reads
- The `demo-livestock` and `demo-jorge-tadeo-lozano` glossary entries are in the v0.8.1 and v0.9.0 English glossary sources; they had been added to the published bundles only, and regenerating dropped them
- Story panel markdown loading: `.md` file references in layer content were rendered as literal file paths instead of loading the actual markdown files (column normalisation conflict in `build-demos.py`)
- Carousel image paths to use full URLs
- AMPL logo image path in rich_media tutorial
- IIIF URLs: content.telar.org instead of demos.telar.org
- Demo project CSV formatting
- Markdown bullet list spacing
- Caption formatting with italics

### Generator Features
- Demo manifest generation (--manifest-only)
- IIIF tile generation (--iiif-only)
- Multilingual IIIF manifests from all-demo-objects.csv
- Schema validation with --skip-validation option

---

## Version Format

This repository uses its own versioning separate from Telar versions.

Demo content is organized by Telar version (v0.6.0, v0.8.1, etc.).
