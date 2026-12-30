DigiHub Canva Studio non-destructive frame pan/zoom fix (v2)

Main correction:
- The image is rendered at its full natural aspect ratio and scaled to cover/contain the frame.
- The frame viewport clips the image only for the normal canvas view; the source image is not destructively cropped.
- During adjustment, the complete image is revealed outside the frame so hidden top/bottom/side portions can be repositioned.
- On release, the frame crop is restored while all original image pixels remain available for further adjustments.
- Pointer gestures support one-finger/mouse drag and two-pointer pinch zoom.
- Ctrl/Cmd + mouse wheel zooms; keyboard arrows pan; + / - zoom; 0 resets.
- Existing interface and other tabs are retained.
