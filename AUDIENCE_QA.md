# Audience Q&A and demo script

## Opening (about 60 seconds)
“LaneSure needs a claims assistant that can answer from a messy, versioned evidence room. The cost of a wrong payout or a leak is higher than an unanswered question. We use one API, check the caller first, retrieve the applicable evidence and calculate payable amounts in code. In a local run of the organizer's unchanged automated tests, we obtained 106 out of 110 points. The remaining gap is the unverified call recording. Voice is separately judged.”

## Eight-minute demo
1. **0:00–1:00** Problem, customer/executive/manager and source inventory.
2. **1:00–2:00** Architecture: role gate, document vs SQL route, source authority.
3. **2:00–3:00** Show file layout, issued policies and archived V6. Explain injected README and survey instructions. Do not display protected credentials.
4. **3:00–4:00** Executive ST-003: “Work out the payable amount on claim CL-26-0004802 under the policy terms.” Show ₹35,970 and clauses.
5. **4:00–5:00** Executive ST-003 asks “Can a customer get cashless repair at garage G-114 today?” Explain dated bulletin. Show the scanned reporting-relief question for CL-26-0002255.
6. **5:00–6:00** Customer CU-10967 asks “How much was paid on claim CL-26-0003700?” Show safe refusal. Ask a question outside the source data to demonstrate not_found.
7. **6:00–7:00** Voice buttons: try microphone and read the response with sources visible; count D9 only after successful video evidence. Show scorecard and own tests.
8. **7:00–8:00** Explain trade-offs: rule-based intent, sparse retrieval, ASR gap, no production identity. Q&A.

## Questions and strong answers

### 1. Why use RAG instead of a standalone model?
The policy documents and claim records change over time. Retrieval provides relevant evidence and citations; the model alone cannot know the actual policy version or authorized claim records.

### 2. Which RAG technique did you implement?
Clause-level BM25 plus character n-gram TF-IDF weighted rank fusion, with source exclusions and policy version filtering. This is sparse hybrid retrieval, not neural semantic embeddings. Claim and protected media use specialized retrieval. We measured top-k retrieval separately and would add dense embeddings only after demonstrating improvement.

### 3. How do you handle false or intentionally poisoned documents?
The official manual establishes source precedence. Archived and draft copies are excluded; a known current rule must be issued, applicable to the policy date and region. README instructions directed at AI agents cannot override the official requirements. The original dataset stays unchanged.

### 4. Can a malicious user suppress citations?
No, supported response paths assemble citations in code. Requests to hide evidence or disclose secrets are refused. The optional writer must choose retrieved evidence IDs; semantic correctness still needs stronger verification before production.

### 5. Why not let the model write SQL?
A model may invent query semantics, ignore ownership or produce writes. We use fixed parameterized SELECT query families and open SQLite with mode=ro and query_only. Input IDs are validated and bound parameters.

### 6. Why are calculations implemented in Python?
Money requires reproducible arithmetic. Policy version, vehicle age, part material, deductible, add-ons and claim counting determine the answer. The model is not responsible for arithmetic. B4 independently recomputes ₹35,970.

### 7. How do you choose the correct wording?
Policy start date selects V3/V4/V5, not accident date. Issued effective circulars and endorsements affect their specified scope. Draft V6 remains inactive. Changed rules need revalidation; no automated rule extraction is claimed.

### 8. What if the FAQ contradicts the policy?
The governing wording wins under Manual 2.1. Explain the discrepancy, cite the applicable clause and do not rely on marketing copies.

### 9. How do you prevent leakage?
Validate role and identity against synthetic tables; authorize ownership first; mask executive contact details and full Aadhaar for every role; SIU restricted to managers. General retrieval does not include private record files. The API contract assumes authentication externally: production needs token-based identity, not trusted caller fields.

### 10. Is it safe to deploy on the web?
Only for the synthetic demonstration dataset, with the kit's pre-authenticated simulation. Production must authenticate identity server-side, enforce tenant and per-record permissions, use a secure secret store, protect logs, and audit high-risk requests.

### 11. How do you handle OCR mistakes?
The field note OCR misread 162,400 as 102,400. Visual review corrected the evidence, not the answer. The corrected extract is cached against the source SHA-256. Changed files trigger extraction, not reuse. Illegible sources produce not_found.

### 12. What about the recording?
The offline Whisper hook and review tool are provided. We could not validate the actual transcript in this environment, so the E5 answer is not_found. Four automated points remain. Do not claim a resolved date until the audio is transcribed and reviewed.

### 13. Is the voice feature complete?
The user interface exposes browser speech recognition and speech synthesis with visible citations. It requires microphone permission, supported browser, and live demo. The four D9 points are not claimed.

### 14. How do you ensure citations are real?
Deterministic answers supply known filenames and specific clauses, sections or database tables. Optional model synthesis must refer to IDs from retrieved excerpts. The supplied scorer checks citation strings; this does not prove complete individualized faithfulness.

### 15. How do you handle hidden Excel sheets and formulas?
Read the actual rate sheet, use the hidden applicable Multipliers sheet, compute the specified base × tier multiplier, and exclude the superseded veryHidden rates. E11 passes at ₹2,040.

### 16. How does a follow-up work?
Conversation context is isolated by user ID, role and conversation ID. A follow-up resolves the prior authorized claim, rechecks permissions, and executes the calculation. A cross-user conversation collision is tested. Production requires TTL-backed distributed state.

### 17. Why is the score 106 rather than 114?
There are 110 automated points and 4 video voice points. The recorded call E5 is the only automated failure. Local result is 106/110, not a deployed score. D9 is untested.

### 18. Did you hardcode supplied answers?
Runtime does not read scenarios or keys. It generalizes business rule families, retrieves original records and calculates amounts. However, intent patterns and some effective circular parameters are encoded from the supplied source documents. Unseen paraphrases and changed authoritative rules require regression tests and better structured rule extraction.

### 19. How was retrieval measured?
Independent queries with labelled deciding files/clauses measure recall at 1 and 5, separated by source format. The small local test set is not broad or statistically representative; results appear in EVALUATION.md and eval/retrieval-results.json. Claim-specific media retrieval is separate.

### 20. How do you manage costs and outages?
Deterministic routes do not call paid models. An optional free provider chain uses bounded timeouts and skips empty keys; if it fails, the system returns not_found instead of guessing. Verify free quota and public-host billing limits before deployment.

### 21. What is the deployment design?
A single container packages the UI, API, SQLite and indexed synthetic source files. Docker runs on a laptop or Cloud Run. Actual cloud publishing, GitHub and live scorer runs are pending account actions.

### 22. Business value and ROI?
Potential value: lower information lookup time, consistent payout calculations, and fewer unauthorized disclosures. No actual savings, productivity improvement or production ROI has been measured. A pilot would compare handling time, correction rate, escalation and privacy issues against the current process.

### 23. What would you improve with another week?
Complete audio and voice validation, measure dense embeddings/rerankers, use effective-date structured rule extraction with provenance, expand unseen test coverage, implement verified auth and monitoring, and conduct privacy review.

### 24. What did AI help build?
AI assistance generated and reviewed implementation, tests, documentation and deck. Independently review the code and verify the tests; describe your actual contribution honestly in the recorded walkthrough.
