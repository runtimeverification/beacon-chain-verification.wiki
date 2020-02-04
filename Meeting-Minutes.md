## Meeting 2020-02-04
- Went over the model specs of Casper in Coq https://github.com/runtimeverification/beacon-chain-verification/tree/master/casper/coq
- Made good progress on the dynamic model.  The current progress can be found here: https://github.com/runtimeverification/beacon-chain-verification/tree/master/dynamic  We will improve it a bit more, and should be able to submit the first milestone deliverables (i.e., the initial static and dynamic models) by end of this week.

## Meeting 2020-01-28
- For the static model, we have been working on developing the model and proofs in both K and Coq over the last period. While the focus was initially on developing them in K, we realized that properly developing the infrastructure needed to simulate these proofs in K is likely going to require more time than originally anticipated, resulting in extended delays. So we decided to switch our focus to Coq for the static model only, where we have been merging the two Casper models we developed previously and updating the safety and liveness proofs (work-in-progress Coq specifications are available in the repo). This of course does not change the objectives or the tasks laid out for the static model in any significant way, nor does it alter the project’s timeline. In particular, we still intend to have the first deliverable (initial versions of the static model in Coq and the dynamic model in K) ready by the end of the week (or early next week at the latest). We would be glad to discuss this further live If needed this week, or here in the channel. The plan for next week’s meeting is to go over the Coq and K specs of the models.

## Meeting 2020-02-21
- A quick progress update

## Meeting 2020-01-14
- Discussed briefly some additional, more recent resources on Eth2 Phase 0 that can be useful for the project
- Martin might pick up updating the specs to the now-frozen 0.10 specs. Support will be provided as needed.

## Meeting 2020-01-07
- Although January 24th is still our target for completing the first milestone of the project, we may potentially need one more week to have it ready. The main challenge has been building the ITP structure in K properly.
- Discussion on dynamic validators + reviewing some assumptions in the original casper model

## Meeting 2020-12-31 (skipped)

## Meeting 2020-12-24 (skipped)

## Meeting 2029-12-17

Paper discussion

## Meeting 2029-12-10

Paper discussion

## Meeting 2029-12-03

Paper discussion

## Meeting 2019-11-26 (skipped)

## Minutes 2019-11-19

- The beacon chain academic report that includes updated safety and liveness arguments is almost ready to go to arxiv.org. These arguments have been updated and should reflect the most recent changes in the protocol.
- The paper should be used as the starting point when preparing for this engagement. We may initiate discussion on the paper to clarify things and suggest improvements.
- No meeting next week and will resume the week after. 

## Minutes 2019-11-12

- The Phase-II proposal has been approved. Based on internal resource planning, work on the project will officially begin December 2, 2019.
- 0.9.0 update merged with updated coverage report generated. 0.9.1 update will be done by Martin. 

## Minutes 2019-11-05

- Feedback from EF on the proposal in a couple of days (by the end of this week). Mainly evaluating budget allocation at this stage.
0.9 update of K specs is complete. Pending final review, will be merged soon.
- Updated standard and control-sensitive coverage analysis reports will be generated 
- There were discussions of verifying validator specs and/or fork choice rule, optimizing specs for performance, and adding random testing, but priority now is given to verifying safety and liveness of the beacon chain protocol/implementation.

## Minutes 2019-10-29 (Meeting skipped)
- Danny suggested that the update to 0.9 to be done in-house (mainly Martin)
- Proposal still under review

## Minutes 2019-10-22
- Briefed Carl and Martin (Danny was not present) on what we have been doing regarding preparing for the next phase of the project (in particular preparing for using the Haskell backend for verification)
- Hinted to the point that using the current concrete model for verification is not the best way to go, and the approach we described in the proposal is the best approach.
- Martin asked about how we are going to handle changes in the BC implementation since it seems there are some somewhat major changes planned. The changes will be provided to us so that we may plan ahead and assess the amount of time and effort needed to update the K specs, and this can then be accounted for in the engagement.
- The interest is now on formal verification of beacon chain properties, rather than on expanding the specs to include other parts of Eth2 such as sharding specs.
