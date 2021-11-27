_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-2`_

## Lab

Now that we have our first component in place and made it function, we will want to apply some styling to it.

- [x] Open the your Figma component library

[[lab-3-figma-overview.png]]

In the component library, you will find an overview of all the Pages and Frames in the left panel. By <kbd>⌘</kbd>/<kbd>Ctrl</kbd>-clicking the button component in the current Artboard, the component will be selected and highlighted in the Frames section. In the right pane, you will now be able to see the CSS for this component, as well.

- [x] Select the rectangle of the button component and copy the CSS to `src/app/button/button.component.scss`

[[lab-3-background.png]]

For this example, the positioning (attributes position, left, top, bottom, right) of the component isn't relevant, as we will take care of the layouting in another component. So we take all the CSS of the second block, and copy it into a `button`-selector inside `button.component.scss`.

_Hint: If you want to take a shortcut, I've provided a complete solution [at the end of this lab](#solution)_

Once Storybook has updated, your button should now have a styling, just like in the Figma component library. However, we are still missing the styling for the label.

[[lab-3-background-storybook.png]]

- [x] Select the label of the button component and copy the CSS to `src/app/button/button.component.scss`

You can now either select the label directly in the left pane, or, if you're good with pointing devices, <kbd>⌘</kbd>/<kbd>Ctrl</kbd>-click it. The respective CSS should then appear in the right pane. Copy this to your SCSS file, as well. Also, since not everybody is using macOS, we need to alter the `font-family` value slightly, to represent other OS's as well:

```diff
-  font-family: SF Pro Display;
+  font-family: "SF Pro Display", Helvetica, Arial, sans-serif;
```

[[lab-3-label-storybook.png]]

- [x] Measure the spacing for the label and add it to your CSS file

Finally, we need to add a bit of padding to the button, to position the label correctly. We can get these measurements by keeping the label-element selected, and hovering over the rectangle from the last step. Add the visible values to the end of your CSS file.

[[lab-3-label-figma.png]]

Hint: If you want to see an element's respective spacing to another element, you can always select it and hover over other elements while pressing <kbd>Alt</kbd>. Figma will show you rulers indicating the amount of pixels to hovered element's border.

[[lab-3-solution.png]]

There we go! That's it already. Styling can be easy!

- [x] Adjust global CSS

Finally, let’s prepare some global styles for the labs that are going to follow. Please add the following styles to the file `src/styles.scss`:

```scss
* {
  box-sizing: border-box;
}

app-button,
app-input,
app-login,
app-form-group {
  display: flex;
}
```

## Self-check

<details name="solution">
<summary>Solution Component CSS</summary>
<div>

`src/app/button/button.component.scss`

```css
button {
  background: #0085fc;

  border: 1px solid #0357a3;
  box-sizing: border-box;
  box-shadow: inset 0px 2px 0px rgba(202, 230, 255, 0.15);
  border-radius: 5px;

  font-family: "SF Pro Display", Helvetica, Arial, sans-serif;
  font-style: normal;
  font-weight: 600;
  font-size: 13px;
  line-height: 16px;
  display: flex;
  align-items: center;
  text-align: center;

  color: #ffffff;

  padding: 11px 16px;
}
```

</div>
</details>

<details>
<summary>Solution Global CSS</summary>
<div>

`src/styles.scss`

```css
/* These are our global styles */

* {
  box-sizing: border-box;
}

app-button,
app-input,
app-login,
app-form-group {
  display: block;
}
```

</div>
</details>

_Hint: if you got lost, you can always check out the corresponding branch for the lab. need the solution, you can reset it by typing executing `git reset --hard origin/lab-3`_
