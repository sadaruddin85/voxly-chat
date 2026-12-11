# Voxly Chat tenant/session isolation plan

The current chat endpoint accepts a client-supplied sessionId and keeps conversation state in process memory. Before multi-tenant launch:
- Authenticate dashboard/business sessions using verified Supabase tokens where appropriate.
- Bind every conversation to tenant_id, location_id, authenticated user/customer and channel.
- Generate opaque server-side conversation IDs; do not authorize by supplied sessionId or phone number alone.
- Scope conversation retrieval and logs by tenant membership.
- Map inbound WATI webhook identity to configured tenant/location; verify webhook authenticity before processing.
- Persist conversation metadata/transcript only under tenant scope and apply retention/consent rules.
- Keep Anthropic and WATI credentials server-side.

No live chat code or WATI configuration is changed by this plan.
