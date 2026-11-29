## Inspiration
Phishing campaigns get around blocklists within minutes by using algorithmically generated domains (DGA), look-alike domains such as `paypa1-secure.xyz`, and social-engineering text. Relying only on an LLM adds latency, availability risk, and privacy exposure when messages contain personal data, while purely rule-based systems miss new domains. We built **PhishGuard AI** to combine three layers that cover each other's weaknesses: transparent mathematical rules, a trained machine-learning domain classifier, and a privacy-preserving Gemini AI gateway with AES-256-GCM vaulting and Shamir 2-of-3 secret sharing.

## Live Demo & Repository
* **Deployment:** https://phish-guard-app-beta.vercel.app
* **Repository:** https://github.com/Ahmed-za55/phish-guard-ai

## What it does
PhishGuard AI analyzes **links & domains**, **text messages**, and **raw `.eml` emails** (plus **private analysis** with PII/URL tokenization) without executing attachments or visiting links, and returns a 0-100 risk score in which every point is itemized.

* **Trained domain classifier:** A logistic-regression model on character n-grams and structural domain features, evaluated on domains it never saw during training (results below). Exposed as `POST /api/v1/detect` with a dedicated web UI.
* **Fail-closed Gemini privacy gateway:** Redacts full URLs (including credentials, ports, paths, query strings, and fragments), emails, phone numbers, Luhn-validated payment cards, secrets/OTPs, and custom protected terms into random opaque tokens before any external LLM call.
* **Ephemeral AES-256-GCM vault & Shamir 2-of-3 custody:** Token mappings are sealed in an ephemeral request-bound AES-256-GCM vault whose 256-bit key is split into 3 Shamir shares over $\mathbb{F}_{2^{521}-1}$ with automatic destruction after 5 failed unlock attempts.
* **Information-theoretic URL telemetry:** Shannon entropy of URLs and hostnames to flag obfuscated or DGA-style hosts.
* **Homoglyph-aware brand protection:** Levenshtein distance after homoglyph normalization to catch look-alike domains.
* **Forensic `.eml` inspection:** `From` vs `Reply-To` mismatches, display-name spoofing, double extensions (`.pdf.exe`), and macro-enabled attachments.
* **Transparent risk engine & graceful degradation:** Combines AI confidence with deterministic signals using set-based de-duplication so one threat is never counted twice. If Gemini is rate-limited or offline, the gateway still returns the local trained domain classifier verdict and supports local vault restoration.

## Measured results of the trained model
All numbers come from `backend/scripts/train.py` and are reproducible from public data.
* **Data:** 20,000 registered domains (10,000 phishing from the Phishing.Database feed, 10,000 legitimate from OpenDNS top and random domain lists).
* **Evaluation:** Train / validation / test split grouped by domain; the 4,000 test domains never appear in training. Thresholds were chosen on validation data only.

| Verdict used by the API | Precision | Recall | False-positive rate |
| :--- | :---: | :---: | :---: |
| **PHISHING** (tuned for FP <= 5%) | **91.8%** | **56.5%** | **4.9%** |
| **SUSPICIOUS or worse** (best F1) | **74.8%** | **78.4%** | **25.4%** |

For comparison, a hand-written rule baseline on the same test set catches only 20.3% of phishing domains (F1 33.1% vs 76.6% for the trained model).

**Limitations, stated plainly:**
1. The domain model judges the registered domain name only (not page content, path, or domain age), and returns `NOT_SCORED` for shared-hosting platforms such as `github.io` or `netlify.app`.
2. In Private Analysis, redaction is pattern-based tokenization with encrypted key custody, not homomorphic encrypted inference: Gemini never sees detected entities or raw URLs, but still reads remaining non-matching English words in the sanitized prompt.

## Mathematical foundations

### 1. Shannon information entropy
For a URL or hostname string $X$ over alphabet $\Sigma$:

$$H(X) = -\sum_{x \in \Sigma} P(x) \log_2 P(x)$$

When $H(\text{URL}) \ge 4.35$ or $H(\text{Hostname}) \ge 3.85$, the engine flags lexical obfuscation.

### 2. Homoglyph-normalized Levenshtein similarity
For a domain token $t$, a protected brand $b$, and a homoglyph normalization map $\phi$:

$$S_L(t, b) = 1 - \frac{d_L(\phi(t), \phi(b))}{\max(|\phi(t)|, |\phi(b)|)}$$

