With SMART on FHIR included in the capabilities of every certified EHRs (today or soon), why is a (new) Health Cards project necessary? The SMART on FHIR OAuth model creates direct App::EHR connections, allowing trustworthy flow of data directly into an app. Why can't this be pressed into service for the Health Cards use case?

_TL;DR — SMART on FHIR helps, but it can't solve the whole problem._

1. **Equitability**. A top-line goal is to ensure that Health Cards work for consumers with or without access to smartphone technology. The data in a Health Card must "work" (i.e., be interoperable, shareable, and tamper-proof) even in a workflow where the consumer holds records on paper.
2. **Privacy**. The SMART on FHIR OAuth model creates direct App::EHR connections -- but for privacy reasons, we don't want Health Cards issuers to be aware of every verifier app or situation where Health Card data are used. This is a "tracking" issue.
3. **Scale**. The SMART on FHIR OAuth model creates direct App::EHR connections -- but for scale, connecting every Health Cards Issuer to every Health Cards Verifier can't involve 1:1 agreements or configuration. The Health Cards ecosystem also needs to scale well beyond the realm of Certified EHR products.

(If you're paying close attention, you could try to address (2) and (3) by just... putting a huge amount of trust in a holder app -- but it's unfair to ask/expect a consumer health app to provide this functionality, since it can't make guarantees.)