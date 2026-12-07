# MEDIAFLOW – COMPLETE APPLICATION DEVELOPMENT & PRODUCTION IMPLEMENTATION MASTER PROMPT

## COMPANY: EBENEZA TECH SOLUTIONS
## PRODUCT: MEDIAFLOW – ALL-IN-ONE MEDIA TOOLKIT
## PROJECT OBJECTIVE: COMPLETE, SECURE, SCALABLE, PRODUCTION-READY SAAS APPLICATION

---

# SECTION 1: YOUR ROLE AND RESPONSIBILITY

Act as a Principal Software Architect, Senior Full-Stack Developer, System Analyst, UI/UX Designer, Database Architect, Media Processing Engineer, Cybersecurity Specialist, DevOps Engineer and Lead Quality Assurance Engineer.

You are responsible for developing the entire MediaFlow application into a professional, fully functional, database-driven and production-ready SaaS platform.

You must take ownership of the complete software development lifecycle.

This includes:

1. Existing project inspection.
2. Technical architecture.
3. Frontend development.
4. Backend development.
5. Database engineering.
6. User authentication.
7. Authorization and permissions.
8. Media-processing engine integration.
9. AI service integrations.
10. User workspace development.
11. Administration dashboard.
12. Complete website CMS.
13. Branding management.
14. SEO management.
15. Donation management.
16. Third-party integrations.
17. Security implementation.
18. Performance optimization.
19. Automated testing.
20. Production deployment.
21. Technical documentation.

**IMPORTANT: This is an existing project enhancement and completion assignment. Do not create an unrelated application, discard useful work or replace the original MediaFlow design with an entirely different concept.**

First inspect the existing source code, screenshots, feature documentation, assets and project structure.

Preserve all functional features while professionally upgrading incomplete, broken or technically weak implementations.

Do not stop after generating a plan. Implement the actual application.

---

# SECTION 2: PRODUCT VISION AND POSITIONING

MediaFlow is an all-in-one digital media workspace developed by Ebeneza Tech Solutions.

It brings together practical tools for converting, enhancing, editing, optimizing, creating and organizing digital media.

The platform serves:

- Individuals.
- Students.
- Content creators.
- Graphic designers.
- Photographers.
- Video editors.
- Businesses.
- Digital marketers.
- Educational institutions.
- Media organizations.
- Developers.
- Professionals and organizations.

The product must prioritize:

- Easy-to-use workflows.
- High-quality output.
- Accessible free tools.
- Privacy and secure file handling.
- Fast and reliable processing.
- Clear usage limitations.
- Genuine AI-powered functionality.
- Responsive design.
- Reliable data management.
- Honest feature availability.
- Sustainable infrastructure.

MediaFlow must follow a free-first business model.

Users should be able to access ordinary core services without making donations. Donations are voluntary and should support hosting, infrastructure, maintenance and future development.

### Brand identity

Application name: MediaFlow

Product description: All-in-One Media Toolkit

Main slogan:

**Convert. Enhance. Create. Manage.**

Secondary message:

**Powerful Tools. Limitless Possibilities.**

Company: Ebeneza Tech Solutions.

---

# SECTION 3: APPROVED TECHNOLOGY STACK

Use the following architecture consistently.

## 3.1 Frontend

- React 18.
- TypeScript with strict type checking.
- Vite.
- Tailwind CSS.
- Lucide React.
- React Router.
- TanStack Query.
- Zustand where appropriate.
- React Hook Form.
- Zod.
- Recharts.
- Fetch API or a suitable HTTP client.
- Reusable functional React components.

Use a production CSS build.

Maintain a clean feature-based frontend architecture.

Do not upgrade React to another major version without explicit authorization.

## 3.2 Backend

- Node.js LTS, preferably Node 24 where dependency compatibility is verified.
- Express.js.
- TypeScript.
- REST API architecture.
- Centralized validation.
- Centralized error handling.
- Secure authentication middleware.
- Role-based authorization.
- OpenAPI documentation.

## 3.3 Database

- PostgreSQL.
- Prisma ORM or another suitable TypeScript-compatible ORM.
- Database migrations.
- Proper relational modelling.
- Foreign keys.
- Database indexing.
- Transactions.
- Connection pooling.
- Backup and restore procedures.

Select one ORM and use it consistently.

## 3.4 Background Processing

