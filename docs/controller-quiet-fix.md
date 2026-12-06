# Brief controller warning investigation

The affected session uses a USB DualSense Edge (054c:0df2) via native HID.
The log contains one connection and no full disconnect/reconnect events.
This does not prove the hardware never stalled: the reader previously
silently set its state to None on each 500 ms report timeout, even when the
subsequent HID feature probe succeeded. That makes the title temporarily
observe DEVICE_DISCONNECTED until the next valid input report.

On a timeout the reader now probes presence, then publishes neutral input
for an existing pad if it answers, retaining its logical connection. A pad
that did not already have a state (an empty wireless dongle) stays absent.
Read errors, zero-byte reads and failed presence probes still disconnect.
Held inputs are not retained through a gap. Log messages identify the first
timeout's probe result and eventual report recovery for runtime diagnosis.

This is a candidate fix for false disconnect warnings, not a claim to repair
a USB cable, driver stall or every source of input interruption. Runtime
correlation requires playing the staged build. No controller was opened or
probed by the offline tests while the user's game was running.

This changes Larp's host input reader, not the shared Menyoo/controller DLLs.
It does not change shader sources or require a fresh shader cache.
