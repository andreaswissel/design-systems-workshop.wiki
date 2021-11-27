_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-7`_

## Lab

A new component joins our design system in this lab! To illustrate our points, we'll add the FontAwesome icon component.

- [x] Add FontAwesome to the project

Execute the following command:

```sh
ng add @fortawesome/angular-fontawesome@^0.10.0
```

and press <kbd>Space</kbd> to select all free icons to be installed. After that, press <kbd>Enter</kbd> to continue the installation.

- [x] Create the IconComponent

Execute the following commands:

```sh
ng g @ngx-storybook/schematics:c icon
```

```sh
npm i --save @fortawesome/fontawesome-svg-core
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
+import { IconName } from '@fortawesome/fontawesome-common-types';

@Component({
  selector: 'app-icon',
  templateUrl: './icon.component.html',
  styleUrls: ['./icon.component.scss'],
})
export class IconComponent implements OnInit {
+  @Input() iconName: IconName = 'fingerprint';
+  @Input() iconColor: string | undefined;

  constructor() {}

  ngOnInit(): void {}
}
```

`src/app/icon/icon.component.html`

```diff
+<fa-icon [icon]="iconName" [ngStyle]="{ color: iconColor }"></fa-icon>
```

If everything has worked out properly, your IconComponent story should look like this:

[[lab-8-icon-component-story.png]]

- [x] Create an icon variant of the button

Next, we want to create a new variant of the button. Navigate to the Figma workbook and add a new button variant, using the `Reference Library` as a specification. Following that, we want to add an input to the ButtonComponent and display an icon conditionally:

`src/app/button/button.component.ts`

```diff
import { Component, Input, OnInit } from '@angular/core';
+import { IconName } from '@fortawesome/fontawesome-common-types';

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
}
```

`src/app/button/button.component.html`

```diff
<button [attr.class]="type">
+  <fa-icon [icon]="icon" *ngIf="icon"></fa-icon>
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

`src/app/button/button.stories.ts`

```diff
import { ButtonComponent } from './button.component';
-import { Story } from '@storybook/angular';
+import { moduleMetadata, Story } from '@storybook/angular';
+import { IconModule } from '../icon/icon.module';
+import { ButtonModule } from './button.module';

const Template: Story<ButtonComponent> = (args) => ({
  props: args,
});

export default {
  title: 'Components/Button',
  component: ButtonComponent,
+  decorators: [
+    moduleMetadata({
+      imports: [IconModule, ButtonModule],
+    }),
+  ],
};

export const DefaultButton = Template.bind({});

DefaultButton.args = {};
```

[[lab-8-solution.png]]

# Self check

- [x] The IconComponent is displayed correctly in Storybook
- [x] The ButtonComponent correctly displays an icon conditionally

**_TODO_** Add solutions
