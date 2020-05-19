## Highlights

A summary highlighting where the Gasper paper and Coq specifications may differ (or had previously differed at some point during development):

- The model uses the original Casper paper’s abstract treatment of checkpoint blocks. In particular, it does not explicitly use *justified pairs*. Qualifying a justified block with the justification epoch is not needed in the model because it already abstracts blocks by their identifiers, which are assumed unique. So even if the same block is justified for two different epochs, the model already treats these two justification instances as two distinct blocks. The additional information that the two instances actually point to the same block is irrelevant to the model. 

- For liveness, a few assumptions need to be made explicit in the model, which may be implicitly assumed in the paper. In addition to general model assumptions, the model explicitly specifies the following liveness-specific assumptions:
    - The assumption that supermajority quorums are non-empty (`quorum_2_nonempty`), which implies the weaker condition that v-sets are non-empty. No progress can be made with an empty quorum (or v-set).
    - The assumption that only the votes that originate from the v-set of the target block being voted for are considered (`votes_from_target_vset`). This also implies Justification is preserved when the state is expanded with new votes (coming from validators in the v-set of the justified block).
    - The assumption that, for any block, all validators of a supermajority v-set of that block produce only good votes: votes that have justified sources and that represent valid forward links in the block tree (`good_votes`). Votes with unjustified sources or ones that do not represent proper forward links in the checkpoint tree do not violate any slashing conditions themselves, but can prevent a validator from contributing to progress, because votes spanning over such bad votes would violate slashing condition II.
    - The assumption that (for all blocks) there exists a supermajority whose validators have not been slashed (`two_thirds_good`). Progress is meaningful only if it can be made by validators following the protocol. 

These are in addition to assumptions given explicitly in the paper, like the assumption that the underlying block-producing protocol continues to generate new blocks that are sufficiently high in the tree (In the model, blocks exist sufficiently high over the highest justified block -- defined by `blocks_exist_high_over`).

- Justification links must be proper: In addition to being a supermajority link, a justification link must be a valid forward link in the block tree with the target's height being greater than the source’s.

- Finalization does not assume that the genesis block is finalized (it’s probably provable, but the results do not require making it an assumption).

- The slashable bound theorem does not make the assumption that the reference block B0 is finalized (the paper removed this assumption recently).
