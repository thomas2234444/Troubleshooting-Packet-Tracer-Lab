# Troubleshooting Packet Tracer Lab

A Cisco Packet Tracer troubleshooting exercise containing five deliberately
hidden faults. The lab practices diagnosing a network that appears mostly
healthy, proving the cause of each fault, and recording the change and
verification evidence for every repair.

## Lab files

| File | Purpose |
| --- | --- |
| `Trobleshooting-Lab.pkt` | Packet Tracer topology used for the troubleshooting exercise |
| `Troubleshooting.pptx` | Lab walkthrough and troubleshooting methodology |

## Objective

Find all five faults, confirm their causes with device or traffic evidence,
make only the change required to repair each cause, and verify that the
network remains healthy.

Do not treat the first reported symptom as proof of the fault. A successful
ping alone does not establish that every network path and service is healthy.

## Troubleshooting approach

Work from the lowest relevant layer upward:

1. **Physical and link state**: Check cables, ports, interface status, and link
   indicators.
2. **Addressing**: Verify IP addresses, subnet masks, gateways, VLANs, and
   duplicate or missing configuration.
3. **Reachability**: Test the intended path with the same evidence-producing
   test at each step.
4. **Service**: Confirm that the destination application or service responds,
   not only that IP reachability is present.

For each suspected fault:

1. Define a single hypothesis supported by evidence.
2. Reproduce the original failure.
3. Change only the suspected cause.
4. Rerun the original test unchanged.
5. Complete a reachability sweep to detect unintended side effects.
6. Record the cause, exact change, and before-and-after evidence.

## Verification checklist

- The original test fails before the repair and passes after it.
- The test is run unchanged before and after the fix.
- Interface, routing, addressing, and service evidence support the diagnosis.
- Other network paths remain operational.
- Output, screenshots, or Packet Tracer evidence is saved beside the repair
  record.

## How to run the lab

1. Open `Trobleshooting-Lab.pkt` in Cisco Packet Tracer.
2. Establish a baseline of interface, addressing, routing, and reachability
   evidence before changing configuration.
3. Investigate and reproduce one fault at a time.
4. Apply the smallest configuration change that addresses the confirmed cause.
5. Run the original test again, then test unrelated paths.
6. Restore or save the final topology only after every fault is verified.

## Record format

Use this format for each fault:

| Field | Details |
| --- | --- |
| Symptom | Observed failure and affected path |
| Evidence | Before-change output or test result |
| Hypothesis | Likely cause supported by the evidence |
| Change | Exact configuration or physical repair |
| Verification | Same test rerun after the change |
| Impact check | Other paths tested after the repair |