A domain is flagged as a look-alike when $0 < d_L \le 2$ and $S_L(t, b) \ge 0.72$.

### 3. Set-deduplicated, itemized scoring
With disjoint sets of AI-classified threats $\mathcal{T}$ and deterministic flags $\mathcal{D}$:

$$R_{\text{raw}} = 12 C_{\text{AI}} + 22 \mathbb{I}_{\text{phish}} + \sum_{k \in \mathcal{T}} w_k + \sum_{m \in \mathcal{D} \setminus \mathcal{T}} d_m + \min(0.25 U_{\max}, 20) + \Delta_{\text{math}}$$

$$R_{\text{final}} = \min(100, \max(0, \text{round}(R_{\text{raw}})))$$

The weights are set by hand and explained in the output; they are not fitted probabilities. The trained domain model feeds the URL term $U_{\max}$: a `PHISHING` verdict raises the URL score to at least the model score, a `SUSPICIOUS` verdict adds 10 points, and the model never lowers a score.

### 4. Privacy-preserving vault & Shamir $(2, 3)$ key custody over $\mathbb{F}_{2^{521}-1}$
Sensitive entities (names, emails, phones, cards, credentials, URLs) are replaced with random opaque tokens before any external LLM call. The token mapping is sealed with AES-256-GCM using a 256-bit ephemeral key $K$ and request-bound AAD (`pg-vault|v1|{request_id}|{kid}`). The key $K$ is split into 3 shares over the Mersenne prime field $p = 2^{521} - 1$ via a random degree-1 polynomial:

$$f(x) = (K + a_1 x) \bmod p, \quad a_1 \xleftarrow{\$} \{1, \dots, p-1\}$$

Any 2 shares reconstruct $K$ at $x = 0$ via Lagrange interpolation, while a single share leaves every 256-bit key equally probable:

$$K = \left( y_i \frac{-x_j}{x_i - x_j} + y_j \frac{-x_i}{x_j - x_i} \right) \bmod p$$

## How we built it
* **Backend:** Python, FastAPI, Pydantic, a deterministic `.eml` MIME parser, and scikit-learn for the domain model.
* **AI & Privacy layer:** Google Gemini (`google-genai`) behind a fail-closed PII/URL redaction gateway, AES-256-GCM vaulting, and Shamir 2-of-3 secret sharing, with local fallback.
* **Frontend:** Next.js, TypeScript, Tailwind CSS.
* **Quality:** 125 automated `pytest` tests (75 for the privacy gateway & cryptography, 50 for the trained detector & API integration), 10 live cryptographic self-tests, and a GitHub Actions CI pipeline.

## Challenges we ran into
* **A data shortcut that fooled our own evaluation:** Our first model scored 93% F1, but it flagged `en.wikipedia.org` as phishing. The cause: legitimate training domains almost never had subdomains (0.1%) while phishing hosts often did (68%), so the model had learned "has a subdomain means phishing". We fixed it by scoring the registered domain only, removing shared-hosting platforms from the training data, and adding everyday legitimate domains. Honest accuracy dropped to the numbers above, and we report those.
* **Score inflation:** When both the LLM and the parser flagged the same threat, naive addition inflated low-risk alerts. Canonical threat mapping and the set difference $\mathcal{D} \setminus \mathcal{T}$ fixed it.
* **Full URL leakage in privacy mode:** Early regexes redacted only the host, leaving paths and query tokens exposed. We upgraded the URL scanner to consume full URLs (credentials, ports, paths, queries, and fragments) and verified it across automated leak tests.

## Accomplishments that we're proud of
* Static inspection only: URLs are never fetched and attachments are never executed.
* Every point of the risk score is itemized by signal, source, and weight.
* Cryptographic key custody and fail-closed redaction backed by 125 automated tests and 10 live self-tests.
* An evaluation we can defend: domain-grouped splits, a baseline to beat, and limitations published next to the numbers.

## What we learned
Evaluating security ML models requires checking for dataset artifacts (such as subdomain imbalance) rather than trusting headline F1 scores, and combining local deterministic/ML classifiers with strict PII tokenization makes LLM-assisted security tools both safer and resilient to API outages.

## What's next for PhishGuard AI
* Add page, path, and domain-age features, and evaluate on a time-based split (train on older feeds, test on newer ones).
* Expand legitimate training data to reduce false positives on regional and institutional domains.
* Browser extension and MCP server for real-time inbox protection.