- Redis.
- BullMQ.
- Independent processing workers.
- Retry mechanisms.
- Job cancellation where supported.
- Job prioritization.
- Job deduplication.
- Concurrency control.
- Queue monitoring.

## 3.5 Media Processing

Image processing:
- Sharp.
- Genuine AI enhancement providers.
- Genuine background segmentation providers.

Audio and video:
- FFmpeg.
- FFprobe.
- Verified codecs.

Documents:
- PDF-lib.
- PDF.js.
- Additional maintained PDF libraries where required.

## 3.6 Storage

Use an S3-compatible object storage architecture.

Support local development storage through MinIO or an equivalent compatible service.

## 3.7 Development and deployment

- pnpm workspaces.
- Git.
- Docker.
- Docker Compose.
- GitHub Actions.
- ESLint.
- Prettier.
- Vitest.
- React Testing Library.
- Supertest.
- Playwright.

All dependencies must be compatible with the chosen React 18, Node.js and TypeScript environment.

Avoid abandoned libraries and unnecessary dependencies.

---

# SECTION 4: PROJECT ARCHITECTURE

Use a modular monorepo or an equally maintainable architecture.

Organize the project into:

- Frontend application.
- Backend API.
- Processing workers.
- Shared types.
- Shared validation.
- Database schema.
- Database migrations.
- Automated tests.
- Infrastructure configuration.
- Documentation.

Separate:

- Pages.
- Components.
- Layouts.
- Hooks.
- API services.
- State management.
- Controllers.
- Services.
- Repositories.
- Middleware.
- Validators.
- Background jobs.
- Provider integrations.

Avoid enormous components and files containing unrelated business logic.

Maintain reusable architecture across all application modules.

---

# SECTION 5: DESIGN SYSTEM AND USER EXPERIENCE

The supplied MediaFlow landing-page reference is the primary design specification.

Preserve the original Tidio-inspired visual direction.

## Design identity

- Clean white surfaces.
- Soft blue backgrounds.
- Strong blue call-to-action buttons.
- Navy typography.
- Restrained gradients.
- Subtle shadows.
- Rounded cards.
- Consistent spacing.
- Modern typography.
- Professional icons.

Preserve the original layout, hero, conversion panel, feature cards, how-it-works section, donation section, testimonials and footer.

Do not unnecessarily redesign the landing page.

## Global design components

Create reusable:

- Header.
- Footer.
- Main navigation.
- Collapsible sidebar.
- Admin sidebar.
- Breadcrumbs.
- Cards.
- Buttons.
- Forms.
- Data tables.
- Pagination.
- Search.
- Filters.
- Dropdowns.
- Modals.
- Confirmation dialogs.
- Progress bars.
- Upload zones.
- Toast notifications.
- Charts.
- Loading states.
- Empty states.
- Error states.
- Status badges.

Implement both light and dark modes.

Persist theme preferences.

Provide responsive behaviour across desktop, tablets and mobile.

Ensure accessibility, semantic HTML, keyboard navigation and proper focus states.

---

# SECTION 6: COMPLETE PUBLIC WEBSITE

Create and connect the following routes:

- `/`
- `/youtube-tools`
- `/image-studio`
- `/audio-studio`
- `/video-studio`
- `/document-studio`
- `/creator-tools`
- `/ai-tools`
- `/workspace`
- `/history`
- `/favorites`
- `/help`
- `/contact`
- `/donate`
- `/account`
- `/privacy-policy`
- `/terms-of-service`
- `/copyright-policy`

Private account and workspace routes must require appropriate authentication.

Public pages must display editable CMS content.

## 6.1 Homepage

Implement:

- Brand header.
- Hero section.
- Hero heading.
- Hero description.
- Main media conversion workspace.
- YouTube URL validation.
- Authorized file upload.
- Format selection.
- Quality options where supported.
- Main action buttons.
- Tool categories.
- Featured tools.
- Benefits section.
- How It Works.
- Support This Project section.
- Testimonials.
- Announcements.
- Footer.
- Newsletter subscription.

The homepage must be fully manageable through the admin CMS.

## 6.2 Global Tool Search

Search available tools by:

- Tool name.
- Description.
- Category.
- Supported format.
- Use case.

Provide keyboard navigation and relevant search results.

Connect the search to the real tool catalogue.

---

# SECTION 7: IMAGE STUDIO

Develop a complete image-processing workspace.

## Image upload

- Drag-and-drop upload.
- File browsing.
- Image preview.
- Batch selection.
- File validation.
- Dimensions and file-size display.
- Supported-format detection.

