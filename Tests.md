# Power

### Current Test @ 12V, 1/2" gap (board rev 1)
* 300mA off
* 4.7A on
* 85mV peak-to-peak audio input trigger

# Transformer

### 22.5kHz square wave on primary test -> **Unloaded** (no arc) secondary voltage (small CRT flyback)
* 100mV peak-to-peak on primary -> 1.72V peak-to-peak on secondary
* 500mV peak-to-peak on primary -> 8.65V peak-to-peak on secondary

Say we have a roughly linear gain of 17.25x on output voltage at this frequency. This means that our 12V primary square wave put us at ~207V unloaded on the secondary (no arc), and a 24V primary square wave would give us ~414V unloaded on the secondary (no arc).

Does a commercial flyback transformer exist with this ratio?