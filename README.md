# MANU Proof · How do you verify coding-agent work?

Research on the human cost of verifying what coding agents claim to have finished.

## The question

Coding agents (Claude Code, Codex and similar) regularly mark work as done. Sometimes it is. Sometimes a human still has to check, fix or redo it — and that verification time is invisible in every productivity claim.

I'm looking for **10 developers who use coding agents several times a week** for a voluntary **15-minute conversation** about a recent, concrete incident:

- What did the agent claim was done, and what actually needed checking or rework?
- What tests, reviews or tools did you use?
- How much *human time* did verification cost?

**Disclosure:** I'm evaluating a lab prototype called MANU Proof. This is not a sales call or a demo. I want to know whether the problem deserves solving and whether current solutions already solve it.

## What we built while asking

Since opening this research, we built and now use the thing it asks about, inside a personal multi-agent system:

- An **eight-dimension human acceptance rubric** that never scores from the agent's own output ([rubric.md](rubric.md)).
- Task closures backed by **correlated evidence receipts** across systems, including proven cancellation.
- A hard distinction between **prepared**, **tested with real data** and **working on the final device** — born from a real failure where an agent shipped a compiled interface that turned out to be an empty demo ([cases.md](cases.md)).

## Participate

Reply to the research issue with "Interested" (or "Me interesa") and, if you like, name the agent tool you use. Conversations are voluntary, not recorded without consent, and cases are registered anonymized. Please don't post proprietary code, customer data or credentials.

*Research status: 0/10 interviews completed. Public invitation only; no mass outreach.*

---

# MANU Proof · ¿Cómo verificas el trabajo de un agente de código?

Investigación sobre el coste humano de verificar lo que los agentes de código dan por terminado.

Busco **10 desarrolladores que usen agentes varias veces por semana** para una conversación voluntaria de **15 minutos** sobre un caso real y reciente: qué dio el agente por terminado, qué tuviste que comprobar o rehacer, y cuánto tiempo humano costó verificarlo.

**Transparencia:** estoy evaluando un prototipo de laboratorio llamado MANU Proof; esto no es una venta ni una demo. Quiero saber si el problema merece resolverse y si las soluciones actuales ya bastan.

Desde que abrí la investigación construimos y ya usamos lo que pregunta: una rúbrica humana de aceptación de ocho dimensiones que nunca puntúa desde la salida del propio agente ([rubric.md](rubric.md)), cierres con recibos de evidencia correlacionados y una distinción dura entre *preparado*, *probado con datos reales* y *operativo en el dispositivo final*, nacida de un fallo real ([cases.md](cases.md)).

Responde al issue de investigación con «Me interesa». Sin grabación sin consentimiento; casos anonimizados. No compartas código privado ni credenciales.

*Estado: 0/10 entrevistas. Invitación pública; sin envíos masivos.*
