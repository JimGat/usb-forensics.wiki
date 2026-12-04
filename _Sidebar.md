[PinZero Labs](https://pinzerolabs.com)

**[[Home]]**

**[[Standard Operating Procedure|Standard-Operating-Procedure]]**

- [1. Threat model: what we are looking for](Standard-Operating-Procedure#1-threat-model-what-we-are-looking-for)
- [2. Lab setup (one-time)](Standard-Operating-Procedure#2-lab-setup-one-time)
  - [Hardware](Standard-Operating-Procedure#hardware)
  - [Software](Standard-Operating-Procedure#software)
- [3. Procedure](Standard-Operating-Procedure#3-procedure)
  - [Step 0: Intake & documentation (before ANY power)](Standard-Operating-Procedure#step-0-intake--documentation-before-any-power)
  - [Step 1: Power-only checks (no data connection)](Standard-Operating-Procedure#step-1-power-only-checks-no-data-connection)
  - [Step 2: Quarantine the analysis host](Standard-Operating-Procedure#step-2-quarantine-the-analysis-host)
  - [Step 3: Live triage + capture + imaging](Standard-Operating-Procedure#step-3-live-triage--capture--imaging)
  - [Step 4: Image analysis (offline, any machine)](Standard-Operating-Procedure#step-4-image-analysis-offline-any-machine)
  - [Step 4b: Data duplication to a Known Clean device (hand-back)](Standard-Operating-Procedure#step-4b-data-duplication-to-a-known-clean-device-hand-back)
  - [Step 5 (optional): Detonation in a sacrificial VM to see the payload](Standard-Operating-Procedure#step-5-optional-detonation-in-a-sacrificial-vm-to-see-the-payload)
  - [Step 6: Reporting](Standard-Operating-Procedure#step-6-reporting)
- [4. Interpreting results](Standard-Operating-Procedure#4-interpreting-results)
- [5. Known limitations](Standard-Operating-Procedure#5-known-limitations)

**[[Dependencies|Dependencies]]**

[Source code](https://github.com/JimGat/usb-forensics)
