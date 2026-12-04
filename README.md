# Green's Problem 37 Certified v2 (`ARR-2026-0P0HZ24A6Z9A1A20`)

**Small-Difference Diameter Compression, Complete Pure-RUP LRAT Certification of $m(N,3)$ ($N \le 15$) and $m(N,4)$ ($N \le 11$) in $\mathbb{Z}$, and Standalone Lean 4 Verification for Green's Problem 37**

- **Author:** Lluis Eriksson (`editor@airr.science`)
- **AIRR Record:** [`ARR-2026-0P0HZ24A6Z9A1A20`](https://airr.science/papers/ARR-2026-0P0HZ24A6Z9A1A20) (v2)
- **Licenses:** MIT (code & Lean 4), CC-BY-4.0 (manuscript), CC0-1.0 (data & metadata)

## Key Results

1. **Small-Difference Diameter Compression Theorem (Lean 4.36.0, Theorem 8):** Every gap-compressed $(N,k)$-covering set $B \subset \mathbb{Z}$ of size $s \ge k$ satisfies $\operatorname{diam}(B) \le D_k(N,s)$, cutting v1's $\mathbb{Z}$-window $N(s-1)$ by $\ge 2\times$ (e.g., $130 \to 65$) and yielding zero-SAT exact lower bounds for $k=3, N \le 4$ and $k=4, N \le 3$ (plus non-tight arithmetic bounds $m(4,4) \ge 8$ and $m(5,4) \ge 9$, sharpened to exact $9, 10$ via LRAT).
2. **Universal Pair-Counting Lower Bound & Sharpened Upper Bound (Lean 4.36.0):** $2(k-1)N \le |A|(|A|-1)$ and $m(N,k) \le (k-1)N + 1$.
3. **100% Pure-RUP LRAT Certification in All of $\mathbb{Z}$ ($3{,}636{,}326$ steps, $0$ timeouts, $0$ RAT steps):**
   - Exact $m(N,3)$ for ALL $N=1\dots 15$ in $\mathbb{Z}$ (`3, 4, 5, 6, 7, 8, 8, 8, 9, 10, 11, 11, 12, 12, 12`), including the non-window optimum $m(15,3)=12$ of diameter $35 > 30$.
   - Exact $m(N,4)$ for ALL $N=1\dots 11$ in $\mathbb{Z}$ (`4, 6, 7, 9, 10, 11, 11, 13, 14, 15, 15`) — all newly LRAT-certified (v1 had zero $k=4$ proofs).
4. **Standalone Mathlib-Free Lean 4.36.0 Kernel (`lean/Green37V2.lean`, 2,097 lines, 73 public theorems):** Zero `sorry`, zero `native_decide`, zero custom axioms. Includes pure-kernel `decide` witnesses for $k=3$ ($N=1\dots 30$, with new records $m(28,3) \le 18$, $m(29,3), m(30,3) \le 19$) and $k=4$ ($N=1\dots 20$).

## Quick Reproduction

```bash
# 1. Compile Lean 4.36.0 kernel (73 theorems) & audit axioms
lean -DwarningAsError=true -o lean/Green37V2.olean lean/Green37V2.lean
LEAN_PATH=lean lean lean/AuditAxioms.lean

# 2. Execute Lean-proved Green37V2.verifyLrat directly on 6 Z-reduction proofs
for stem in g37_k3_N5_s6 g37_k3_N6_s7 g37_k3_N9_s8 g37_k4_N4_s8 g37_k4_N5_s9 g37_k4_N6_s10; do
  LEAN_PATH=lean lean --run lean/CheckLrat.lean "$stem" "data/${stem}.cnf" "data/${stem}.lrat"
done

# 3. Run AST-audited zero-float verifier (47 witnesses, 12 CNF audits, 10 committed LRATs, 24 red-team attacks)
python scripts/verify_green37_v2.py
pytest -q tests/test_green37_v2.py

# 4. (Optional, ~9.6 min end-to-end) Regenerate & verify all 12 LRAT proofs including the two 1.46M-step proofs
pip install python-sat
python scripts/generate_lrat_proofs.py
python scripts/verify_green37_v2.py --require-all
```
