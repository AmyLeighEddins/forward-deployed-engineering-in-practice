# Write and Rehearse the Demo

## Goal
A reproducible storyboard or real rehearsal record that never presents mocked or recorded output as live proof. The work is pushed to your public forward-deployed-engineering-in-practice GitHub repository, with docs/06-demos-trade-offs-and-expectations/write-and-rehearse-the-demo.md covering the goal, steps, commands, results and observations.

## Steps taken
1. Wrote demo-script.md after reading through the module, eval plan, production readiness plan and ADR.
2. Rehearsed the demo aloud with a timer.
3. Wrote write-and-rehearse-the-demo.md (this file).
4. Committed changes

## Commands
~~~bash
# Stage files from UI
git commit -m "06-demos-trade-offs-and-expectations: write and rehearse the demo"
git push origin main
~~~

## Results
See [demo-script.md](../demo-script.md) for the demo script.

### Rehearsal type
Self review

### Rehearsal duration
7 min, will run longer with someone else asking questions

### Questions raised
1. What if one of the no-leak cases fail?
2. How do you make sure the denial message doesn't confirm the document exists?
3. Who can see the traces?

### What I changed
- Removed claims that a storyboard by itself can't prove like time/cost/speed.
- Removed claims that the interview and brief didn't explicitly say like time/cost/speed savings that we can't put a number on. 

## Observations
- I'm assuming that by this point we've asked them to clean up their data and they've tested normal searches with this update and it's still too slow for them. Otherwise the Segment 6 discussion won't be as thorough. 

### Segment most likely to go wrong
Segment 5 has the most critical decision and at the pilot level there hasn't been a lot of testing yet, so legal could be worried that they don't have enough data to think of everything at the moment. 

### Surprises
- How early we are making them make all these decisions. 

### Follow-ups
Make any changes they request to the pilot and work on an updated presentation. 
