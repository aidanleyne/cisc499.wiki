#Notes:
- the phased image is a graph where event is on the x-axis and frequency in Hz in on the y-axis
    - events on the x-axis are graphed sequentially
    - 
- User Events are captured between 1-10Hz
- Device Events are captured between 20-500Hz
- The FPNet uses the phased images
- $t^R_i \mod T^s$
    - where $t^R_i$ is the timestamp 
    - $T^s$ is $\frac{100ms}{60} = 1.666ms$

let 20 -> 500 be H:
    time of event *mod* 100/H

for each event at t:
    for each frequency f:
        t *mod* 100/f

- we may need to normalize this between 0-1 to get the color density of the pixel

