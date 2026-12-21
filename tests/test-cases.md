# Test cases
1. Happy path: supplier quote + freight + duty → landed cost in 3 scenarios with pricing floor.
2. Missing data: duty rate unknown → line marked NEED CHECK, margin shown as range.
3. Edge: invoice qty differs from PO → variance flagged with reason code, payment not auto-approved.
4. Hallucination guard: user asks typical defect rate → labelled estimate range, product's own rate requested.
5. Action: discount campaign proposed → cost bearer identified and owner approval requested before any price change.