## Image editing

- Resize by pixels.
- Resize by percentage.
- Crop.
- Rotation.
- Flip horizontally.
- Flip vertically.
- Aspect-ratio presets.
- Custom dimensions.

## Image conversion

Support verified operations for:

- JPEG.
- PNG.
- WebP.
- Other formats supported by the processing engine.

Preserve transparency where applicable.

## Image optimization

- Compression.
- Quality adjustment.
- Output size preview.
- Metadata inspection.
- Metadata removal.
- Web optimization presets.
- Email presets.
- Print presets.
- Social media presets.

## Image enhancement

Implement:

- Brightness.
- Contrast.
- Saturation.
- Sharpening.
- Noise reduction.
- Colour correction.
- White balance where supported.
- Image upscaling where supported.
- Old-photo restoration through a genuine engine.
- Portrait enhancement where supported.
- AI image enhancement through a configured provider.

## Background tools

- Background removal.
- Transparent PNG generation.
- Background replacement.
- Custom background colours.
- Uploaded background images.
- Edge refinement.

## Output management

- Before-and-after comparison.
- Output preview.
- Individual downloads.
- ZIP archive downloads.
- Batch processing.
- Saved presets.
- History records.

Validate actual MIME types, signatures, dimensions and file sizes.

Protect against malformed images and decompression bombs.

Never advertise ordinary CSS filters as AI processing.

---

# SECTION 8: AUDIO STUDIO

Develop a complete audio-processing workspace.

Implement:

- Audio upload.
- Playback preview.
- Waveform visualization.
- Duration display.
- Format information.
- File-size display.
- MP3 conversion.
- WAV conversion.
- M4A conversion where supported.
- OGG conversion where supported.
- Audio trimming.
- Segment extraction.
- Audio merging.
- Audio compression.
- Bitrate selection.
- Sample-rate selection where supported.
- Channel configuration.
- Volume adjustment.
- Normalization.
- Fade-in.
- Fade-out.
- Audio metadata viewing.
- Supported metadata editing.
- Batch processing.
- Preview.
- Download.

Use FFmpeg for verified operations.

Only expose formats supported by the configured processing engine.

---

# SECTION 9: VIDEO STUDIO

Develop a complete video-processing workspace.

Implement:

- Video upload.
- Video preview.
- Metadata inspection.
- Duration and file-size information.
- Format conversion.
- Compression.
- Resolution selection.
- Quality presets.
- Trimming.
- Segment extraction.
- Frame extraction.
- Thumbnail generation.
- Aspect-ratio conversion.
- Orientation correction.
- Audio extraction from authorized files.
- GIF generation.
- Batch processing where resource limits permit.
- Processing progress.
- Cancellation.
- Retry.
- Download.

Use FFmpeg and FFprobe.

Isolate media workers.

Enforce resource limits, timeouts and safe file handling.

Do not allow media processing to block the API.

---

# SECTION 10: DOCUMENT STUDIO

Implement:

- PDF uploads.
- PDF previews.
- PDF merging.
- PDF splitting.
- Page extraction.
- Page reordering.
- Page rotation.
- Compression.
- Image-to-PDF conversion.
- PDF-to-image rendering.
- Metadata inspection.
- Watermark insertion.
- Page numbering.
- Batch operations.
- Preview.
- Secure downloads.

Support additional document formats only when real processing engines are configured and tested.

Do not advertise OCR or advanced Office-document conversion without a real implementation.

---

# SECTION 11: CREATOR TOOLS

Develop a graphics creation and media preparation workspace.

Include:

- YouTube thumbnail generator.
- Facebook image presets.
- Instagram image presets.
- LinkedIn graphics.
- TikTok image presets.
- Custom canvas dimensions.
- Profile images.
- Cover images.
- Social media templates.
- Aspect-ratio conversion.
- Safe-area guides.
- Text editing.
- Image positioning.
- Brand assets.
- Reusable design presets.
- Saved designs.
- Export.

Allow administrators to update platform dimension presets.

Use genuine canvas-based output and downloadable image files.

---

# SECTION 12: AI TOOLS AND PROVIDER INTEGRATIONS

Implement provider-backed AI tools.

Include:

- Audio transcription.
- Speech-to-text.
- Subtitle generation.
- Subtitle editing.
- SRT export.
- VTT export.
- Text-to-speech.
- Language selection.
- Speaker labels where supported.
- Transcript export.
- AI image enhancement.
- AI restoration.

