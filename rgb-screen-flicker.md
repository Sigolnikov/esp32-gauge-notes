# My 7-inch RGB display shifted during redraws

The picture would jump sideways while my gauge was drawing. The panel needs a steady stream of pixels, and a full redraw competes with that stream for memory bandwidth.

I switched to drawing short strips in internal memory, left small pauses between strips and lowered the pixel clock to 13.3 MHz. The picture settled down. Several settings changed together, so I can't say which one made the biggest difference.

For a cleaner test, I'd keep the clock fixed and compare a full redraw with the same picture drawn in strips.

OpenAI Codex drafted this write-up but i actually encounter this personally 
