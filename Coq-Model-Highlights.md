## Highlights

A summary highlighting where the Gasper paper and Coq specifications may differ (or had previously differed at some point during development):

- The model uses the original Casper paper’s abstract treatment of checkpoint blocks. In particular, it does not explicitly use *justified pairs*. Qualifying a justified block with the justification epoch is not needed in the model because it already abstracts blocks by their identifiers, which are assumed unique. So even if the same block is justified for two different epochs, the model already treats these two justification instances as two distinct blocks. The additional information that the two instances actually point to the same block is irrelevant to the model. 

- For liveness, a few assumptions need to be made explicit in the model, which may be implicitly assumed in the paper. In addition to the assumptions given in the liveness theorem (e.g. the assumption that the slashing conditions are not met), the model explicitly specifies:
    - The assumption that supermajority quorums are non-empty `quorum_2_nonempty`
    - The assumption that votes originate only from the vset of the target block being voted for. This also implies Justification is preserved when the state is expanded with new votes (coming from validators in the v-set of the justified block)
    - The assumption that, for any block, all validators of a supermajority v-set of that block produce only good votes: votes that have justified sources and that represent valid forward links in the block tree. Votes with unjustified sources or ones that do not represent proper forward links in the checkpoint tree do not violate any slashing conditions themselves, but can prevent a validator from contributing to progress, because votes spanning over such bad votes would violate slashing condition II.
    - The assumption that (for all blocks) there exists a supermajority whose validators have not been slashed
    - Blocks exist sufficiently high over the highest justified block

- Justification links must be proper: In addition to being a supermajority link, a justification link must be a valid forward link in the block tree with the target's height being greater than the source’s.

- Finalization does not assume that the genesis block is finalized (it’s probably provable, but the results do not require making it an assumption).

- The slashable bound theorem does not make the assumption that B0 is finalized (the paper removed this assumption recently).
