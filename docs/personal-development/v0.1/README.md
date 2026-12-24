# Multidimensional personal development · Specification 0.1

**24 December 2026 · Design proposal for a separate software project · Documentation only**

## En dos minutos

La pregunta que el sistema tiene que contestar es **«Con el tiempo y la energía que tengo, ¿a qué vale la pena dedicar mi próximo bloque de atención y por qué?»**. La persona conserva la decisión. El agente se encarga del registro y puede sugerir descanso o no agregar nada.

- **Una persona, varios objetivos.** Un objetivo puede pedir una capacidad en determinadas condiciones o proteger una necesidad a lo largo del tiempo. Leer es una actividad. Puede aportar al trabajo y al disfrute y consume tiempo una sola vez.
- **El equilibrio se acuerda.** Cada dimensión admite varias necesidades con su propio ritmo. Una semana sin reportes dice poco. Una semana sin contacto significativo confirmada por la persona sí puede disparar una sugerencia.
- **Los hechos y las inferencias van separados.** Un ejercicio realizado puede ser práctica. Solo una evaluación fundada modifica el nivel estimado. Buscar trabajo consume foco. Conseguir ingresos es un resultado diferente.
- **Poca administración.** Una conversación breve para elegir y otra para contar cómo fue, si hace falta. Sin planillas, rachas obligatorias ni penalización por ausencias.

Para retomar en otro proyecto, usar el [prompt de inicio](START-HERE.es.md). Para revisar primero las decisiones que afectan al usuario, leer [producto](01-product.md), [equilibrio](04-balance.md) y [el ejemplo completo](08-acceptance.md).

## Engineering map

| Document | Question it resolves |
| --- | --- |
| [01 · Product](01-product.md) | What is the smallest useful service and who decides? |
| [02 · Domain](02-model.md) | Which facts exist, how are they related and what must stay true? |
| [03 · Capabilities](03-assessment.md) | What does a target require and which judgments are defensible? |
| [04 · Balance](04-balance.md) | What qualifies, when is a need due and how does missing information change the answer? |
| [05 · Focus](05-focus.md) | Which options fit and what would change if one were completed? |
| [06 · Agents and interfaces](06-agent.md) | How do conversational clients read, propose, agree, record and correct? |
| [07 · Delivery](07-delivery.md) | Where are the trust boundaries, implementation slices and release gates? |
| [08 · Acceptance](08-acceptance.md) | How can a different team verify the same behavior? |
| [Snapshot schema](snapshot.schema.json) · [sample](examples/snapshot.json) · [test vectors](examples/cases.json) | What is the transport-neutral representation and which outputs are expected? |

## Two short examples

**“I had an hour set aside, but only practiced for twenty minutes.”** Release the reservation, count twenty minutes once and ask about the result only if it changes what comes next. Do not increase proficiency automatically.

**“I applied for work, but have had no new earned income.”** The effort can count toward productive engagement. The income rule still needs its own evidence. Financial resilience, if tracked, is a separate question.

## Status and interpretation

The owner supplied the purpose, scarce-attention constraint, multiple concurrent interests, two target families, lightweight conversation and interview-first baseline. The five dimensions are editable starting labels. All rubrics, formulas, thresholds, data shapes and delivery slices below are **proposed v0.1 engineering choices**. No personal policy is active. Examples are synthetic.

MUST indicates a conformance requirement for this version. SHOULD permits a justified exception. MAY is optional. The schema governs snapshot shape, domain invariants govern valid combinations, and the numbered documents govern behavior. A conflict is a spec defect to resolve explicitly before implementing that path. Examples illustrate the rules. Changes to semantics require a revision, a migration note and updated cases. Record the Git revision and policy version used for any comparison.

This public directory contains design material only. Never commit personal snapshots, interview transcripts, résumés, eligibility decisions, financial records or private working notes here.
