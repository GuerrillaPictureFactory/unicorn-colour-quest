# Ella's Unicorn Game — Version 9

Changes:
- Stronger contour repair: closes gaps up to approximately 10 pixels in the illustration linework before region detection, to prevent face/neck areas leaking into adjacent panels.
- Sky and cloud panels that touch the image edge can now be selectable when they form a bounded region; huge open/exterior components are excluded.
- Addition answer keys now stop at the selected maximum: Up to 10 gives sums no greater than 10 (for example, 7 + 3); Up to 15 and Up to 20 follow the same rule.
- Colour key now includes a true rainbow spectrum: red, orange, yellow, green, blue, indigo and violet, plus pink for the unicorn.
- All artwork still starts white.

Upload `index.html` and the full `assets` folder to the root of the GitHub Pages repository, replacing the previous files.
