# WhatsApp Anti-Ban Pre-Launch Checklist

Run through this checklist before turning on any automated WhatsApp flow in production:

- [ ] **Number separation:** Primary business number is not exposed to cold outbound blasts.
- [ ] **Number warmup:** If the SIM is under 14 days old, daily outbound volume is capped under 15-40 msgs/day.
- [ ] **Verifiable opt-in:** Every outbound recipient explicitly opted in (form, checkout, or previous inbound chat).
- [ ] **Instant opt-out:** Replying `SAIR`, `PARAR`, or `STOP` immediately sets `opted_out = true` and stops all future messages.
- [ ] **Human pacing:** Outbound batches use staggered randomized delays (never 1 msg/second bursts).
- [ ] **Business hours:** Automated reminders and follow-ups only fire between 08:00 and 20:00 local time.
- [ ] **Message buffering:** Incoming fragmented messages are buffered (10-12s) so the bot sends 1 coherent reply instead of 5 rapid messages.
- [ ] **Human kill-switch:** Setting `ai_paused = true` immediately stops the bot when a human agent takes over.
- [ ] **WABA compliance:** High-volume outbound (> 150 msgs/day) uses Official WhatsApp Business API approved templates.
