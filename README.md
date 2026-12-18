# The quantum capacity of the symmetric platypus channel

Companion to John Tripodo's [Hexagon submission 2612.01542](https://hexagonmath.org/2612.01542v1). The paper proves that for the symmetric channel, the maximum coherent information of any positive number of joint uses is that number times log₂ φ, where φ is the golden ratio. The converse applies to arbitrary joint inputs; a product input attains it.

- [Manuscript LaTeX](paper/main.tex): the written proof of the full result.
- [Full Lean 4 formalization (pinned release)](https://github.com/jjtripodo-lgtm/symmetric-platypus-capacity/tree/5e178f30fb0230a940126a55aa6fecf6eb27f17a): `Solution.lean` proves the exact coherent-information maximum over all inputs at every finite block size and its regularized value for the fixed symmetric channel. The operational coding theorem is outside the formalization’s scope. Palomar registration is separate.
- [Earlier Lean milestone](lean/README.md): the supporting-lemma snapshot.

The development and manuscript were primarily AI-generated under John Tripodo's direction. A separate AI read the written proof; no human proof check or peer review is claimed.

## Licensing

The [earlier Lean snapshot](lean/) and the [full Lean release](https://github.com/jjtripodo-lgtm/symmetric-platypus-capacity/tree/5e178f30fb0230a940126a55aa6fecf6eb27f17a) are both licensed under Apache-2.0. See the [snapshot license](lean/LICENSE) and the [full release license](https://github.com/jjtripodo-lgtm/symmetric-platypus-capacity/blob/5e178f30fb0230a940126a55aa6fecf6eb27f17a/LICENSE).

The manuscript is licensed separately under [CC BY 4.0](paper/LICENSE.md).
