# Veyra · The Iron Gardens

Upload the **alien-window** directory alongside the existing GitHub Pages index. Open your usual site URL with **/alien-window/** appended. All code and graphics are inside this directory’s index.html. The original Parallax page can stay where it is.

## Try it in under a minute

1. Drag the live preview to move the viewpoint. Watch how the moon, houses and gardener move by different amounts behind the fixed frame. Double-click or double-tap to center.
2. Select **Pilot drone**. Tap the numbered signals in order. The drone approaches each point and returns to your aim. Watch the shields when you visit the second signal. Scan all three for a message.
3. **Exit** returns to the preview. **Place on wall** uses the phone's AR runtime. Open the published HTTPS link directly in Chrome on your Pixel. Allow AR access and check Google Play Services for AR if startup fails.

## Wall test

- Start handheld in a well-lit room. Face a clear wall with some visible detail. Move the phone slowly side to side. Auto wall accepts nearly vertical planes and waits for several consistent readings.
- Choose the width of the opening. The metal rim extends a little beyond it. Check the empty frame, then tap **Place here**. If the wall has little texture, select the closest manual distance and face the wall straight on. This estimates the wall from the direction of your phone.
- Align a frame corner with a recognizable mark on the wall. Lean a few centimeters each way. The corner should stay near the mark as the view behind it changes. The scene uses the tracked viewpoint, clips each eye ray at the opening and requests a session anchor where available. The placement is temporary.
- Use **Reposition** if the alignment slips. If tracking is lost, check your surroundings, then slowly look at the original wall again. The app cannot detect physical obstacles or see through a wall.

## Joy-Con and hands-free play

1. Pair the Joy-Con using Android Bluetooth settings. Return to this page, open **Controller** and press a button. If a button number appears, select it as the action button. The first press may only reveal the controller to the browser.
2. Move the stick and look for changing numbers. Select the corresponding axis pair and rotation. Select **Off** to always aim with the phone. The app uses the first connected gamepad that the browser reports.
3. After placement, use the action button to launch the drone. Aim the ring at a signal and press again. The stick steers the aim point. The drone handles approach depth. On desktop use the arrows and Space, or drag and tap.
4. Without a controller, enable **Aim for 1.5 s to scan hands-free** before starting. Start the drone by tapping **Pilot drone** and center a signal until the progress circle closes. You can also tap the signal itself in handheld mode.

The controller panel shows rotation and acceleration only if reported through the browser gamepad pose. A connected controller may supply only buttons and stick axes. The phone’s WebXR pose drives the window perspective.

## Optional Cardboard test

Choose your Pixel under **Controller**. The Pixel 6a uses k1 0.11, k2 0 and zoom 0.70×. The Pixel 8a uses k1 0.10, k2 0 and zoom 1.00×. The virtual eye spacing is 64 mm. Start AR in landscape and place the window with the phone in your hands. Tap **Pilot drone** before **Split view** for hands-free play.

Stay seated. Split view hides the room and renders the anchored window against a dark background. Use small leans. Take the phone out of the viewer to switch back to handheld or exit. Stop if tracking shifts or viewing becomes uncomfortable.
