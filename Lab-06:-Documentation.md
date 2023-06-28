_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-5`_

## Lab

We've provided quite a bit of functionality by now. To share the knowledge with anyone that is using this functionality, we need to work on the favorite task of every developer: Documentation!

### Inline documentation

Let's first start off by writing some good old code comments. By default, Storybook will parse these comments through JS Doc and render them in the `Docs` tab.
We will refer to this kind of documentation as `inline documentation` from now on. Writing inline documentation is always a good idea, as this is not only accessible through Storybook, but also when using IDEs. Fellow developers can inspect the components in their IDEs and get a very quick idea of what's going on, and where they can get further information.

Our `ButtonComponent` doesn't have any documentation yet, so why don't we start off by adding some context to it?

- [x] Add code comments to `src/app/button/button.component.ts`

```diff
import { Component, Input, OnInit } from '@angular/core';

export type ButtonType = 'primary' | 'secondary';

+/**
+ * This is the button component. It can be used to build clicky things!
+ *
+ * See [Figma reference](https://www.figma.com/file/X1JRLUCEp6JnoeKAxRPNeF/Angular-Architects-Design-Systems?node-id=1%3A3) for specifications.
+ */
@Component({
  selector: 'app-button',
  templateUrl: './button.component.html',
  styleUrls: ['./button.component.scss'],
})
export class ButtonComponent implements OnInit {
  @Input() public label: string = 'Button Label';
  @Input() public type: ButtonType = 'primary';

  constructor() {}

  ngOnInit(): void {}
}
```

As you can see, adding inline documentation is very straight forward. It follows the plain old principle of multi-line comments and renders right away in the `Docs` tab. Once you've restarted Storybook (Compodoc only does a full scan on startup due to performance reasons) your documentation should pop right up:

[[lab-6-inline-docs.png]]

### Documenting pretty much anything using DocBlocks and the MDX format

Another way of documenting things in Storybook is the [MDX format](https://storybook.js.org/docs/angular/api/mdx). It is an extended version of the Markdown format, which is also able to display Storybook components (and much more).
Storybook provides us with a few building blocks for MDX called [Doc Blocks](https://storybook.js.org/docs/angular/writing-docs/doc-blocks).
With the Doc Blocks, we can render stories, components and even fully auto-generated tables containig inputs and outputs. We'll start things slowly with an easy example, though.

- [x] Create `src/docs/` folder and add MDX file in `src/docs/MdxFormat.stories.mdx` with the contents listed below:

```diff
import { Meta } from "@storybook/addon-docs/blocks";

<Meta
  title="Docs/MDX Format"
/>

# This is the MDX format

We can use it to write documentation in the markdown format, with a few nifty extras!
See the <a href="https://storybook.js.org/docs/react/writing-docs/mdx" target="_blank">official Storybook documentation</a> for everything that's possible.
```

Once you've added the MDX file, it should show right up in Storybook:

[[lab-6-mdx-file.png]]

#### Adding a component to an MDX page

As we've learned before, MDX pages can also be used to display components. This requires a bit more manual labour on our side, as we're now manually creating the docs.

- [x] Import and use Doc Blocks

To display the story inside our Docs Page, we need to import the required Doc Blocks.
Additionally to the `Meta` block, we'll make use of `Canvas` and `Story`. We know those already from our first story. The canvas is the area that's hosting the actual Angular component, whereas the story is the hierarchical element in the component explorer.

```diff
-import { Meta } from "@storybook/addon-docs/blocks";
+import { Meta, Canvas, Story } from "@storybook/addon-docs/blocks";

<Meta
  title="Docs/MDX Format"
/>

# This is the MDX format

We can use it to write documentation in the markdown format, with a few nifty extras!
See the <a href="https://storybook.js.org/docs/react/writing-docs/mdx" target="_blank">official Storybook documentation</a> for everything that's possible.

+<Canvas>
+  <Story name="Showcasing components in MDX" height="80px">
+  </Story>
+</Canvas>
```

Your Storybook should now look like this:

[[lab-6-doc-blocks.png]]

As you can see, this will bring to live the same setup we've seen before, but right inside our MDX documentation. How cool is that?

But we're still missing an important piece: The ButtonComponent!
<br>

- [x] Wire up the ButtonComponent

Now we're digging deep. When writing our first story, we saw that Storybook handles quite a few things automatically behind the scenes. While this is possible with Doc Blocks as well (you can specify a component and the `<Story>` block will do the rest), we will stroll down a different path here.

Instead of letting Storybook do all the magic, we will wire the component up on our own. We will learn why this knowledge comes in handy in the content projection lab. For now, let's just change our MDX file to look like this:

```diff
import { Meta, Canvas, Story } from "@storybook/addon-docs/blocks";
+import { moduleMetadata } from "@storybook/angular";
+import { ButtonModule } from "../app/button/button.module.ts";

