To reproduce:
- Build and run
- Snap window vertically(double-click very top of the window with the arrow-cursor appears) or maximize the window (double-click on the top bar when regular mouse cursor is shown)
- Observe: window sometimes doesn't repaint

<img src="images/Screenshot-2026-06-05-100632.png" alt="actual" width="500"/>


- Expected: (adjusting the window or moving something over to cause an invalidate fixes it)

<img src="images/Screenshot-2026-06-05-100648.png" alt="expected" width="500"/>