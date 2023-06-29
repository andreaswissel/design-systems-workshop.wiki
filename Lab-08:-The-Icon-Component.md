_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-7`_

## Lab

A new component joins our design system in this lab! To illustrate our points, we'll add the FontAwesome icon component.

- [x] Add FontAwesome to the project

Execute the following command:

```sh
ng add @fortawesome/angular-fontawesome@^0.13.0
```

and press <kbd>Space</kbd> to select all FontAwesome 6 Free icons to be installed. After that, press <kbd>Enter</kbd> to continue the installation.

- [x] Create the IconComponent

Execute the following commands:

```sh
ng g @ngx-storybook/schematics:component icon
```

- [x] Include the FontAwesome icon packs in the IconModule

In order to make the FontAwesome icon packs available in the module scope, add the following code. This enables the IconComponent to consume the SVG icons located inside of the FontAwesome package.

`src/app/icon/icon.module.ts`

```diff
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { IconComponent } from './icon.component';
+import {
+  FontAwesomeModule,
+  FaIconLibrary,
+} from '@fortawesome/angular-fontawesome';
+import { fas } from '@fortawesome/free-solid-svg-icons';
+import { far } from '@fortawesome/free-regular-svg-icons';

@NgModule({
  declarations: [IconComponent],
- imports: [CommonModule],
+  imports: [CommonModule, FontAwesomeModule],
+  exports: [IconComponent],
})
export class IconModule {
+  constructor(library: FaIconLibrary) {
+    library.addIconPacks(fas, far);
+  }
}
```

- [x] Prepare the IconComponent

Next, we want to update the icon component with some inputs to set the icon and their respective color. For this, we want to add the inputs `iconName` and `iconColor`, as well as some linking up in the template:

`src/app/icon/icon.component.ts`

```diff
import { Component, Input, OnInit } from '@angular/core';
+import { IconName } from '@fortawesome/fontawesome-svg-core';

@Component({
  selector: 'app-icon',
  templateUrl: './icon.component.html',
  styleUrls: ['./icon.component.scss'],
})
export class IconComponent implements OnInit {
+  @Input() public iconName: IconName = 'fingerprint';
+  @Input() public iconColor: string = 'blue';

  constructor() {}

  ngOnInit(): void {}
}
```

`src/app/icon/icon.component.html`

```diff
+<fa-icon [icon]="iconName" [ngStyle]="{ color: iconColor }"></fa-icon>
```

Then, we need to make the `IconModule` known to the stories file as well (we'll learn more on how this works in the next lab):

`src/app/icon/icon.stories.ts`

```diff
import { IconComponent } from './icon.component';
-import { Story } from '@storybook/angular';
+import { moduleMetadata, Story } from '@storybook/angular';
+import { IconModule } from './icon.module';

const Template: Story<IconComponent> = (args) => ({
  props: args,
});

export default {
  title: 'Components/Icon',
  component: IconComponent,
+  decorators: [
+    moduleMetadata({
+      imports: [IconModule],
+    }),
+  ],
};

export const DefaultIcon = Template.bind({});

DefaultIcon.args = {};

```

If everything has worked out properly, your IconComponent story should look like this:

[[lab-8-icon-component-story.png]]

- [x] Create an icon variant of the button

Next, we want to create a new variant of the button. Navigate to the Figma workbook and add a new button variant, using the `Reference Library` as a specification. Following that, we want to add an input to the ButtonComponent and display an icon conditionally:

`src/app/button/button.component.ts`

```diff
import { Component, Input, OnInit } from '@angular/core';
+import { IconName } from '@fortawesome/fontawesome-svg-core';

export type ButtonType = 'primary' | 'secondary';

/**
 * This is the button component. It can be used to build clicky things!
 *
 * See [Figma reference](https://www.figma.com/file/X1JRLUCEp6JnoeKAxRPNeF/Angular-Architects-Design-Systems?node-id=1%3A3) for specifications.
 */
@Component({
  selector: 'app-button',
  templateUrl: './button.component.html',
  styleUrls: ['./button.component.scss'],
})
export class ButtonComponent implements OnInit {
  @Input() public label: string = 'Button Label';
  @Input() public type: ButtonType = 'primary';
+  @Input() public icon: IconName | undefined;

  constructor() {}

  ngOnInit(): void {}

+  getIconColor() {
+    if (this.type == "primary") {
+      return "white";
+    } else {
+      return "black";
+    }
+  }
}
```

`src/app/button/button.component.html`

```diff
<button [attr.class]="type">
+  <app-icon [iconName]="icon" [iconColor]="getIconColor()" *ngIf="icon"></app-icon>
  {{ label }}
</button>
```

`src/app/button/button.module.ts`

```diff
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { ButtonComponent } from './button.component';
+import { IconModule } from '../icon/icon.module';

@NgModule({
  declarations: [ButtonComponent],
-  imports: [CommonModule],
+  imports: [CommonModule, IconModule],
  exports: [ButtonComponent],
})
export class ButtonModule {}
```

- [x] Add a new story for the icon button

`src/app/button/button.stories.ts`

```diff
import { ButtonComponent } from './button.component';
-import { Story } from '@storybook/angular';
+import { moduleMetadata, Story } from '@storybook/angular';
+import { ButtonModule } from './button.module';

const Template: Story<ButtonComponent> = (args) => ({
  props: args,
});

export default {
  title: 'Components/Button',
  component: ButtonComponent,
+  decorators: [
+    moduleMetadata({
+      imports: [ButtonModule],
+    }),
+  ],
};

export const DefaultButton = Template.bind({});

-DefaultButton.args = {};
+DefaultButton.args = {
+  label: 'Button Label',
+  type: 'primary',
+  icon: undefined,
+};

