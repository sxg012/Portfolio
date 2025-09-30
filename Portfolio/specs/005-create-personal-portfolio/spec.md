# Feature Specification: Personal Portfolio Website

**Feature Branch**: `005-create-personal-portfolio`
**Created**: 2025-09-30
**Status**: Draft
**Input**: User description: "Create personal portfolio from Soumya_AIML.docx resume with sections: Overview, Projects, Skills, Achievements, Contact Info; girly pastel aesthetic, responsive, easy to update"

## User Scenarios & Testing

### Primary User Story
As a visitor to Soumya's portfolio, I want a simple, elegant, and responsive site that highlights her AI/ML experience, projects, skills, achievements, and contact information so I can quickly assess fit for collaboration or hiring and contact her.

### Acceptance Scenarios
1. **Given** a desktop or mobile device, **When** a user opens the portfolio URL, **Then** they see a responsive landing page with Overview, Projects, Skills, Achievements, and Contact sections clearly accessible from the top navigation.
2. **Given** a project entry in Projects, **When** a user clicks it, **Then** a project detail (modal or expanded card) appears showing summary, technologies, role, outcomes, and links (if provided).
3. **Given** the Contact section, **When** a user views it, **Then** it displays at least one verified contact method (email) and optionally social links; clicking email should open a mail client.

### Edge Cases
- Missing project details: Use placeholders and mark for follow-up.
- Missing contact info: Mark [NEEDS CLARIFICATION: confirm email/phone/social].
- Large media: Provide optimized thumbnails and lazy-loading.

## Requirements

### Functional Requirements
- **FR-001**: Display Overview section summarizing resume highlights.
- **FR-002**: List Projects with short descriptions and links where available.
- **FR-003**: Present Skills grouped by category.
- **FR-004**: Include Achievements with context and dates.
- **FR-005**: Provide Contact Info including an email link.
- **FR-006**: Be responsive and accessible across devices.
- **FR-007**: Keep content easy to update (edit HTML or use simple JSON-driven template).
- **FR-008**: Adopt girly pastel aesthetic with elegant fonts and accessible contrast.

### Key Entities
- Profile: name, title, bio
- Project: title, description, role, links
- Skill: name, category
- Achievement: title, description, date
- Contact: email, phone, social links

## Implementation notes
- Static site with `index.html` and `css/styles.css` created under `site/`.
- Resume parsed into `site/resume_clean.json` for future data-driven rendering.

## Review & Acceptance Checklist
- [x] Mandatory sections present
- [x] Content populated from resume (automatically parsed)
- [x] Visual style applied in CSS
- [x] Basic HTML/CSS sanity checks passed

## Files created/updated
- `site/index.html` — populated portfolio site
- `site/css/styles.css` — pastel styling
- `site/resume.json` & `site/resume_clean.json` — parsed resume data
- `specs/005-create-personal-portfolio/spec.md` — this spec draft (workspace copy)

## Next steps
- Review and adjust textual content (bio, project summaries) for tone and accuracy.
- Confirm preferred public contact info or prefer obfuscation.
- Optional: convert projects to a small JSON data file and use a tiny client-side renderer to make updates easier.
 
Contact publication
- Contact information from the resume (email and phone) has been published on the site as requested by the owner. The Contact section displays the email `gsoumya1210@gmail.com` and phone `+1 9132294771`, plus LinkedIn link.