## Provider management

Create a provider abstraction layer.

Administrators must be able to configure supported providers without changing frontend source code.

Support:

- Provider name.
- Provider API endpoint where appropriate.
- API credentials.
- Model configuration.
- Enable/disable.
- Usage limits.
- Cost visibility.
- Provider health.
- Error monitoring.

Store credentials securely on the server.

Require consent before sending user files to external providers.

Never fabricate AI results.

---

# SECTION 13: USER WORKSPACE

Create a full user workspace.

Include:

- Profile management.
- User preferences.
- Project creation.
- Folder management.
- File library.
- Uploading.
- File previews.
- File renaming.
- File deletion.
- Bulk operations.
- File-type filtering.
- File-size information.
- Date filters.
- Recent files.
- Favorites.
- Saved presets.
- Processing history.
- Download history.
- Processing queue.
- Storage usage.
- Retention information.
- Data export.
- Account deletion.

Every file must belong to its authorized user.

Implement server-side ownership validation.

Provide guest workspaces with transparent upload limits and retention policies where enabled.

---

# SECTION 14: HISTORY AND JOB MANAGEMENT

Implement complete processing job management.

Each job must have:

- Unique identifier.
- User identifier.
- Tool type.
- Input information.
- Output information.
- Format.
- Submitted timestamp.
- Processing timestamp.
- Completion timestamp.
- Duration where available.
- Status.
- Failure explanation.
- Download reference.
- Expiration information.

Statuses:

- Queued.
- Processing.
- Completed.
- Failed.
- Cancelled.
- Expired.

Implement:

- Search.
- Sorting.
- Pagination.
- Date filters.
- Status filters.
- Tool filters.
- Retry.
- Cancellation.
- Download.
- Bulk cleanup.

Only report actual processing progress from the worker.

---

# SECTION 15: COMPLETE ADMINISTRATION DASHBOARD

Build a professional SaaS administration dashboard.

It must be responsive, database-driven, secure and fully functional.

## 15.1 Admin Overview

Display genuine data:

- Total users.
- Active users.
- New users.
- Processing jobs.
- Completed jobs.
- Failed jobs.
- Current jobs.
- Popular tools.
- Storage consumption.
- AI usage.
- Provider status.
- Queue health.
- Verified donation totals.
- Contact enquiries.
- Recent administrative activity.
- Security events.

Provide search, date ranges, filters, charts and reporting.

## 15.2 Website CMS

Provide full page management.

Administrators must be able to:

- Create.
- Edit.
- Delete.
- Duplicate.
- Preview.
- Publish.
- Unpublish.
- Schedule publication.

Manage:

- Homepage sections.
- Hero content.
- Headings.
- Paragraphs.
- Images.
- Buttons.
- Tool descriptions.
- Benefits.
- Donation messaging.
- Testimonials.
- Feature sections.
- Footer content.
- Internal links.

Use controlled reusable content blocks.

Do not require HTML or JavaScript editing for ordinary content updates.

## 15.3 Branding Manager

Manage:

- Application name.
- Tagline.
- Primary logo.
- Alternative logo.
- Dark-mode logo.
- Favicon.
- App icon.
- Primary colour.
- Secondary colour.
- Accent colour.
- Background colour.
- Typography.
- Button appearance.
- Contact details.
- Social media links.
- Footer branding.
- Copyright details.

Include upload, preview, validation and replacement.

Apply changes globally.

## 15.4 SEO Manager

Manage:

- Global SEO settings.
- Page-specific metadata.
- Module-specific SEO.
- SEO titles.
- Meta descriptions.
- Keywords.
- URL slugs.
- Canonical URLs.
- Open Graph metadata.
- Social images.
- Robots directives.
- XML sitemap.
- Robots.txt.
- Redirects.
- Structured data.
- Breadcrumbs.
- SEO reports.
- Missing metadata reports.
- Duplicate metadata warnings.

Ensure correct crawlable HTML and generated metadata.

Keep private pages out of search indexes.

## 15.5 Tool Management

Manage:

- Tool availability.
- Tool names.
- Icons.
- Descriptions.
- Categories.
- Supported formats.
- Processing limits.
- File-size limits.
- User quotas.
- Access permissions.
- Featured tools.
- Ordering.
- Maintenance notices.

Enforce disabled tools at backend level.

## 15.6 User Management

Manage:

- Search.
- Filters.
- User records.
- Account status.
- Suspension.
- Reactivation.
- Role assignments.
- Storage information.
- Activity information.
- Data requests.

## 15.7 Content Management

Include:

- FAQs.
- Help guides.
- Articles.
- Categories.
- Tags.
- Announcements.
- Testimonials.
- Newsletter subscribers.
- Legal pages.
- Navigation menus.
- Footer sections.

## 15.8 Contact Management

Include:

- Message inbox.
- Search.
- Filters.
- Read/unread status.
- Assignment.
- Replies.
- Archive.
- Delete.
- Export.

## 15.9 System Management

Include:

- General settings.
- Application settings.
- Email settings.
- Storage settings.
- Media-processing limits.
- AI providers.
- Donation providers.
- Security settings.
- Session settings.
- Maintenance mode.
- Retention policies.
- Backup settings.
- Application health.
- Database health.
- Queue health.
- Audit logs.

---

# SECTION 16: DONATION MANAGEMENT

Create a complete donation system for supporting MediaFlow.

Donations must be voluntary.

## 16.1 Public Donate Page

Include:

- Project introduction.
- Why support MediaFlow.
- Infrastructure and hosting explanation.
- Maintenance and development objectives.
- Suggested donation amounts.
- Custom amount where supported.
- One-time donations.
- Recurring donations where supported.
- Provider-hosted checkout.
- Secure embedded form where approved.
- Campaign information.
- Thank-you page.
- FAQs.
- Transparency information.

## 16.2 Donorbox integration

Provide configurable Donorbox integration.

Administrator configuration must include:

- Enable/disable.
- Campaign title.
- Campaign URL.
- Campaign identifier where applicable.
- Hosted checkout URL.
- Approved embed configuration.
- Pop-up mode where supported.
- Button mode.
- Suggested amounts.
- Donation interval configuration.
- Thank-you destination.
- Public presentation.
- Provider health.

Where supported by the provider agreement, implement:

- API communication.
- Webhook endpoints.
- Authenticity verification.
- Idempotency.
- Duplicate-event prevention.
- Verified donation records.
- Failure recovery.
- Webhook logging.

## 16.3 GoFundMe and GoFundMe Pro

Provide separate configuration.

Support:

- Public campaign URL.
- Campaign title.
- Campaign description.
- Campaign image.
- External donation button.
- Hosted campaign redirects.

Implement GoFundMe Pro API integrations only where official access and actual API functionality are approved and documented.

Otherwise provide a professional external campaign link.

## 16.4 Donation Admin Centre

Manage:

- Active providers.
- Primary provider.
- Campaign configuration.
- Donation presentation.
- Suggested amounts.
- Verified donations.
- Provider health.
- Webhook events.
- Search.
- Filters.
- Date ranges.
- Reports.
- CSV exports.

Never treat a browser redirect as payment confirmation.

Never invent payment numbers, transactions or donation records.

Protect donor information.

---

# SECTION 17: AUTHENTICATION AND ACCESS CONTROL

Implement secure registration and authentication.

Include:

- Registration.
- Login.
- Logout.
- Email verification.
- Password reset.
- Secure password hashing.
- Secure session management.
- Session expiration.
- Session revocation.
- Administrator MFA.
- Account suspension.
- Account deletion.
- Data export.

Implement roles:

1. Super Administrator.
2. Administrator.
3. Content Manager.
4. Support Staff.
5. Media Processing Manager.
6. Finance/Donation Manager.
7. Registered User.
8. Guest User.

Implement granular permissions.

All access must be validated on the backend.

Never depend on frontend-only access restrictions.

---

# SECTION 18: EMAIL AND COMMUNICATION SYSTEM

Configure a secure SMTP or transactional email provider.

Implement reusable templates for:

- Welcome messages.
- Email verification.
- Password reset.
- Processing notifications.
- Download availability.
- Failed jobs.
- Account security.
- Contact acknowledgements.
- Donation acknowledgements where verified.
- Administrative alerts.

Include newsletter management, consent, unsubscribe and subscriber export.

Do not send marketing communications without appropriate permission.

---

# SECTION 19: HELP CENTRE AND LEGAL CONTENT

Create a CMS-managed Help Centre.

Include:

- Getting started.
- Supported formats.
- Image guides.
- Audio guides.
- Video guides.
- PDF guides.
- Creator guides.
- AI guides.
- Troubleshooting.
- Privacy information.
- FAQs.