<Meta
  title="Docs/MDX Format"
+  decorators={[
+    moduleMetadata({
+      imports: [ButtonModule],
+    }),
+  ]}
+  parameters={{
+    viewMode: "docs",
+    previewTabs: {
+      canvas: { hidden: true },
+    },
+  }}
/>

# This is the MDX format

We can use it to write documentation in the markdown format, with a few nifty extras!
See the <a href="https://storybook.js.org/docs/react/writing-docs/mdx" target="_blank">official Storybook documentation</a> for everything that's possible.

<Canvas>
  <Story name="Showcasing components in MDX" height="80px">
+    {{
+      template: `
+<app-button [label]="'Fully functional button!'"></app-button>`,
+    }}
  </Story>
</Canvas>

```

To make sure the component actually shows up without any import errors, we need to add the `ButtonComponent` to the it's modules exports:
```diff 
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { ButtonComponent } from './button.component';

@NgModule({
  declarations: [ButtonComponent],
  imports: [CommonModule],
+  exports: [ButtonComponent],
})
export class ButtonModule {}

```

Alright - quite a lot to learn here! Let's unravel this, shall we?
Since Storybook spins up a separate Angular app for all components it renders, we need to make sure this app knows about our component and/or module as well. Usually, this is handled by Storybook. But since we now set up the canvas on our own, we need to use the `moduleMetadata` decorator, to hand over some information. In particular, this means extending the `imports` part of the `NgModule` that Storybook is creating for us.
The second thing to learn here is the `parameters` attribute of the `Meta` block. With this attribute, we can configure what's happening on the screen, when Storybook is rendering this story. Since this story is only about the documentation part and we assemble the `Canvas` manually, we can safely assume that we can get rid of the `Canvas` tab at the top.
Last but not least, we assemble the actual story. Here we specify a template, to which we pass our component and set a label through an input binding. This is no different to the code we usually write in our Angular component template files.

If everything went right, your docs story should now look like this:

[[lab-6-solution.png]]

## Self check

- [x] You should see the inline documentation on the ButtonComponent
- [x] You should see the MDX Format Story
- [x] The MDX format story should contain a canvas with the ButtonComponent

<details>
<summary>MDX file</summary>
<div>

`src/docs/MdxFormat.stories.mdx`

```md
import { Meta, Canvas, Story } from "@storybook/addon-docs/blocks";
import { moduleMetadata } from "@storybook/angular";
import { ButtonModule } from "../app/button/button.module.ts";

<Meta
  title="Docs/MDX Format"
  decorators={[
    moduleMetadata({
      imports: [ButtonModule],
    }),
  ]}
  parameters={{
    viewMode: "docs",
    previewTabs: {
      canvas: { hidden: true },
    },
  }}
/>

# This is the MDX format

We can use it to write documentation in the markdown format, with a few nifty extras!
See the <a href="https://storybook.js.org/docs/react/writing-docs/mdx" target="_blank">official Storybook documentation</a> for everything that's possible.

<Canvas>
  <Story name="Showcasing components in MDX" height="80px">
    {{
      template: `
<app-button [label]="'Fully functional button!'"></app-button>`,
    }}
  </Story>
</Canvas>
```

</div>
</details>

<details>
<summary>Stories file</summary>
<div>
`src/app/button/button.stories.ts`

```ts
import { ButtonComponent } from './button.component';
import { Story } from '@storybook/angular';

const Template: Story<ButtonComponent> = (args) => ({
  props: args,
});

export default {
  title: 'Components/Button',
  component: ButtonComponent,
  tags: ['autodocs'],
};

export const DefaultButton = Template.bind({});

DefaultButton.args = {};

```
</div>
</details>

<details>
<summary>Component file</summary>
<div>

`src/app/button/button.component.ts`

```ts
import { Component, Input, OnInit } from "@angular/core";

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

  constructor() {}

  ngOnInit(): void {}
}
```

</div>
</details>
