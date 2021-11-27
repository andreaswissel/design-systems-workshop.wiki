_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-3`_

Now that we have our first component in place and made it function, we will want to apply some styling to it.

## Lab

### Design

- [x] Open the your Figma component library and select your previously created Button component and rename it

To rename the component, double click it in the layer explorer:

[[lab-4-cmp-rename.png]]

- [x] Next, go to the `Design` panel in Figma, and create a new component variant.

[[lab-4-new-variant.png]]

[[lab-4-new-variant-created.png]]

- [x] As we already learned that naming is important, we want to give accurate names to the variants

The naming syntax for variants follows a key value principle. Therefore, it's easy to rename them:

[[lab-4-variant-syntax.png]]

Double click the component variant in the explorer and rename `Property 1` to `Type`, and rename `Default` to `Primary`. Do the same thing for `Variant 2`, but with the type being `Secondary`.

[[lab-4-variant-naming.png]]

The button variants should now be visible when selecting the button component:

[[lab-4-button-variants.png]]

- [x] Now that we have specified our button variants, we need to style our new button variant, as well.

The only difference to building our very first button component lies in the component hierarchy. To style this specific variant, rather than the whole button component, you want to select the corresponding layer in the variant:

[[lab-4-variant-layer.png]]

Now here comes a nifty little trick! I've prepared some Design Tokens for you to work with. We'll get learn what they are in just a second. For now, let's just accept this little gift, and style our button variant according to the following specs:

`Background: Gray 100 Border: Gray 200 Foreground: Text Color`

In your previously selected layer, you can already see some tokens iin the element explorer. Use the select boxes to change these values:

[[lab-4-token-select.png]]

If there's no token (or "Style" as Figma calls them) present yet, you can explore them with this button:

[[lab-4-token-explorer.png]]

### Development

- [x] So we've prepared ourselves some design specs - but these need to be implemented in our code, as well!

Analog to the variant property we've just created, we want to implement an `@Input` on the Angular component, as well. We will follow the same nomenclature and implement after the label input.
In the existing `src/app/button/button.component.ts`, we now want to add the following line, to add the `type` property:

```diff
import {Component, Input, OnInit} from '@angular/core';

@Component({
  selector: 'app-button',
  templateUrl: './button.component.html',
  styleUrls: ['./button.component.css']
})
export class ButtonComponent implements OnInit {
  @Input() public label: string = 'Button Label';
+  @Input() public type: 'primary' | 'secondary' = 'primary';

  constructor() { }

  ngOnInit() {
  }

}
```

With this new addition, we can now select our button type in Storybook:

[[lab-4-types-storybook.png]]

This doesn't change anything in the UI yet, though. So let's build some CSS classes for our button types in `src/app/button/button.component.scss` (this is the same process as in the previous lab):

```diff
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

+  &.primary {
+    background: #0085fc;
+    border: 1px solid #0357a3;
+  }

+  &.secondary {
+      background: #E4E8F3;
+      border: 1px solid #CBD0E1;
+	   color: #041c31;
+  }
}

```

Following that, we created a conditional CSS class on the button element with the `attr.class` binding in `src/app/button.component.html`:

```diff
-<button>{{ label }}</button>
+<button [attr.class]="type">{{ label }}</button>
```

Switching back to Storybook, selecting the `secondary` type should lead to the following result:

[[lab-4-solution.png]]

- [x] Bonus level: The cherry on top

Try to extract the button types to a separate TypeScript Type, to make it more accessible in your IDE!

## Self-check

<details>
<summary>Button SCSS</summary>
<div>
	```scss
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

    	  &.primary {
    		background: #0085fc;
    		border: 1px solid #0357a3;
    	  }

    	  &.secondary {
    		background: #e4e8f3;
    		border: 1px solid #cbd0e1;
    		color: #041c31;
    	  }
    	}
    	```

</div>
</details>

<details>
<summary>Button TS</summary>
<div>

`src/app/button/button.component.ts`

```ts
import { Component, Input, OnInit } from "@angular/core";

export type ButtonType = "primary" | "secondary";

@Component({
  selector: "app-button",
  templateUrl: "./button.component.html",
  styleUrls: ["./button.component.scss"],
})
export class ButtonComponent implements OnInit {
  @Input() public label: string = "Button Label";
  @Input() public type: ButtonType = "primary";

  constructor() {}

  ngOnInit(): void {}
}
```

</div>
</details>

<details>
<summary>Button HTML</summary>
<div>
`src/app/button/button.component.html`
```html
	<button [attr.class]="type">{{ label }}</button>
```
</div>
</details>

_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-3`_