+export const IconButton = Template.bind({});

+IconButton.args = {
+  label: 'Icon Button',
+  type: 'primary',
+  icon: 'star',
+};
```

[[lab-8-solution.png]]

# Self check

- [x] The IconComponent is displayed correctly in Storybook
- [x] The ButtonComponent correctly displays an icon conditionally

## Solutions

<details>
<summary>Icon HTML file</summary>
<div>

`src/app/icon/icon.component.html`

```html
<fa-icon [icon]="iconName" [ngStyle]="{ color: iconColor }"></fa-icon>
```

</div>
</details>

<details>
<summary>Icon component file</summary>
<div>

`src/app/icon/icon.component.ts`

```ts
import { Component, Input, OnInit } from "@angular/core";
import { IconName } from "@fortawesome/fontawesome-svg-core";

@Component({
  selector: "app-icon",
  templateUrl: "./icon.component.html",
  styleUrls: ["./icon.component.scss"],
})
export class IconComponent implements OnInit {
  @Input() iconName: IconName = "fingerprint";
  @Input() iconColor: string = 'blue';

  constructor() {}

  ngOnInit(): void {}
}
```

</div>
</details>

<details>
<summary>Icon module file</summary>
<div>

`src/app/icon/icon.module.ts`

```ts
import { NgModule } from "@angular/core";
import { CommonModule } from "@angular/common";
import { IconComponent } from "./icon.component";
import {
  FontAwesomeModule,
  FaIconLibrary,
} from "@fortawesome/angular-fontawesome";
import { fas } from "@fortawesome/free-solid-svg-icons";
import { far } from "@fortawesome/free-regular-svg-icons";

@NgModule({
  declarations: [IconComponent],
  imports: [CommonModule, FontAwesomeModule],
  exports: [IconComponent],
})
export class IconModule {
  constructor(library: FaIconLibrary) {
    library.addIconPacks(fas, far);
  }
}
```

</div>
</details>

<details>
<summary>Icon stories file</summary>
<div>

`src/app/icon/icon.stories.ts`

```ts
import { IconComponent } from "./icon.component";
import { moduleMetadata, Story } from "@storybook/angular";
import { IconModule } from "./icon.module";

const Template: Story<IconComponent> = (args) => ({
  props: args,
});

export default {
  title: "Components/Icon",
  component: IconComponent,
  decorators: [
    moduleMetadata({
      imports: [IconModule],
    }),
  ],
};

export const DefaultIcon = Template.bind({});

DefaultIcon.args = {};
```

</div>
</details>

<details>
<summary>Button HTML file</summary>
<div>

`src/app/button/button.component.html`

```html
<button [attr.class]="type">
  <app-icon
    [iconName]="icon"
    [iconColor]="getIconColor()"
    *ngIf="icon"
  ></app-icon>
  {{ label }}
</button>
```

</div>
</details>

<details>
<summary>Button SCSS file</summary>
<div>

`src/app/button/button.component.html`

```scss
@import "../../styles/colors";

button {
  background: $blue-400;

  border: 1px solid $blue-700;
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
    background: $blue-400;
    border: 1px solid $blue-700;
  }

  &.secondary {
    background: $gray-100;
    border: 1px solid $gray-200;
    color: $text-color;
  }

  app-icon {
    margin-right: 12px;
  }
}
```

</div>
</details>

<details>
<summary>Button Component file</summary>
<div>

`src/app/button/button.component.ts`

```ts
import { Component, Input, OnInit } from "@angular/core";
import { IconName } from "@fortawesome/fontawesome-svg-core";

export type ButtonType = "primary" | "secondary";

/**
 * This is the button component. It can be used to build clicky things!
 *
 * See [Figma reference](https://www.figma.com/file/X1JRLUCEp6JnoeKAxRPNeF/Angular-Architects-Design-Systems?node-id=1%3A3) for specifications.
 */
@Component({
  selector: "app-button",
  templateUrl: "./button.component.html",
  styleUrls: ["./button.component.scss"],
})
export class ButtonComponent implements OnInit {
  @Input() public label: string = "Button Label";
  @Input() public type: ButtonType = "primary";
  @Input() public icon: IconName | undefined;

  constructor() {}

  ngOnInit(): void {}

  getIconColor() {
    if (this.type == "primary") {
      return "white";
    } else {
      return "black";
    }
  }
}
```

</div>
</details>

<details>
<summary>Button module file</summary>
<div>

`src/app/button/button.module.ts`

```ts
import { NgModule } from "@angular/core";
import { CommonModule } from "@angular/common";
import { ButtonComponent } from "./button.component";
import { IconModule } from "../icon/icon.module";

@NgModule({
  declarations: [ButtonComponent],
  imports: [CommonModule, IconModule],
  exports: [ButtonComponent],
})
export class ButtonModule {}
```

</div>
</details>

<details>
<summary>Button stories file</summary>
<div>

`src/app/button/button.stories.ts`

```ts
import { ButtonComponent } from "./button.component";
import { moduleMetadata, Story } from "@storybook/angular";
import { IconModule } from "../icon/icon.module";
import { ButtonModule } from "./button.module";

const Template: Story<ButtonComponent> = (args) => ({
  props: args,
});

export default {
  title: "Components/Button",
  component: ButtonComponent,
  decorators: [
    moduleMetadata({
      imports: [IconModule, ButtonModule],
    }),
  ],
};

export const DefaultButton = Template.bind({});

DefaultButton.args = {
  label: "Button Label",
  type: "primary",
  icon: undefined,
};

export const IconButton = Template.bind({});

IconButton.args = {
  label: "Icon Button",
  type: "primary",
  icon: "star",
};
```

</div>
</details>
