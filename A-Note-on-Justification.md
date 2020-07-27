## Which Active Validator Set is Used When Processing Justification for a Previous Epoch?

Suppose the current epoch is `n` (with epoch boundary block `B_n` and vset `V_n`). The previous epoch is `n-1` (and its boundary block is `B_(n-1)` and its vset is `V_(n-1)`). Suppose we are processing justification for `n-1`, i.e. the function `processJustification` in the K model or the function `process_justification_and_finalization` in the python Beacon Chain specs. Let `V` be the set of validators that have published votes with target block `B_(n-1)`. (Note that `V` is a subset of `V_(n-1)` unless a voting validator's stake increases in the current epoch, which is possible, but it does not affect the analysis below since incresing the stake of voting validators results in a weaker condition to be guranteed). The diagram below illustrates the setup.

![](https://github.com/runtimeverification/beacon-chain-verification/blob/master/resources/Notes-on-justification-diagram.png)

The pending attestations for the current epoch `n` are used (this I suppose is so to accommodate attestations arriving late), but only attestations whose FFG vote target is `B_(n-1)` are considered. (It looks to me that both the K model and the python specs agree on this)

Also, when computing the attesting balance, only validators belonging to the active vset of epoch `n-1` who have voted tor `B_(n-1)` (and not slashed) are considered. (Again, I think both agree on this).

The discrepency is when deciding whether we have a supermajority link: the K model (as per Gasper and its Coq formalization) uses the condition: `weight(V) >= 2/3 weight(V_(n-1))`, while the python spec uses: `weight(V) >= 2/3 weight(V_n)`. As the active validator set is dynamic, the ratios `weight(V) / weight(V_(n-1))` and `weight(V) /weight(V_n)` may be different. Joining validators reduce the relative weight of `V` w.r.t. the new set `V_n` , exiting validators who have voted for this link reduce the relative weight of what remains of `V` w.r.t `V_n`, and exiting validators who have not voted for this link increase the relative weight of `V` w.r.t `V_n`.

Therefore, to use `V_n` instead of `V_(n-1)` when deciding majority of `V`, we need to guarantee that the property `weight(V) >= 2/3 weight(V_(n-1))` still holds. In other words, what bounds on activations and exits from `V_(n-1)` to `V_n` would guarantee the property above when using `V_n`? We can get these bounds through some simple arithmetic manipulations of the target condition. In the diagram above,

- **`VE`**: The weight of validators voted and later exited  
- **`VS`**: The weight of validators voted and stayed
- **`NE`**: The weight of validators NOT voted and later exited
- **`NS`**: The weight of validators NOT voted and stayed
- **`A`**:  The weight of new activations

Let `E` be the exited stake (`NE + VE`). For brevity, we use `V` for `weight(V)` (instead of the set `V` itself) below.

So the goal is to guarantee `V >= 2/3 V_(n-1)`, which is equivalent to the following (assuming `V_n` and `V_(n-1)` are positive):

```
V / V_(n-1) >= (2/3) * ((VE + VS + NE + NS) / V_(n-1))
<=>
V / V_(n-1) >= (2/3) * (E / V_(n-1) + V_n / V_(n-1) - A / V_(n-1))
<=>
V / V_n >= (2/3) * (V_(n-1) / V_n) * (E / V_(n-1) + V_n / V_(n-1) - A / V_(n-1))
<=>
V / V_n >= (2/3) + (2/3) * (E / V_(n)) - (2/3) * (A / V_n)

```
which gives the bound on the ratio `V / V_n` in terms of `E` and `A`, which can be checked in the implementation.