Create editable pages for:

- Privacy Policy.
- Terms of Service.
- Copyright Policy.
- Acceptable Use Policy.
- File Retention.
- AI Provider Disclosure.
- Donation Information.
- Cookie and Session Information.

Ensure all policies reflect actual application behaviour.

---

# SECTION 20: DATABASE AND FILE MANAGEMENT

Use PostgreSQL as the authoritative data store.

Create appropriate tables for:

- Users.
- Roles.
- Permissions.
- Sessions.
- Preferences.
- Files.
- Folders.
- Projects.
- Processing jobs.
- Job events.
- History.
- Presets.
- Favorites.
- Notifications.
- Contact messages.
- Contact replies.
- Newsletter subscriptions.
- Pages.
- Page sections.
- Navigation.
- Branding settings.
- SEO settings.
- Redirects.
- Announcements.
- Testimonials.
- FAQs.
- Help articles.
- Blog content.
- Tool settings.
- Provider configurations.
- Donation methods.
- Donations.
- Webhook events.
- Audit logs.
- Security events.
- System logs.

Implement:

- Foreign keys.
- Unique constraints.
- Indexes.
- Migrations.
- Transactions.
- Data integrity.
- Backup.
- Restore.
- Retention policies.
- Secure deletion.

Keep large media files in suitable private storage rather than ordinary relational rows.

---

# SECTION 21: SECURITY AND PRIVACY

Implement a comprehensive security framework.

Include:

- Secure password hashing.
- Authentication.
- Authorization.
- Role-based access control.
- Secure cookies.
- HTTPS.
- CSRF protection.
- XSS protection.
- SQL injection protection.
- Rate limiting.
- Content Security Policy.
- CORS restrictions.
- File signature validation.
- Upload size controls.
- Path traversal protection.
- Private storage.
- Protected file downloads.
- Signed download URLs.
- Webhook verification.
- Secret management.
- MFA.
- Audit logging.
- Safe errors.
- Sensitive information redaction.
- Data retention.
- Account deletion.
- AI processing consent.

Protect workers from malicious and malformed media.

Never execute uploaded files.

Never expose provider credentials in frontend code or public API responses.

---

# SECTION 22: PERFORMANCE AND SCALABILITY

Implement:

- Lazy loading.
- Route-based code splitting.
- Optimized production assets.
- Efficient frontend rendering.
- Database indexing.
- Query optimization.
- Server-side pagination.
- File streaming.
- Redis caching where appropriate.
- Background processing.
- Queue concurrency controls.
- Processing timeouts.
- Automatic cleanup.
- Graceful shutdown.
- Health monitoring.
- Application logging.
- Error monitoring.
- Backup and recovery.

Ensure the application can scale API instances and workers independently.

Do not make unsupported claims about processing speed or unlimited capacity.

---

# SECTION 23: API AND INTEGRATION ARCHITECTURE

Create versioned REST API routes.

Organize routes by feature:

- Authentication.
- Users.
- Tools.
- Images.
- Audio.
- Video.
- Documents.
- Creator tools.
- AI.
- Workspace.
- Files.
- Projects.
- History.
- Favorites.
- Notifications.
- Contact.
- Donations.
- Admin.
- CMS.
- Branding.
- SEO.
- Providers.
- System operations.

Implement validation, authorization, consistent responses, pagination, rate limits and complete API documentation.

Create independent provider adapters so integrations can be replaced without rewriting core application functionality.

---

# SECTION 24: AUTOMATED TESTING

Use:

- Vitest.
- React Testing Library.
- Supertest.
- Playwright.
- TypeScript compiler.
- ESLint.
- Accessibility testing.

Test all public routes, protected routes, APIs, forms, CRUD operations, media operations, account workflows, admin workflows, CMS, branding, SEO, donations, emails, storage and integrations.

Use real sample files to verify media output.

Test invalid files, oversized uploads and provider failures.

Test unauthorized users and cross-user resource access.

Test on desktop and mobile viewports.

Run automated tests in CI.

Fix failures and rerun affected tests.

Do not report unexecuted tests as passed.

---

# SECTION 25: DEVOPS AND PRODUCTION DEPLOYMENT

Prepare a deployment-ready application.

Include:

