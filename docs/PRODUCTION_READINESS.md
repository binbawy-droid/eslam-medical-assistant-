# Eslam Medical Assistant production readiness

This application handles health-related content. Treat all health data as sensitive and all AI output as non-diagnostic unless independently validated.

## Release gates
- [ ] Clean CI install, type check and production build pass.
- [ ] Authentication and authorization are enforced server-side for every patient/user record.
- [ ] Supabase/Firebase rules are least-privilege and covered by automated access-control tests.
- [ ] No personal health information or credentials enter browser logs, analytics, model telemetry or Git.
- [ ] AI responses clearly communicate limitations and direct urgent symptoms to qualified emergency care.
- [ ] Clinical content has authoritative sources, review dates and qualified human review before being presented as medical guidance.
- [ ] Input/output safety, prompt-injection defenses and untrusted document handling are tested.
- [ ] Rate limits, retention, deletion/export, consent and privacy notices are implemented.
- [ ] Backups, restore tests, monitoring and incident response are documented.
- [ ] Production deployment and any external health-data integration receive owner approval.

CI must never use real patient data or make clinical decisions.