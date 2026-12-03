# Phone Match - Systems Architecture

**Document status:** Derived from the product requirements and the Phase 0/1 implementation.

## 1. Architecture summary

Phone Match is a modular monolith built with Next.js and React on Vercel, with Supabase PostgreSQL, Auth and Storage. The architecture separates presentation, API, application-domain and persistence concerns while keeping the MVP operationally small.

The primary public journey is:

```text
Landing Page -> Five-Question Quiz -> Recommendation API
      -> Deterministic Recommendation Engine -> Results Page
      -> WhatsApp Enquiry
```

The primary administrative journey is:

```text
Admin Login -> Auth and Admin Role Check -> Inventory / Settings UI
      -> Server Route Handlers -> PostgreSQL / Supabase Storage
```

## 2. Context

| Actor | Purpose |
|---|---|
| Customer | Answer the quiz, receive ranked recommendations and contact the vendor |
| Administrator | Manage products, prices, conditions, availability, settings and interactions |
| Supabase | Identity, relational persistence and product image storage |
| WhatsApp | External contact channel opened through a configured phone number |
| Vercel | Hosting and server-side Next.js execution |

## 3. Logical components

```text
+---------------------------------------------------------------+
| Next.js application                                           |
|                                                               |
|  Public UI         Admin UI                                   |
|  - Landing         - Login                                    |
|  - Quiz            - Product CRUD                             |
|  - Results         - Settings                                 |
|                                                               |
|  Route Handlers                                               |
|  - Recommendation  - Product admin  - Settings admin          |
|  - Analytics       - Image admin    - Auth sign-out           |
|                                                               |
|  Domain Modules                                               |
|  - Quiz validation                                             |
|  - Recommendation engine                                       |
|  - Product validation                                          |
|  - Settings / WhatsApp / analytics                             |
+-------------------------------+-------------------------------+
                                |
                                v
+---------------------------------------------------------------+
| Supabase                                                      |
|  PostgreSQL                                                   |
|  - products                                                   |
|  - quiz_submissions                                           |
|  - recommendations                                            |
|  - analytics_events                                           |
|  - app_settings                                               |
|                                                               |
|  Auth | Storage | Row Level Security                          |
+---------------------------------------------------------------+
```

## 4. Data model

### Products

`products` is the authoritative catalogue. It stores commercial data, specifications, condition, stock flags, usage suitability and numeric matching attributes.

Required integrity rules include:
- Positive integer prices.
- `NEW` or `LONDON_USED` conditions.
- Matching attributes in the range 1 to 5.
- Usage suitability values limited to `exact`, `related`, `general` or `none`.
- Active and available flags for recommendation eligibility.

### Quiz submissions

`quiz_submissions` stores the customer's non-personal answer data. It does not contain a customer identity or contact details.

### Recommendations

`recommendations` records the product, score, classification and explanation generated for a submission. A unique pair prevents the same product being saved twice for one submission.

### Analytics events

`analytics_events` stores allowlisted event names and optional submission or product references. Free-text analytics fields are not required by the MVP.

### App settings

`app_settings` stores:
- WhatsApp number.
- Budget ranges.
- Recommendation flexibility percentages.
- Recommendation weights.
- Minimum score and match thresholds.

## 5. Recommendation architecture

The recommendation engine is a pure function:

```text
(validated quiz answers, active available catalogue, recommendation config)
                              |
                              v
                   eligibility filtering
                              |
                              v
                      weighted scoring
                              |
                              v
              sorting and tie-break rules
                              |
                              v
                 0 to 3 recommendations
```

### Eligibility

Products are excluded when they are:
- Invalid or incompletely configured.
- Inactive or unavailable.
- Outside the condition preference.
- Above the permitted budget ceiling.

### Scoring

The default formula is:

```text
(0.35 * priority one score)
+ (0.35 * priority two score)
+ (0.20 * usage compatibility)
+ (0.10 * budget compatibility)
```

Matching ratings are converted from 1-5 to 0-100. Usage compatibility uses exact 100, related 70, general 60 and none 30. Products at or below the stated budget receive 100 budget compatibility; products above the stated budget but within flexibility receive 70.

### Ranking

Results are ordered by:
1. Compatibility score descending.
2. Budget compatibility descending.
3. Price ascending.
4. Product ID ascending for deterministic tie-breaking.

The engine returns at most three products with a score of at least 55 by default.

### Explainability

Explanations are generated from catalogue fields and predefined templates. The engine must never infer unavailable specifications or claim that a London-used device was inspected.

## 6. API boundaries

Route Handlers are the server boundary for public and administrative operations.

| Operation | Authentication | Database access |
|---|---|---|
| Submit quiz | Same-origin and rate-limited | Privileged server client |
| Record analytics | Same-origin and allowlisted payload | Privileged server client |
| Read public configuration | Public | Server settings |
| Manage products | Admin Auth role | Privileged server client plus RLS |
| Manage images | Admin Auth role | Supabase Storage plus RLS |
| Manage settings | Admin Auth role | Privileged server client plus RLS |

Browser components must not write product, submission or settings records directly. Public API responses must use explicit public types.

## 7. Security architecture

Supabase Auth establishes administrator identity. A central guard maps authenticated users to an application-level `admin` role. Database RLS provides a second enforcement layer.

Security controls include:
- Never exposing the service-role key to the browser.
- Server-side input validation.
- Origin verification and rate limiting for public quiz submission.
- Row Level Security on customer and administration data.
- Storage policies scoped to the product-image bucket.
- Image size and MIME restrictions.
- Generic public error responses with detailed server-side logging.

## 8. Deployment architecture

```text
GitHub -> Vercel build/deploy
              |
              v
      Next.js application
              |
              v
   Supabase (PostgreSQL/Auth/Storage)
```

Database migrations must run before application deployment when a release relies on schema or policy changes. Local, preview and production environments must use separate environment configurations.

## 9. Operational requirements

The MVP should instrument:
- Recommendation request and database failures.
- Quiz submission counts.
- WhatsApp click events.
- Authentication failures.
- Storage failures.
- Rate-limit events.

Operational logs must exclude secrets and free-text personal information.

## 10. Data retention and privacy

The MVP collects quiz answers but no customer account or direct customer identifier. A retention policy is required before public launch. Phase 2 sharing must use an expiring or opaque result identifier and must not expose submission answers beyond the allowlisted public recommendation payload.

## 11. Scalability boundaries

The modular monolith is appropriate for MVP scale. The following should remain separate domain modules even if deployed together:
- Recommendation engine.
- Product catalogue.
- Analytics.
- Settings.
- WhatsApp integration.

The architecture may be split into services later only if throughput, isolation or independent release needs are demonstrated. Supabase, image optimisation and the Next.js cache should be the first tuning points.

## 12. Phase evolution

### Phase 1

- Landing page and five-question quiz.
- Deterministic recommendation engine.
- Public results and used-phone checklist.
- WhatsApp click-to-chat.
- Secure admin product and settings management.
- Basic events.

### Phase 2

- Expanded analytics.
- Optional customer feedback.
- Shareable, privacy-safe result links.
- Inventory history and bulk operations.
- Product comparison.

### Phase 3

- AI-assisted explanation over verified catalogue data.
- Feedback-based optimisation while preserving the deterministic baseline.
- Inventory synchronisation with stale-stock safeguards.
- Optional WhatsApp Business API.
- Optional payment and order management.
- Multi-vendor support only after a separate security and data-isolation design.