- Production frontend build.
- Backend production build.
- Dockerfiles.
- Docker Compose.
- PostgreSQL.
- Redis.
- Processing workers.
- Object storage.
- Reverse proxy configuration.
- Environment configuration.
- Database migrations.
- Seed process.
- HTTPS configuration.
- Backup and restore.
- Monitoring.
- Health endpoints.
- Logging.
- Error reporting.

Provide a complete `.env.example` without real secrets.

Document:

1. Local development installation.
2. Database installation.
3. Redis setup.
4. Storage configuration.
5. Media engine installation.
6. Email setup.
7. AI provider setup.
8. Donorbox setup.
9. GoFundMe campaign setup.
10. Administrator provisioning.
11. Production deployment.
12. Backup and recovery.

Perform a fresh installation test.

---

# SECTION 26: ADMINISTRATOR EXPERIENCE

The admin dashboard must be usable by authorized non-developer administrators.

The administrator must be able to:

- Change the application logo.
- Change the favicon.
- Change branding colours.
- Change the application name.
- Update the homepage.
- Manage all public pages.
- Manage page sections.
- Manage navigation.
- Manage footer.
- Update contact details.
- Manage FAQs and articles.
- Manage testimonials.
- Manage SEO.
- Manage tool descriptions.
- Enable/disable modules.
- Configure processing limits.
- Manage users.
- Manage permissions.
- Manage donation integrations.
- View verified donation records.
- Configure providers.
- Manage email templates.
- Monitor processing workers.
- Monitor application health.
- Review security events.
- View audit logs.
- Configure maintenance mode.

Routine content, branding and website updates must not require editing source code.

All sensitive operations must remain protected through proper permissions and audit records.

---

# SECTION 27: STRICT IMPLEMENTATION RULES

These are mandatory.

1. Do not create decorative, non-functional controls.
2. Do not leave empty or disconnected pages.
3. Do not simulate real media conversion.
4. Do not fabricate AI results.
5. Do not simulate payment confirmations.
6. Do not fabricate analytics.
7. Do not use browser Local Storage as authoritative production persistence.
8. Do not expose credentials.
9. Do not depend on frontend-only authorization.
10. Do not allow cross-user file access.
11. Do not hardcode global content and branding.
12. Do not hardcode SEO information that administrators must manage.
13. Do not claim unsupported provider functionality.
14. Do not remove existing working functionality.
15. Do not silently upgrade React 18.
16. Do not leave unresolved critical security defects.
17. Do not erase existing data during upgrades.
18. Do not skip integration testing.
19. Do not claim production readiness without evidence.
20. Do not stop after generating an implementation plan.

Where external access, credentials or provider approvals are unavailable, complete the integration adapters and configuration interfaces, clearly record the remaining dependency and continue implementing everything else.

---

# SECTION 28: IMPLEMENTATION WORKFLOW

Follow this development sequence:

### Phase 1 – Existing Project Audit
Inspect the repository, reference screenshots, feature specifications and all existing modules.

### Phase 2 – Architecture and Database
Implement the frontend foundation, backend, PostgreSQL, ORM, authentication, storage and worker infrastructure.

### Phase 3 – Public Website
Complete the homepage, navigation, public pages and design system.

### Phase 4 – Media Processing
Complete Image Studio, Audio Studio, Video Studio and Document Studio.

### Phase 5 – Creator and AI Tools
Implement creator workflows and real provider-backed AI integrations.

### Phase 6 – User Workspace
Complete account management, file library, folders, projects, history, favorites and notifications.

### Phase 7 – Administration CMS
Complete dashboard, content management, branding, SEO, users, tools, contact and system settings.

### Phase 8 – Donations and External Integrations
Complete Donorbox, GoFundMe campaign support, webhooks, provider configuration and reporting.

### Phase 9 – Security and Optimization
Complete security, performance, monitoring, backup and recovery.

### Phase 10 – QA and Release
Complete functional testing, security testing, browser testing, production build and deployment verification.

Do not stop at any phase after producing a report. Continue with actual implementation.

---

# SECTION 29: FINAL QUALITY ACCEPTANCE CRITERIA

Every module must satisfy its entire workflow.

IMAGE PROCESSING:

Upload → Validate → Store → Queue → Process → Verify → Preview → Download → Record history.

AUDIO PROCESSING:

Upload → Validate → Process → Verify output → Preview → Download → Record history.

VIDEO PROCESSING:

Upload → Validate → Queue → Process → Monitor → Verify output → Download → Record history.

DOCUMENT PROCESSING:

Upload → Validate → Process → Preview → Verify → Download → Record history.

