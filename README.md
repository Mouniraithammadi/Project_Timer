# Browser Stopwatch

Open [page.html](page.html) in a browser and press **Start**. The display counts elapsed time in hours, minutes, and seconds. **Stop** pauses the count, **Continue** resumes it, and **Reset** returns the display to zero.

[code.js](code.js) updates the counters once per second. [style.css](style.css) controls the layout. Keep all three files together. No build step or server is required.

The stopwatch counts browser timer ticks, so a background tab can fall behind wall-clock time.