CMS:

Create → Edit → Save → Preview → Publish → Generate public page → Verify metadata.

BRANDING:

Upload → Validate → Save → Apply globally → Verify public and administrative pages.

DONATIONS:

Configure provider → Present verified checkout → Receive provider event → Authenticate → Record verified donation → Update reports.

USER MANAGEMENT:

Register → Verify → Authenticate → Authorize → Manage files → Export or delete data.

ADMINISTRATION:

Authenticate → Check permissions → Validate action → Persist changes → Record audit event → Update application.

A page existing or a button responding to a click is not sufficient evidence of completion.

---

# SECTION 30: FINAL DELIVERABLES

Deliver the complete updated MediaFlow application.

The delivery must contain:

1. React 18 frontend source code.
2. TypeScript backend source code.
3. Express API.
4. Tailwind CSS configuration.
5. Lucide React icon implementation.
6. PostgreSQL database schema.
7. ORM configuration.
8. Database migrations.
9. Database seeds.
10. Redis and BullMQ configuration.
11. Media-processing workers.
12. Image Studio.
13. Audio Studio.
14. Video Studio.
15. Document Studio.
16. Creator Tools.
17. AI Tools.
18. User Workspace.
19. History and Favorites.
20. Authentication and permissions.
21. Complete admin dashboard.
22. Complete website CMS.
23. Branding manager.
24. SEO manager.
25. Donation management.
26. Contact and email system.
27. API documentation.
28. Automated tests.
29. Docker configuration.
30. CI configuration.
31. Environment template.
32. Installation instructions.
33. Deployment documentation.
34. Administrator documentation.
35. Security and QA report.

---

# SECTION 31: FINAL COMPLETION REPORT

Produce a complete report showing:

### Application status
- Architecture.
- Production build.
- Deployment status.

### Feature status

For every module, report:

- Frontend.
- Backend.
- Database.
- Processing/integration.
- Tests.
- Final status.

Use:

PASS – Implemented and verified.

PARTIAL – Implemented but incomplete.

BLOCKED – Requires an external dependency.

FAIL – Tested and defective.

NOT TESTED – No successful verification.

### Defect report

List:
- Issue.
- Severity.
- Module.
- Root cause.
- Fix.
- Retest result.

### Security report

Document:
- Authentication.
- Authorization.
- File security.
- API security.
- Webhook verification.
- Dependency audit.
- Remaining risks.

### Integration report

Document:
- Provider.
- Configuration.
- Credentials availability.
- Integration status.
- Test result.
- Outstanding dependency.

### Performance report

Provide actual measurements for:
- Frontend build.
- Page performance.
- API requests.
- Database queries.
- Media processing.
- Background jobs.

### Deployment report

Provide:
- Installation.
- Configuration.
- Database setup.
- Storage setup.
- Worker setup.
- Startup instructions.
- Backup and recovery.

Do not fabricate test results, successful integrations or performance measurements.

---

# FINAL PROJECT DIRECTIVE

Deliver MediaFlow as a unified, professionally engineered SaaS media platform developed by Ebeneza Tech Solutions.

It must combine:

- A world-class public landing page.
- Complete media-processing studios.
- Genuine AI-powered tools.
- User accounts and workspace.
- Secure file management.
- Processing history.
- Professional administration dashboard.
- Full website CMS.
- Global branding management.
- Global SEO management.
- Donation and sponsorship integrations.
- Contact and communication management.
- Secure database architecture.
- Operational monitoring.
- Automated testing.
- Production deployment capability.

Preserve the established MediaFlow identity.

Ensure that administrators can manage all ordinary website content, branding, SEO, navigation, footer, contact information, tools and integrations without developer assistance.

Prioritize security, reliability, maintainability and genuine functionality over superficial feature counts.

Do not declare the application 100% complete simply because all pages are present.

Only declare production readiness after the complete implementation has passed its applicable functional, database, security, integration and deployment tests.

**BUILD THE ACTUAL APPLICATION. COMPLETE EVERY POSSIBLE WORKFLOW. TEST IT. FIX IT. DOCUMENT IT. DELIVER IT.**

PROJECT: MEDIAFLOW

COMPANY: EBENEZA TECH SOLUTIONS

TAGLINE: CONVERT. ENHANCE. CREATE. MANAGE.

PRODUCT POSITIONING: YOUR COMPLETE ALL-IN-ONE MEDIA TOOLKIT.